# Arquitetura da Solução

## Visão Geral

A solução **NexStage Eventos** é composta por um conjunto de microsserviços, orquestrados atrás de um **API Gateway (Nginx)**.  
O Portal Web consome os serviços exclusivamente via gateway, o que simplifica CORS, autenticação e logging.

### Componentes

- **API Gateway (Nginx)**
  - Roteia todas as requisições HTTP para os serviços internos.
  - Centraliza domínio e porta (ex: `http://localhost`).
  - Encaminha headers padrão (`X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`).

- **Portal Web (React)**
  - Frontend usado por participantes e administradores.
  - Se comunica apenas com o gateway (ex: `/eventos`, `/inscricoes/me`, `/auth`).

- **servico_usuarios (FastAPI)**
  - Autenticação (JWT).
  - Cadastro e gestão de usuários.
  - Endpoints públicos e administrativos.

- **servico_eventos (FastAPI)**
  - Gestão de eventos.
  - Inscrições, cancelamentos e presenças.
  - Geração e consumo de tokens de QR Code.
  - Integração com certificados e notificações.

- **servico_certificados (FastAPI)**
  - Emissão manual e automática de certificados.
  - Consulta dos certificados do usuário.
  - Validação pública de certificados (via código).

- **servico_notificacoes (Node)**
  - Envio de e-mails transacionais (inscrição, cancelamento, check-in etc.).
  - Consumido pelo `servico_eventos`.

---

## Diagrama de Alta Nível

```mermaid
flowchart LR
    browser["Portal Web"] --> gateway["API Gateway (Nginx)"]

    gateway --> serv_usuarios["Serviço de Usuários"]
    gateway --> serv_eventos["Serviço de Eventos"]
    gateway --> serv_certificados["Serviço de Certificados"]
    gateway --> serv_notificacoes["Serviço de Notificações"]

    serv_eventos --> serv_usuarios
    serv_eventos --> serv_certificados
    serv_eventos --> serv_notificacoes
````

### Fluxo Típico (Inscrição → Check-in → Certificado)

1. Usuário se autentica em `/auth` (serviço de usuários) e recebe um **token JWT**.
2. Portal armazena o token e envia o header `Authorization: Bearer <token>` em todas as requisições autenticadas.
3. Usuário acessa `/eventos` (serviço de eventos) e cria uma inscrição em `/inscricoes`.
4. No dia do evento, faz check-in (manual ou via QR Code).
5. O `servico_eventos` chama o `servico_certificados` para emissão automática.
6. O `servico_eventos` também chama o `servico_notificacoes` para envio de e-mail.
7. Usuário pode visualizar certificados em `/certificados/me` e validar via `/certificados/validar/{codigo}`.
