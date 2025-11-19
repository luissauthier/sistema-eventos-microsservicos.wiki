# 📘 Documentação do Projeto – NexStage Eventos

Bem-vindo ao Wiki oficial do sistema **NexStage Eventos**, uma plataforma completa para:

- Gestão de eventos
- Inscrições
- Check-in tradicional e por QR Code
- Emissão e validação de certificados
- Envio de notificações automáticas
- Controle de acesso baseado em JWT (user/admin)
- Arquitetura orientada a microsserviços

Use este índice para navegar pela documentação.

---

# 📚 1. Visão Geral do Sistema

### ▶️ [Arquitetura da Solução](Arquitetura-da-Solucao)
Diagramas, visão geral dos microsserviços, fluxo completo (inscrição → check-in → certificado) e interações entre os componentes.

### ▶️ [API Gateway (Nginx)](API-Gateway)
Roteamento entre serviços, estrutura das rotas internas, convenções e responsabilidades de cada prefixo.

---

# 🔐 2. Segurança e Boas Práticas

### ▶️ [Segurança, Autenticação e Controle de Acesso](Seguranca-e-Controle-de-Acesso)
Documentação completa sobre:
- JWT
- Perfis user/admin
- Proteção de endpoints
- Logs e Request ID
- Recomendações para produção

---

# 🗄️ 3. Modelo de Dados

### ▶️ [Modelo de Banco de Dados (Conceitual)](Modelo-de-Dados)
ER Diagram (Mermaid), entidades principais, relacionamentos e snapshots garantidos.

---

# 🧩 4. Documentação dos Serviços

Cada serviço possui documentação detalhada dos endpoints, regras de negócio e efeitos colaterais.

### ▶️ **Serviço de Usuários**
`servico_usuarios`  
Autenticação, criação de usuários, atualização de perfil, permissões de administrador.  
➡️ [Documentação Completa](API-Servico-de-Usuarios)

### ▶️ **Serviço de Eventos e Inscrições**
`servico_eventos`  
CRUD de eventos, inscrições, cancelamentos, check-in manual, QR Code, sincronização offline e integração com outros serviços.  
➡️ [Documentação Completa](API-Servico-de-Eventos)

### ▶️ **Serviço de Certificados**
`servico_certificados`  
Emissão automática e manual, validação pública, listagem do usuário e do admin.  
➡️ [Documentação Completa](API-Servico-de-Certificados)

### ▶️ **Serviço de Notificações**
`servico_notificacoes`  
Envio de e-mails transacionais (inscrição, cancelamento, check-in).  
➡️ [Documentação Completa](Servico-de-Notificacoes)

---

# 🖼️ 5. Fluxos e Casos de Uso (opcional – recomendado)

**Sugestões de páginas futuras:**

- ▶️ *Fluxo: Inscrição de Usuário*
- ▶️ *Fluxo: Check-in via QR Code*
- ▶️ *Fluxo: Emissão Automática de Certificado*
- ▶️ *Erro e Tratamento Centralizado (ServiceError)*

Se quiser, posso gerar essas páginas automaticamente.

---

# 🧪 6. Testes, Logs e Observabilidade (opcional)

Sugestões de documentação adicional:

- Estrutura de logs por serviço
- Exemplos de eventos de log (`certificado_issued_auto`, `notification_failed`)
- Checklist para produção
- Métricas recomendadas (Prometheus)

---

# 🧯 7. Manutenção e Operação (opcional)

Propostas futuras:

- Instruções de deploy
- Variáveis de ambiente
- Docker Compose explicado
- Estratégia de backup
- Rotinas de monitoramento

---

