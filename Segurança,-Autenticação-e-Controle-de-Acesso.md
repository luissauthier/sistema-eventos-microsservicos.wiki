# Segurança, Autenticação e Controle de Acesso

Esta página documenta todos os requisitos de segurança adotados na solução:

- **Autenticação**
- **Autorização (perfis: usuário/admin)**
- **Registro de logs**
- **Tracing (Request ID)**
- **Pontos públicos vs restritos**
- **Boas práticas para produção**

Todo o sistema segue o modelo **token-based** com isolamento por microsserviços.

---

# 1. Autenticação (JWT)

A autenticação é centralizada no **serviço de usuários** (`servico_usuarios`).  
O fluxo é:

1. O usuário envia `username` + `password` para:
```

POST /auth

````
2. O serviço valida as credenciais.
3. Emite um **JWT** contendo:
- `sub`: username
- `roles`: lista de permissões (ex.: `"user"` ou `"admin"`)

Exemplo de resposta:

```json
{
"access_token": "<jwt>",
"token_type": "bearer"
}
````

O token deve ser enviado em todas as requisições protegidas:

```
Authorization: Bearer <jwt>
```

---

# 2. Autorização e Perfis de Acesso

Os serviços usam validação explícita via dependências FastAPI:

* `get_current_user` → exige token válido
* `get_current_admin_user` → exige token válido **com role admin**
* `require_roles("admin")` → usado no `servico_usuarios`

## Perfis

### Perfil **Usuário**

Permissões:

* Listar eventos
* Criar/cancelar inscrições
* Ver inscrições próprias
* Fazer check-in via QR
* Ver certificados próprios
* Atualizar dados pessoais (`PATCH /usuarios/me`)

### Perfil **Admin**

Possui todas as permissões do usuário **e mais**:

* Criar e editar eventos
* Criar inscrição para terceiros
* Listar todas as inscrições
* Registrar presença manual
* Gerar tokens de QR Code
* Sincronizar presenças offline
* Emitir certificados manualmente
* Listar todos os certificados
* Listar todos os usuários

---

# 3. Endpoints Públicos vs Protegidos

## Públicos (não exigem token)

* `POST /usuarios` – criação de usuário
* `POST /auth` – login
* `GET /eventos`
* `GET /eventos/{id}`
* `GET /certificados/validar/{codigo}`
* Healthchecks (`GET /` de cada serviço)

## Protegidos – Usuário autenticado

* `GET /usuarios/me`
* `PATCH /usuarios/me`
* `GET /inscricoes/me`
* `POST /inscricoes`
* `PATCH /inscricoes/{id}/cancelar`
* `GET /inscricoes/{id}`
* `POST /checkin-qr/{token}`

## Protegidos – Admin

* `/admin/eventos`
* `/admin/inscricoes`
* `/admin/presencas/checkin`
* `/admin/checkin/generate`
* `/admin/sync/presencas`
* `/admin/certificados`
* `POST /admin/certificados/emissao`
* `GET /usuarios` (apenas via `servico_usuarios`)

---

# 4. Logging (Requisito: “registro de tudo que trafega nas APIs”)

Todos os microsserviços usam a infraestrutura corporativa:

### ✦ `RequestIDMiddleware`

* Atribui um `request_id` para cada requisição.
* Propaga o ID para logs.
* Permite rastrear fluxo entre microsserviços (ex.: Eventos → Certificados → Notificações).

### ✦ Logging de requisições HTTP

Cada serviço possui middleware próprio:

**Exemplo — servico_usuarios**

```python
@app.middleware("http")
async def request_logger(request, call_next):
    start = time.time()
    response = await call_next(request)
    duration = (time.time() - start) * 1000

    logger.info(
        "request_completed",
        extra={
            "path": request.url.path,
            "method": request.method,
            "status": response.status_code,
            "duration_ms": duration,
            "request_id": getattr(request.state, "request_id", None)
        }
    )
    return response
```

**servico_eventos** possui middleware similar (`log_requests`).
**servico_certificados** usa o mesmo padrão de logging corporativo.

### ✦ Logging de domínio

Cada ação relevante é registrada:

* `user_created`
* `login_success`
* `user_updated`
* `evento_created`
* `evento_updated`
* `notification_sent`
* `notification_failed`
* `certificado_issued_manual`
* `certificado_issued_auto`
* `certificado_emitido_qr_code`
* `falha_integracao_certificado`

Isso permite auditoria completa e rastreamento de todas as operações.

---

# 5. Segurança entre microsserviços

Hoje, a comunicação interna é feita dentro da **Docker Network**, que já oferece:

* Acesso interno isolado
* Sem exposição externa de portas (exceto gateway)
* Segurança “por parede” (isolamento de rede)

### Melhorias recomendadas para produção:

* Tokens de serviço (Service-to-Service Authentication)
* Mutual TLS (mTLS)
* Rate limiting no Nginx
* Restrição de paths internos (ex.: `/interno/*`)
* Logs enviados para ELK / Loki / Sentry

---

# 6. Estrutura do JWT

O token criado segue o padrão:

```
Header:
{ "alg": "HS256", "typ": "JWT" }

Payload:
{
  "sub": "<username>",
  "roles": ["user"] ou ["admin"],
  "exp": <timestamp>
}
```

Validação é feita por:

* `auth.get_current_user` (serviço usuários)
* `get_current_user` (serviço eventos)
* `get_current_admin_user` (serviços eventos e certificados)

---

# 7. Resumo das Garantias de Segurança

* ✔ Autenticação via JWT
* ✔ Autorização por perfil (user/admin)
* ✔ Logs completos de todas as requisições
* ✔ Request ID para correlação entre serviços
* ✔ Isolamento de rede entre microsserviços
* ✔ Snapshot de dados sensíveis em certificados (integridade histórica)
* ✔ Idempotência em operações críticas (inscrição, certificação, presenças)

---

# 8. Próximos Passos Possíveis (Futuro)

* Implementar Service Tokens para chamadas internas (Usuários ↔ Eventos ↔ Certificados)
* Adicionar auditoria de alterações de dados (ex.: alteração de e-mail)
* Criar dashboards de observabilidade
* Configurar rate limiting no gateway
* Gerar revogação de tokens


