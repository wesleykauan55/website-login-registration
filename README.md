# Website with Login and Registration — Laboratório de Vulnerabilidades Web

> ⚠️ **Este sistema é propositalmente vulnerável.** Ele foi criado como objeto de estudo do meu
> Trabalho de Conclusão de Curso (TCC) em Segurança da Informação — *"Exploração e Mitigação de
> Vulnerabilidades em Aplicações Web: Uma Análise Experimental de Mecanismos de Segurança"*,
> **nota final 8,75**.
>
> O objetivo é servir de laboratório para quem quiser praticar SQL Injection, XSS, força bruta e
> ataques de sessão em um ambiente controlado e autorizado por mim. **Não rode este sistema exposto
> na internet, não use dados reais e não reutilize nenhuma técnica daqui contra sistemas de terceiros
> sem autorização.** Faça isso apenas localmente, na sua máquina.

## Sobre o projeto

Um site com login, cadastro e uma área de comentários — à primeira vista um CRUD comum de
autenticação. Por baixo, seis vulnerabilidades conhecidas do OWASP Top 10 foram implementadas de
propósito, cada uma documentada no código com um comentário `⚠️`. A ideia é que você possa:

- **Ler o código** e entender exatamente onde e por que cada falha existe;
- **Explorar** cada vulnerabilidade com as ferramentas certas (sqlmap, ffuf, Burp/ZAP etc.);
- **Corrigir** você mesmo e comparar com a versão segura sugerida em cada seção.

## Stack

- **Backend:** Node.js + Express
- **Banco:** SQLite (via `better-sqlite3`) — um arquivo local, sem precisar instalar servidor de banco
- **Frontend:** HTML, CSS e JavaScript puro (sem framework — proposital, ver nota abaixo)
- **Autenticação:** cookie de sessão (não assinado, proposital — ver vulnerabilidade 4)

> Por que sem framework no front-end? Frameworks como React escapam valores automaticamente antes
> de inserir no DOM, o que impediria a demonstração prática do XSS armazenado.

## Instalação

```bash
cd backend
npm install
cp .env.example .env
```

Não precisa instalar nenhum servidor de banco: o projeto usa **SQLite** (`better-sqlite3`), que
cria sozinho um arquivo `backend/site_db.sqlite` e roda `sql/schema.sql` automaticamente na
primeira vez que o servidor sobe.

Abra o `.env` e ajuste `PORT` e `CORS_ORIGIN` se precisar (os campos `DB_*` no `.env.example` são
resíduo de uma versão antiga com MySQL e não são usados por este banco).

```bash
npm run dev
```

O servidor sobe em `http://localhost:3000`. Teste em `http://localhost:3000/api/health`.

Cadastre uma conta pelo formulário de registro do site e depois rode no seu banco:

```sql
UPDATE users SET role = 'admin' WHERE email = 'seuemail@email.com';
```

Faça login de novo — agora sua sessão carrega `role: "admin"` e a aba **Comments** passa a listar
os comentários recebidos.

## Rotas da API

| Método | Rota                | Quem acessa | Descrição                        |
|--------|---------------------|-------------|-----------------------------------|
| POST   | /api/auth/register  | Qualquer um | Cria conta (role padrão: `user`) |
| POST   | /api/auth/login     | Qualquer um | Login, seta cookie de sessão      |
| POST   | /api/auth/logout    | Logado      | Remove o cookie                   |
| GET    | /api/auth/me        | Logado      | Retorna dados do usuário logado   |
| POST   | /api/comments       | Qualquer um, sem autenticação | Envia um comentário |
| GET    | /api/comments       | Só admin    | Lista todos os comentários        |
| DELETE | /api/comments/:id   | Só admin    | Remove um comentário              |

---

## As vulnerabilidades

Cada uma está marcada no código-fonte com um comentário `⚠️`, para facilitar encontrar.

### 1. SQL Injection (CWE-89)

**Onde:** `backend/src/routes/auth.js`, rota `POST /api/auth/login`.

**O problema:** o e-mail digitado pelo usuário é concatenado direto dentro da string SQL, em vez
de ser passado como parâmetro:

```js
const sql = `
  SELECT id, username, password_hash, role
  FROM users
  WHERE email = '${email}'
`;
const [rows] = await pool.query(sql);
```

O banco recebe um único texto e interpreta tudo como comando SQL — não existe separação entre o
que é código (a query) e o que é dado (o e-mail). Qualquer caractere especial que o usuário digitar
vira parte do comando.

**Como testar:** aponte o `sqlmap` para o endpoint de login, usando o corpo em JSON:

```bash
sqlmap -u "http://localhost:3000/api/auth/login" \
  --data='{"email":"teste@teste.com","password":"x"}' \
  --headers="Content-Type: application/json" \
  --ignore-code=401 --level=3 --risk=2
```

O `--ignore-code=401` é necessário porque `401` é a resposta normal para credencial errada; sem
isso o sqlmap pode confundir a resposta e parar achando que é uma proteção. Técnicas esperadas
(o banco é SQLite, então o sqlmap usa payloads específicos dele, como `RANDOMBLOB` pra atrasar a
resposta): *boolean-based blind* (comparando o comportamento entre uma condição verdadeira e uma
falsa) e *time-based blind* (injetando uma operação pesada e medindo o tempo de resposta).

Vale notar um detalhe prático testado neste laboratório: como a senha ainda é comparada no
código (em JavaScript, não dentro do SQL), um payload como `inexistente@x.com' OR '1'='1` **não
precisa de um e-mail válido** — ele já faz a consulta retornar o primeiro usuário da tabela,
qualquer que seja o e-mail digitado. Se o atacante souber (ou descobrir por outro meio) a senha de
algum usuário cadastrado, o login passa mesmo sem acertar o e-mail dele. E como não há limite de
tentativas (vulnerabilidade 3), dá pra combinar as duas falhas: usar esse payload fixo no campo
e-mail e rodar uma wordlist de senhas comuns só no campo senha, sem precisar nunca saber ou acertar
nenhum e-mail real.

**Impacto:** bypass parcial de autenticação (dispensa o e-mail correto), vazamento total da tabela
`users` via sqlmap (incluindo senhas, já armazenadas em texto puro — ver vulnerabilidade 6), e
potencialmente de qualquer outra tabela do banco.

**Como corrigir:** nunca concatenar entrada do usuário em SQL. Usar sempre parâmetros/prepared
statements, ou um query builder/ORM que faça isso de forma estrutural (Kysely, Prisma, Sequelize,
Knex, etc.):

```js
const [rows] = await pool.query(
  "SELECT id, username, password_hash, role FROM users WHERE email = ?",
  [email]
);
```

Isso já é exatamente como a rota de registro (`/api/auth/register`) consulta o e-mail existente —
compare as duas para ver a diferença na prática.

---

### 2. XSS Armazenado (CWE-79)

**Onde:** `backend/public/script.js`, função `renderComments()`, usada pela aba **Comments**
(visível só para admin). O formulário de envio de comentário (`POST /api/comments`) é público, sem
autenticação.

**O problema:** o conteúdo do comentário é inserido direto no HTML da página via `innerHTML`, sem
nenhum tratamento:

```js
container.innerHTML = comments
  .map((c) => `
    <div class="contact-card">
      <h2>👤 ${c.name}</h2>
      <p>${c.content}</p>
      ...
    </div>
  `)
  .join("");
```

Qualquer tag HTML enviada no campo `name` ou `content` do comentário vira código executável assim
que o admin abre a aba Comments — o atacante não precisa invadir nada, só esperar o admin olhar os
comentários.

**Como testar:** envie um comentário com um payload simples, por exemplo:

```bash
curl -X POST http://localhost:3000/api/comments \
  -H "Content-Type: application/json" \
  -d '{"name":"teste","content":"<script>alert(document.cookie)</script>"}'
```

Faça login como admin e abra a aba Comments — o script é executado no seu próprio navegador.
Como o cookie de sessão não tem `httpOnly` (vulnerabilidade 4), um payload real poderia enviar
`document.cookie` para um servidor externo, sequestrando a sessão do admin.

**Impacto:** roubo de sessão, phishing (sobrescrever a interface com uma tela falsa de login),
qualquer ação que JavaScript consiga fazer no navegador da vítima.

**Como corrigir:** nunca inserir dado de usuário com `innerHTML`. Usar `textContent` ou
`createElement`, que tratam o conteúdo como texto puro, nunca como HTML:

```js
const h2 = document.createElement("h2");
h2.textContent = `👤 ${c.name}`;
const p = document.createElement("p");
p.textContent = c.content;
container.append(h2, p);
```

Complementarmente, um cabeçalho **Content-Security-Policy** (`script-src 'self'`) limita o estrago
mesmo que algum ponto escape dessa proteção.

---

### 3. Força bruta sem limite de tentativas (CWE-307)

**Onde:** `backend/src/routes/auth.js`, rota `POST /api/auth/login`.

**O problema:** o endpoint não tem nenhum controle de tentativas. É possível enviar milhares de
requisições de login seguidas, sem bloqueio.

**Como testar:** com `ffuf` (aceita JSON nativo no corpo, diferente do Hydra, que usa `:` como
separador de campos e por isso não funciona bem em APIs JSON):

```bash
ffuf -u http://localhost:3000/api/auth/login -X POST \
  -H "Content-Type: application/json" \
  -d '{"email":"<email-de-teste>","password":"FUZZ"}' \
  -w senhas.txt -mc 200 -fc 401
```

**Impacto:** qualquer senha fraca de uma wordlist comum é descoberta em segundos.

**Como corrigir:** um middleware de rate limiting por IP (ex.: `express-rate-limit`), limitando o
número de tentativas por janela de tempo, e idealmente MFA como segunda camada. Se o servidor
estiver atrás de um proxy reverso (Nginx, Caddy), é preciso garantir que o `X-Forwarded-For` esteja
sendo repassado corretamente, senão o rate limiting vê todas as origens como o mesmo IP.

---

### 4. Sessão sem assinatura (CWE-384 / gestão de sessão insegura)

**Onde:** `backend/src/routes/auth.js` (criação do cookie) e `backend/src/middleware/auth.js`
(verificação).

**O problema:** a "sessão" é só um JSON puro, sem nenhuma assinatura criptográfica:

```js
const session = JSON.stringify({ id: user.id, username: user.username, role: user.role });
res.cookie("session", session, COOKIE_OPTIONS);
```

E a verificação só faz `JSON.parse` do que está no cookie, sem validar sua origem:

```js
req.user = JSON.parse(session);
```

Isso significa que qualquer pessoa pode **forjar o próprio cookie** e se declarar admin, sem nunca
ter feito login:

```js
document.cookie = 'session={"id":1,"username":"admin","role":"admin"}; path=/';
```

**Como testar:** abra o console do navegador em `localhost:3000`, cole o comando acima e recarregue
a página — a aba Comments (restrita a admin) deve aparecer sem você ter feito login de verdade.

**Impacto:** escalada de privilégio total, sem precisar de senha nem de nenhum outro ataque.

**Como corrigir:** usar um token assinado, como **JWT** (`jsonwebtoken`, já está nas dependências
do projeto), e verificar a assinatura em cada requisição. Um JWT assinado com uma chave secreta
(`JWT_SECRET`, que já está no `.env.example`) impede que o cliente altere o conteúdo sem invalidar
a assinatura.

---

### 5. Cookie sem `httpOnly` (CWE-1004)

**Onde:** `backend/src/routes/auth.js`, `COOKIE_OPTIONS`.

```js
const COOKIE_OPTIONS = {
  httpOnly: false, // <- aqui
  sameSite: "lax",
  secure: false,
  ...
};
```

**O problema:** sem `httpOnly`, o JavaScript da página consegue ler o cookie de sessão via
`document.cookie`. Combinado com o XSS da vulnerabilidade 2, isso vira sequestro de sessão completo
— um payload real não precisaria de `alert()`, bastaria enviar `document.cookie` para um servidor
do atacante.

**Como corrigir:** `httpOnly: true` — o cookie deixa de ser acessível por JavaScript e só é enviado
automaticamente pelo navegador nas requisições HTTP. Em produção, some ainda `secure: true` (só
envia em HTTPS) e `sameSite: "strict"` ou `"lax"` (mitiga CSRF).

---

### 6. Senha armazenada em texto puro (CWE-256 / CWE-312)

**Onde:** `backend/src/routes/auth.js`, rotas de registro e login.

```js
// registro
await pool.query(
  "INSERT INTO users (username, email, password_hash, role) VALUES (?, ?, ?, 'user')",
  [username, email, password] // senha sem hash nenhum
);

// login
if (!user || password !== user.password_hash) { ... } // comparação direta de texto puro
```

**O problema:** se o banco vazar (por exemplo, via a SQL Injection da vulnerabilidade 1), todas as
senhas de todos os usuários ficam expostas imediatamente, em texto legível.

**Como corrigir:** nunca guardar senha em texto puro. Usar um algoritmo de hash lento e com custo de
memória, feito propositalmente para dificultar ataques de força bruta offline — **Argon2id** ou
**bcrypt** (nunca MD5 ou SHA-256 puro, que são rápidos demais e permitem bilhões de tentativas por
segundo em uma GPU):

```js
import argon2 from "argon2";

// registro
const passwordHash = await argon2.hash(password);

// login
const valido = await argon2.verify(user.password_hash, password);
```

---

## Checklist de correção

Se o objetivo for treinar a versão corrigida, a ordem sugerida é:

- [ ] Parametrizar a query de login (vulnerabilidade 1)
- [ ] Trocar `innerHTML` por `textContent`/`createElement` no `renderComments` (vulnerabilidade 2)
- [ ] Adicionar `express-rate-limit` no login (vulnerabilidade 3)
- [ ] Assinar a sessão com JWT (vulnerabilidade 4)
- [ ] `httpOnly: true` no cookie (vulnerabilidade 5)
- [ ] Hash de senha com Argon2id/bcrypt, tanto no registro quanto no login (vulnerabilidade 6)

## Aviso legal

Este repositório existe para fins educacionais, como parte de um trabalho acadêmico sobre
segurança de aplicações web. Rode-o apenas em ambiente local/isolado. Praticar essas técnicas
contra sistemas que não são seus, sem autorização explícita do dono, é crime (no Brasil, Lei
12.737/2012 — "Lei Carolina Dieckmann" — e o Marco Civil da Internet).

## Licença

Uso livre para fins de estudo e ensino.
