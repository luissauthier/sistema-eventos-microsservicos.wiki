# API – Serviço de Usuários

Base URL (via gateway): `http://<host>/`

Rotas principais: `/auth`, `/usuarios`.

---

## Autenticação

- **Esquema**: JWT Bearer Token
- Endpoints públicos:
  - `POST /auth` – login
  - `POST /usuarios` – criação de usuário
- Endpoints autenticados:
  - `GET /usuarios/me`
  - `PATCH /usuarios/me`
- Endpoints administrativos:
  - `GET /usuarios`
  - `GET /usuarios/{id}` (uso admin/interno)

> O token é gerado em `/auth` e deve ser enviado no header:
> `Authorization: Bearer <token>`

---

## Endpoints

### POST `/usuarios`

Cria um novo usuário.

- **Auth**: público  
- **Body (UserCreate – resumo)**:
  - `username` (string, obrigatório)
  - `password` (string, obrigatório)
  - `email` (string, opcional)
  - `full_name` (string, opcional)
  - `cpf` (string, opcional, único)
  - `telefone` (string, opcional)
  - `endereco` (string, opcional)
- **Regras de negócio**:
  - Falha se `username` já estiver cadastrado.
  - Falha se `cpf` já estiver cadastrado (quando informado).
  - Senha é armazenada como hash (`hashed_password`).
  - Flags internas **não** vêm do cliente:
    - `is_admin = False`
    - `is_superuser = False`
    - `is_active = True`
    - `is_verified = False`
- **Resposta**: objeto `User` (sem senha).
- **Logging**:
  - Evento `user_created` com `username`.

---

### POST `/auth`

Realiza login e retorna um token JWT.

- **Auth**: público  
- **Body**: `application/x-www-form-urlencoded` (padrão OAuth2)
  - `username`
  - `password`
- **Processo**:
  - Busca usuário por `username`.
  - Valida senha usando `auth.verify_password`.
  - Gera token com `auth.create_access_token`:
    - `sub`: username
    - `roles`: `["admin"]` se `is_admin=True`, senão `["user"]`.
- **Resposta** (`Token`):
  ```json
  {
    "access_token": "<jwt>",
    "token_type": "bearer"
  }

* **Erros**:

  * 401 se credenciais inválidas.
* **Logging**:

  * Evento `login_success` com `username`.

---

### GET `/usuarios/me`

Retorna os dados do usuário autenticado.

* **Auth**: Bearer
* **Dependência**: `current_user: models.User = Depends(auth.get_current_user)`
* **Descrição**:

  * Usa o token JWT para carregar o usuário do banco.
* **Resposta**: `UserAdmin` (inclui campos administrativos como flags).

---

### PATCH `/usuarios/me`

Atualiza os dados do próprio usuário.

* **Auth**: Bearer
* **Body (UserUpdate – parcial)**:

  * Campos opcionais: `email`, `full_name`, `telefone`, `endereco`, etc.
* **Regras**:

  * Se `email` for alterado:

    * Verifica se não está sendo usado por outro usuário.
* **Processo**:

  * Faz `model_dump(exclude_unset=True)` do payload.
  * Atualiza apenas campos enviados.
  * Comita as alterações e retorna o usuário atualizado.
* **Resposta**: `User`
* **Logging**:

  * Evento `user_updated` com `username`.

---

### GET `/usuarios`

Lista todos os usuários (admin-only).

* **Auth**: Bearer com role `"admin"`
* **Dependência**: `user=Depends(require_roles("admin"))`
* **Descrição**:

  * Retorna lista de todos os usuários cadastrados.
* **Resposta**: `List[UserAdmin]`

---

### GET `/usuarios/{id}`

Consulta usuário por ID (admin/interno).

> No código, este endpoint aparece duas vezes com o mesmo path e mesma assinatura, com comentários sobre uso interno.
> Em um ambiente real, é recomendado consolidar num único endpoint e proteger com role admin ou **service token**.

* **Auth**:

  * Ideal: Bearer com role `"admin"` ou validação de token de serviço (para chamadas entre microsserviços).
* **Parâmetros**:

  * `id` (int): identificador do usuário.
* **Processo**:

  * Busca `User` por `id`.
* **Resposta**:

  * `UserAdmin` se encontrado.
  * 404 se não encontrado.

---

## Logging e Middleware

O serviço utiliza a infraestrutura corporativa de logging:

* `configure_logger("servico_usuarios")`
* `RequestIDMiddleware`:

  * Gera `request_id` por requisição.
* Middleware `request_logger`:

  * Medição de tempo (`duration_ms`).
  * Loga:

    * `path`
    * `method`
    * `status`
    * `duration_ms`
    * `request_id`
  * Evento: `request_completed`.

Esses logs atendem ao requisito de **registro de tudo que trafega pela API de usuários**, permitindo auditoria e correlação com outros serviços.

