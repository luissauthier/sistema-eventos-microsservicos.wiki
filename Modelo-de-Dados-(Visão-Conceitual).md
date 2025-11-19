
# Modelo de Dados (Visão Conceitual)

Esta página descreve o **modelo conceitual** da solução, com foco nas principais entidades usadas pelos serviços:

- Serviço de Usuários (`servico_usuarios`)
- Serviço de Eventos (`servico_eventos`)
- Serviço de Certificados (`servico_certificados`)

Não é um script SQL, mas uma visão de alto nível para entendimento e documentação.

---

## Entidades Principais

### 1. User (Usuário)

Responsável pelos dados de autenticação e perfil.

Campos principais (serviço de usuários):

- `id` (int, PK)
- `username` (string, único)
- `hashed_password` (string)
- `email` (string, único opcional)
- `full_name` (string)
- `cpf` (string, único opcional)
- `telefone` (string)
- `endereco` (string)
- Flags:
  - `is_admin` (bool)
  - `is_superuser` (bool)
  - `is_active` (bool)
  - `is_verified` (bool)

---

### 2. Evento

Representa um evento disponível para inscrição.

Campos principais (serviço de eventos):

- `id` (int, PK)
- `nome` (string)
- `descricao` (text)
- `data_evento` (datetime)
- `template_certificado` (string, ex.: `"default"`, `"dark"`, `"minimal"`)
- `created_at` (datetime)
- `updated_at` (datetime)

---

### 3. Inscricao

Relaciona **usuário** e **evento**, representando a participação daquele usuário no evento.

Campos principais:

- `id` (int, PK)
- `evento_id` (FK → Evento.id)
- `usuario_id` (FK → User.id)
- `usuario_username` (string – snapshot do username)
- `status` (enum/string):
  - `ATIVA`
  - `CANCELADA`
- `created_at` (datetime)
- `updated_at` (datetime)

---

### 4. Presenca

Registra o **check-in** de uma inscrição em um evento.

Campos principais:

- `id` (int, PK)
- `inscricao_id` (FK → Inscricao.id)
- `usuario_id` (FK → User.id)
- `evento_id` (FK → Evento.id)
- `origem` (enum/string):
  - `ADMIN`
  - `QR_CODE`
  - `SINCRONIZADO` (offline)
- `data_checkin` (datetime)

Regras importantes:

- Cada inscrição deve ter **no máximo uma presença**.
- A existência de `Presenca` impede cancelamento da inscrição.

---

### 5. CheckinToken

Token de uso único para check-in via QR Code.

Campos principais:

- `id` (int, PK)
- `evento_id` (FK → Evento.id)
- `token` (string/UUID, único)
- `data_expiracao` (datetime)
- `is_active` (bool)

Uso:

- Gerado via `/admin/checkin/generate`
- Consumido via `/checkin-qr/{token}`

---

### 6. Certificado

Certificado emitido para uma determinada inscrição, com **snapshot** dos dados.

Campos principais (serviço de certificados):

- `id` (int, PK)
- `inscricao_id` (int)
- `usuario_id` (int)
- `evento_id` (int)

Snapshot de usuário:

- `usuario_nome` (string)
- `usuario_email` (string)

Snapshot de evento:

- `evento_nome` (string)
- `evento_data` (datetime)

Outros campos:

- `codigo_unico` (string, hash/UUID)
- `origem_automatica` (bool)
- `template_certificado` (string)
- `data_emissao` (datetime)

Regras:

- Um certificado por inscrição (idempotência).
- Dados de snapshot garantem que o certificado é estável mesmo se o usuário ou evento forem alterados depois.

---

## Diagrama Conceitual (Mermaid)

```mermaid
erDiagram
    USER ||--o{ INSCRICAO : "faz"
    EVENTO ||--o{ INSCRICAO : "recebe"
    INSCRICAO ||--o{ PRESENCA : "gera"
    EVENTO ||--o{ PRESENCA : "tem"
    EVENTO ||--o{ CHECKINTOKEN : "gera"
    INSCRICAO ||--o{ CERTIFICADO : "gera"

    USER {
        int id
        string username
        string email
        bool is_admin
    }

    EVENTO {
        int id
        string nome
        datetime data_evento
        string template_certificado
    }

    INSCRICAO {
        int id
        int usuario_id
        int evento_id
        string status
    }

    PRESENCA {
        int id
        int inscricao_id
        int usuario_id
        int evento_id
        string origem
    }

    CHECKINTOKEN {
        int id
        int evento_id
        string token
        datetime data_expiracao
        bool is_active
    }

    CERTIFICADO {
        int id
        int inscricao_id
        string codigo_unico
        string usuario_nome
        string evento_nome
        string template_certificado
    }
````

---

## Resumo dos Relacionamentos

* Um **User** pode ter várias **Inscricoes**.
* Um **Evento** pode ter várias **Inscricoes**.
* Cada **Inscricao** pode ter **uma Presenca** (ou nenhuma).
* Um **Evento** pode ter vários **CheckinTokens**.
* Cada **Inscricao** pode gerar **um Certificado**.

Isso atende ao requisito de documentação do **modelo de banco de dados** no nível conceitual.
Para o nível físico (tabelas e tipos exatos), pode-se gerar o schema a partir dos `models` SQLAlchemy em cada serviço.



