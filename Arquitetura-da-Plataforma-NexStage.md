# Arquitetura da Plataforma NexStage

A plataforma **NexStage** adota uma arquitetura baseada em **Microsserviços**, projetada para garantir escalabilidade, desacoplamento de domínios e alta disponibilidade. O sistema é composto por serviços de backend independentes, orquestrados via Docker, e múltiplas interfaces de cliente (Web e Desktop).

## 1. Núcleo da arquitetura (Backend)

O backend é fragmentado em serviços de domínio específico, cada um responsável por uma fatia do negócio. A comunicação externa é centralizada através de um **API Gateway**.

Documentação Swagger: http://177.44.248.76/docs

### API Gateway (Nginx)
Atua como o ponto único de entrada para todas as requisições.
* **Responsabilidade:** Roteamento reverso, balanceamento de carga e terminação SSL.
* **Roteamento:** Direciona tráfego para os serviços competentes:
    * `/auth` → Serviço de Usuários.
    * `/eventos` → Serviço de Eventos.
    * `/certificados` → Serviço de Certificados.

### Microsserviços de domínio
Os serviços foram desenvolvidos majoritariamente em **Python (FastAPI)**, priorizando performance e tipagem estática, com exceção do serviço de notificações em Node.js.

1.  **Serviço de Usuários (Identity Provider):**
    * Gerencia o ciclo de vida de contas, autenticação e perfis.
    * Implementa segurança via JWT (JSON Web Tokens) e controle de acesso baseado em funções (RBAC - *Admin/Superuser*).

2.  **Serviço de Eventos (Core Domain):**
    * Centraliza a lógica de negócio principal: gestão de eventos, processamento de inscrições e registro de presenças.
    * Gera e gerencia Tokens de Check-in para validação via QR Code.

3.  **Serviço de Certificados:**
    * Responsável pela emissão, validação pública e armazenamento de metadados de certificados.
    * Mantém um modelo de dados otimizado para leitura rápida (`CertificadoMetadata`), permitindo validação sem onerar os serviços principais.

4.  **Serviço de Notificações:**
    * Desenvolvido em **Node.js**, atua como um *worker* para envio de e-mails transacionais (confirmação de cadastro, ingressos, etc.).

---

## 2. Estratégia de clientes (Frontend)

A plataforma possui duas interfaces distintas para atender a diferentes contextos de uso.

### Portal Web (React)
A interface padrão para administradores e participantes.
* Consome a API REST através do Gateway.
* Permite gestão completa do sistema e inscrição em eventos.

### App Desktop (Electron - Offline First)
Uma aplicação crítica projetada para operações de **credenciamento e check-in** em locais com conectividade instável ou inexistente.
* **Banco de Dados Local:** Utiliza **SQLite** interno para armazenar réplicas de usuários, inscrições e eventos.
* **Sincronização Bidirecional:**
    * *Download:* Baixa dados do servidor para operação offline.
    * *Upload:* Envia confirmações de presença (`sync_status`) assim que a conexão é restabelecida.
* **Segurança:** Mantém hashes de senha locais para permitir login de operadores mesmo sem internet.

---

## 3. Gestão de dados

A persistência de dados segue o padrão de **Database-per-Service** (banco de dados por serviço), onde cada microsserviço possui seu próprio esquema isolado, garantindo que não haja acoplamento direto em nível de banco de dados.

* **Integridade:** As relações entre domínios (ex: Usuário x Inscrição) são mantidas via referências lógicas (IDs) e não por chaves estrangeiras físicas entre bancos distintos.
* **Auditabilidade:** As entidades principais (Usuários, Eventos, Presenças) possuem campos de *timestamp* (`created_at`, `updated_at`) para rastreabilidade temporal.

![Untitled diagram-2025-11-26-221938](https://github.com/user-attachments/assets/a6a465cb-b910-4bc9-b0e5-e87d8374d125)