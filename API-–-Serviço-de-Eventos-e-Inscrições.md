# API – Serviço de Eventos e Inscrições

Base URL (via gateway): `http://<host>/`

O **servico_eventos** é o núcleo do sistema. Ele gerencia:

- Eventos
- Inscrições
- Cancelamentos
- Presenças (check-in)
- Tokens de QR Code
- Integrações com Certificados
- Integrações com Notificações
- Sincronização offline

---

# 1. Eventos

## GET `/eventos`
Lista todos os eventos cadastrados.

- **Auth**: público  
- **Resposta**: `List[Evento]`

---

## GET `/eventos/{id}`
Retorna dados de um único evento.

- **Auth**: público  
- **Resposta**: `Evento` ou 404  
- **Erros**:
  - `Evento não encontrado`

---

## POST `/admin/eventos`
Cria um novo evento.

- **Auth**: Bearer (admin)  
- **Body (EventoCreate)**:
  - `nome`
  - `descricao`
  - `data_evento`
  - `template_certificado`
- **Resposta**: `Evento`  
- **Logging**: `evento_created` com `evento_id`

---

## PATCH `/admin/eventos/{id}`
Atualiza dados de um evento.

- **Auth**: Bearer (admin)  
- **Body (EventoUpdate – parcial)**  
- **Processo**:
  - Atualiza apenas campos enviados.
  - Registro de `updated_at`.
- **Resposta**: `Evento` atualizado  
- **Erros**:
  - `Evento não encontrado`  
- **Logging**: `evento_updated`

---

# 2. Inscrições (Participant)

## POST `/inscricoes`
Cria ou reativa uma inscrição para o usuário autenticado.

- **Auth**: Bearer (user)
- **Body (InscricaoCreate)**:  
  - `evento_id`
- **Comportamento detalhado**:
  - Se **nunca existiu** inscrição → cria.
  - Se existe e está **CANCELADA** → reativa.
  - Se existe e está **ATIVA** → retorna existente (idempotência).
- **Notificação automática**:
  - Envia e-mail `tipo: "inscricao"` usado pelo serviço de notificações.
- **Resposta**: `Inscricao`

---

## GET `/inscricoes/me`
Lista inscrições do usuário logado.

- **Auth**: Bearer  
- **Resposta**: `List[InscricaoDetalhes]`  
  - Inclui:
    - evento (joinedload)
    - presenças (selectinload)

---

## GET `/inscricoes/{id}`
Consulta uma inscrição do usuário.

- **Auth**: Bearer  
- **Regra de segurança**:
  - Usuário só pode acessar inscrições **dele mesmo**.
- **Erros**:
  - 404 se não existe
  - 403 se não pertence ao usuário
- **Resposta**: `Inscricao`

---

## PATCH `/inscricoes/{id}/cancelar`
Cancela uma inscrição (não remove do banco).

- **Auth**: Bearer  
- **Body (InscricaoCancelamento)**:
  - `justificativa`
- **Regras**:
  - Não pode cancelar se já houver presença.
- **Efeitos**:
  - Atualiza `status = CANCELADA`
  - Envia notificação `tipo: "cancelamento"`
- **Resposta**:
  ```json
  { "message": "Inscrição cancelada com sucesso." }

---

# 3. Gestão Administrativa de Inscrições

## GET `/admin/inscricoes/all`

Lista todas as inscrições do sistema.

* **Auth**: Bearer (admin)
* **Resposta**: `List[Inscricao]`

---

## POST `/admin/inscricoes`

Cria inscrição para terceiros (admin).

* **Auth**: Bearer (admin)
* **Body (InscricaoAdminCreate)**:

  * `evento_id`
  * `usuario_id`
* **Processo**:

  * Faz requisição interna ao `servico_usuarios` para buscar dados do usuário.
  * Se inscrição já existe, retorna existente.
* **Notificação**:

  * Dispara e-mail de inscrição.
* **Resposta**: `Inscricao`

---

# 4. Presenças / Check-in Manual (Admin)

## POST `/admin/presencas/checkin`

Registra presença manual de uma inscrição.

* **Auth**: Bearer (admin)
* **Body (PresencaCreate)**:

  * `inscricao_id`
  * `origem`
* **Regras**:

  * Se já existe presença → retorna existente (idempotência)
* **Efeitos**:

  * Emite certificado automático via `servico_certificados`
  * Envia notificação `tipo: "checkin"`
* **Resposta**: `Presenca`

---

# 5. Check-in por QR Code (Participante)

## POST `/checkin-qr/{token_uuid}`

Consome um token de check-in gerado para um evento.

* **Auth**: Bearer (usuário logado no portal)
* **Processo**:

  1. Valida token ativo e dentro da validade.
  2. Se o usuário **não está inscrito**, cria inscrição rápida.
  3. Se estava **CANCELADA**, reativa.
  4. Registra presença (`origem = QR_CODE`).
  5. Invalida token.
  6. Emite certificado automático.
  7. Envia notificação de check-in.
* **Resposta (CheckinQRCodeResult)**:

  ```json
  {
    "message": "...",
    "inscricao_id": 123,
    "presenca_registrada": true
  }

---

# 6. Geração de Token de QR Code (Admin)

## POST `/admin/checkin/generate`

Gera um token de check-in de uso único.

* **Auth**: Bearer (admin)
* **Body (CheckinTokenCreate)**:

  * `evento_id`
  * `duracao_minutos`
* **Resposta**:

  ```json
  {
    "token": "<uuid>",
    "evento_id": 123,
    "data_expiracao": "...",
    "is_active": true,
    "url_publica": "http://localhost/checkin-qr/<uuid>"
  }
  ```

---

# 7. Sincronização Offline

## POST `/admin/sync/presencas`

Recebe lote de presenças coletadas offline.

* **Auth**: Bearer (admin)
* **Body (SyncPayload)**
  Lista de presenças com:

  * `inscricao_id`
  * `data_checkin`
* **Processo**:

  * Ignora inscrições inexistentes.
  * Ignora presenças já registradas.
  * Registra presenças com origem `SINCRONIZADO`.
* **Resposta**:

  ```json
  {
    "sincronizadas": 10,
    "ids": [1,2,3,...]
  }
  ```

---

# 8. Certificados (Facade dentro do Serviço de Eventos)

## GET `/certificados/validar/{codigo}`

Validação pública de certificado.

* **Auth**: público
* **Resposta**:

  * `{ "valido": false }`
  * `{ "valido": true, ... }`

---

## POST `/admin/certificados/emissao`

Emite certificado manualmente.

* **Auth**: Bearer (admin)
* **Query param**:

  * `inscricao_id`
* **Regras**:

  * Idempotência: se já existe, retorna existente.
* **Resposta**: `Certificado`

---

# 9. Integrações Internas

O `servico_eventos` conversa diretamente com:

### servico_usuarios

* Buscar dados completos do usuário.
* Garantir e-mail atualizado para notificações e certificados.

### servico_certificados

* Emissão automática após check-in.
* Emissão manual via admin.

### servico_notificacoes

* Enviar notificações:

  * inscrição
  * cancelamento
  * check-in

---

# 10. Logging e Auditoria

O serviço possui middleware dedicado:

```python
@app.middleware("http")
async def log_requests(request, call_next)
```

Registra:

* caminho (`path`)
* método (`method`)
* status HTTP
* tempo de resposta (`duration_ms`)
* `request_id` (via RequestIDMiddleware)

Logs de domínio:

* `evento_created`
* `evento_updated`
* `notification_sent`
* `notification_failed`
* `certificado_emitido_qr_code`
* `falha_integracao_certificado`

Atende ao requisito de **registro completo das ações e requisições**.

