# API Gateway (Nginx)

O **API Gateway** expõe todos os serviços em uma única origem HTTP (ex.: `http://localhost`) e roteia as requisições internamente via Docker network.  
Ele também normaliza alguns headers de proxy (IP real do cliente, protocolo, etc.).

---

## Visão Geral

- Porta de escuta: `80`
- Frontend (React) exposto em `/`
- Serviços de backend roteados por prefixo de URL:
  - `/auth` e `/usuarios` → `servico_usuarios:8000`
  - `/eventos`, `/inscricoes`, `/presencas`, `/checkin-qr`, `/admin/...` → `servico_eventos:8000`
  - `/certificados` e `/admin/certificados` → `servico_certificados:8000`
  - `/emails` → `servico_notificacoes:8004`

---

## Arquivo de Configuração

```nginx
worker_processes 1;

events {}

http {

    server {
        listen 80;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # ================================
        #  PORTAL WEB (FRONTEND)
        # ================================
        location / {
            proxy_pass http://portal-web:3000/;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
        }

        # ================================
        #  SERVIÇO DE USUÁRIOS
        # ================================
        location /auth {
            proxy_pass http://servico_usuarios:8000;
        }

        location /usuarios {
            proxy_pass http://servico_usuarios:8000;
        }

        # ================================
        #  SERVIÇO DE EVENTOS
        # ================================
        location /eventos {
            proxy_pass http://servico_eventos:8000;
        }

        location /inscricoes {
            proxy_pass http://servico_eventos:8000;
        }

        location /presencas {
            proxy_pass http://servico_eventos:8000;
        }

        # Rotas ADMIN
        location /admin/eventos {
            proxy_pass http://servico_eventos:8000;
        }

        location /admin/inscricoes {
            proxy_pass http://servico_eventos:8000;
        }

        location /admin/presencas {
            proxy_pass http://servico_eventos:8000;
        }

        location /admin/sync {
            proxy_pass http://servico_eventos:8000;
        }

        location /admin/checkin/generate {
            proxy_pass http://servico_eventos:8000;
        }
        
        location /checkin-qr {
            proxy_pass http://servico_eventos:8000;
        }

        # ================================
        #  SERVIÇO DE CERTIFICADOS
        # ================================
        location /certificados {
            proxy_pass http://servico_certificados:8000;
        }

        location /admin/certificados {
            proxy_pass http://servico_certificados:8000;
        }

        # ================================
        #  SERVIÇO DE NOTIFICAÇÕES (NODE)
        # ================================
        location /emails {
            proxy_pass http://servico_notificacoes:8004;
        }
    }
}

```

---

## Convenções de Roteamento

* **Portal Web**

  * `GET /` → React (SPA) servido em `portal-web:3000`

* **Serviço de Usuários (`servico_usuarios`)**

  * `POST /auth`
  * `GET/POST/PATCH /usuarios...`

* **Serviço de Eventos (`servico_eventos`)**

  * `GET /eventos`
  * `POST /inscricoes`, `GET /inscricoes/me`, etc.
  * `POST /admin/eventos`, `/admin/inscricoes`, `/admin/presencas`, `/admin/sync/presencas`
  * `POST /admin/checkin/generate`
  * `POST /checkin-qr/{token}`

* **Serviço de Certificados (`servico_certificados`)**

  * `GET /certificados/validar/{codigo}`
  * `GET /certificados/me`
  * `GET /admin/certificados`
  * `POST /admin/certificados/emissao`

* **Serviço de Notificações (`servico_notificacoes`)**

  * `POST /emails`

---

## Observações de Segurança

* O **Gateway não faz autenticação**: ele apenas encaminha os headers (incluindo `Authorization`) para os serviços.
* A validação do **JWT** é responsabilidade de cada serviço (Usuários, Eventos, Certificados).
* Em produção, é possível evoluir o gateway para:

  * Forçar HTTPS.
  * Adicionar rate limiting.
  * Bloquear caminhos internos (ex.: `/interno/...`) para acesso público.
