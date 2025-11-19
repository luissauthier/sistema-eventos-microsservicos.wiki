# API – Serviço de Certificados

Base URL (via gateway): `http://<host>/`

O **servico_certificados** é responsável por:

- Emissão automática de certificados (após check-in)
- Emissão manual (admin)
- Validação pública de certificados
- Listagem do usuário autenticado
- Listagem geral (admin)
- Armazenamento de snapshot (usuário + evento) para garantir integridade histórica

---

# 1. Healthcheck

## GET `/`
Retorna o status do serviço.

- **Auth**: público (ambiental)
- **Resposta**:
  ```json
  { "message": "servico_certificados operacional" }


---

# 2. Emissão de Certificado – ADMIN

## POST `/admin/certificados/emissao`

Emissão manual de um certificado por um administrador.

* **Auth**: Bearer (admin)
* **Body (CertificadoEmissaoManual)**:

  * `inscricao_id` (int)
* **Processo**:

  1. Busca dados completos da inscrição no `servico_eventos` via HTTP interno.
  2. Cria snapshot dos dados:

     * Nome do usuário
     * E-mail do usuário
     * Nome do evento
     * Data do evento
     * Template de certificado
  3. Idempotência:

     * Se já existe certificado para a inscrição, retorna existente.
* **Resposta**: `CertificadoDetalhado`
* **Logs**:

  * `certificate_issued_manual`

---

# 3. Emissão Automática – Endpoint Interno

## POST `/interno/certificados/emitir_automatico`

Usado exclusivamente pelo **servico_eventos**.

* **Auth**: interno (rede docker).
  *Em produção, ideal usar um “Service Token”.*
* **Body (payload)**:

  ```json
  {
    "inscricao_id": 1,
    "usuario_id": 10,
    "evento_id": 3,
    "usuario_nome": "João",
    "usuario_email": "email@exemplo.com",
    "evento_nome": "Workshop X",
    "evento_data": "2025-10-01T19:00:00",
    "template_certificado": "default"
  }
  ```
* **Regras**:

  * Certificados são emitidos **uma única vez** por inscrição.
  * Se já existe, retorna existente.
* **Resposta**: `CertificadoSimples`
* **Logs**:

  * `certificate_issued_auto`

---

# 4. Validação Pública de Certificado

## GET `/certificados/validar/{codigo}`

Endpoint público para validação de certificados.

* **Auth**: público
* **Processo**:

  * Busca certificado pelo `codigo_unico`.
* **Resposta**:

  * Se não encontrado:

    ```json
    { "valido": false }
    ```
  * Se encontrado:

    ```json
    {
      "valido": true,
      "evento": "<nome>",
      "usuario": "<nome do participante>",
      "data_emissao": "<timestamp>",
      "template_certificado": "default"
    }
    ```

---

# 5. Certificados do Usuário (Autenticado)

## GET `/certificados/me`

Retorna todos os certificados do usuário autenticado.

* **Auth**: Bearer (user)
* **Resposta**: `List[CertificadoDetalhado]`

Snapshot inclui:

* Nome do evento no momento da emissão
* Nome do usuário no momento da emissão
* Template
* Data de emissão

---

# 6. Listagem Geral – ADMIN

## GET `/admin/certificados`

Lista todos os certificados emitidos, ordenados por data de emissão (desc).

* **Auth**: Bearer (admin)
* **Resposta**: `List[CertificadoListagem]`
* **Campos comuns**:

  * `id`
  * `evento_nome`
  * `usuario_nome`
  * `data_emissao`
  * `origem_automatica`
  * `template_certificado`

---

# 7. Estrutura de Logging

O serviço usa:

* `configure_logger("servico_certificados")`
* `RequestIDMiddleware`
* `service_error_handler`
* Logging para:

  * `certificate_issued_manual`
  * `certificate_issued_auto`
  * Outras exceções tratadas via `ServiceError`

Isso garante rastreabilidade completa de:

* Quem emitiu
* Quando
* A partir de qual inscrição
* Integridade via snapshots (sem depender do estado atual do evento/usuario)

---

# 8. Modelo Conceitual do Certificado

Campos principais armazenados:

* `id`
* `inscricao_id`
* `usuario_id`
* `evento_id`
* `usuario_nome` *(snapshot)*
* `usuario_email` *(snapshot)*
* `evento_nome` *(snapshot)*
* `evento_data` *(snapshot)*
* `codigo_unico`
* `origem_automatica`
* `template_certificado`
* `data_emissao`

Snapshot garante que o certificado **não se altera** mesmo que dados do usuário ou evento mudem.


