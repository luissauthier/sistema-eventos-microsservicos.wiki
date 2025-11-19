# Serviço de Notificações (Node.js)

O **servico_notificacoes** é responsável por enviar e-mails transacionais do sistema, como:

- Confirmação de inscrição
- Cancelamento de inscrição
- Confirmação de check-in
- Emissão de certificado  
*(opcional – depende de configuração)*

Este serviço recebe solicitações via HTTP e dispara o envio de e-mails (ex.: SMTP, serviço externo ou mock, dependendo do ambiente).

---

# 1. Visão Geral

- **Tecnologia:** Node.js  
- **Exposição via gateway:** `/emails`  
- **Porta interna:** 8004  
- **Chamado exclusivamente pelo servico_eventos**  
- **Modelo de payload simples e padronizado**

Exemplo:

```json
{
  "tipo": "inscricao",
  "destinatario": "usuario@exemplo.com",
  "nome": "João da Silva",
  "nome_evento": "Palestra sobre IA"
}
```

# 2. Endpoint Principal

## POST <code inline="">/emails
Responsável por enviar um e-mail baseado no tipo informado.</p>
* **Auth:** interna (chamado via Docker network)</p>**
* **Uso externo:** não recomendado – somente via gateway</p>**
* **Body esperado:**

```json
{
  "tipo": "inscricao" | "cancelamento" | "checkin",
  "destinatario": "email do usuário",
  "nome": "Nome do usuário",
  "nome_evento": "Nome do evento"
}
```

### Tipos suportados
`inscricao`
`cancelamento`
`checkin`

### Regras</h3>
<ol>
<li>
<p><strong>destinatario</strong> deve ser informado exceto em notificações específicas.</p>
</li>
<li>
<p>Campos adicionais podem ser incluídos conforme templates de e-mail evoluem.</p>
</li>
<li>
<p>Não há validação rígida do payload — responsabilidade dos serviços upstream (eventos/usuários).</p>
</li>
</ol>
<h3>Resposta (exemplo)</h3>
<pre><code class="language-json">{
  "status": "ok",
  "message": "Email enviado"
}
</code></pre>
<hr>
<h1>3. Integração com o Serviço de Eventos</h1>
<p>O <strong>servico_eventos</strong> usa este serviço em vários pontos:</p>
<h3>📌 Notificação de inscrição</h3>
<pre><code class="language-ts">payload = {
  tipo: "inscricao",
  destinatario: user.email,
  nome: user.full_name,
  nome_evento: evento.nome
}
</code></pre>
<p>Chamado no endpoint:</p>
<pre><code>POST /inscricoes
</code></pre>
<p>E também no caso de reinscrição.</p>
<hr>
<h3>📌 Notificação de cancelamento</h3>
<p>Chamado em:</p>
<pre><code>PATCH /inscricoes/{id}/cancelar
</code></pre>
<p>Payload:</p>
<pre><code class="language-json">{
  "tipo": "cancelamento",
  "destinatario": "&lt;email&gt;",
  "nome": "&lt;usuario&gt;",
  "nome_evento": "&lt;evento&gt;"
}
</code></pre>
<hr>
<h3>📌 Notificação de check-in</h3>
<p>O check-in pode ocorrer de duas formas:</p>
<ul>
<li>
<p>Manual:</p>
<ul>
<li>
<p><code inline="">POST /admin/presencas/checkin</code></p>
</li>
</ul>
</li>
<li>
<p>Via QR Code:</p>
<ul>
<li>
<p><code inline="">POST /checkin-qr/{token}</code></p>
</li>
</ul>
</li>
</ul>
<p>Em ambos os casos, o serviço envia:</p>
<pre><code class="language-json">{
  "tipo": "checkin",
  "destinatario": "&lt;email&gt;",
  "nome": "&lt;nome_usuario&gt;",
  "nome_evento": "&lt;nome_evento&gt;"
}
</code></pre>
<hr>
<h1>4. Mecanismo de Reenvio (Retry)</h1>
<p>O <strong>servico_eventos</strong> implementa um mecanismo de retry:</p>
<pre><code class="language-python">for attempt in range(3):
    try:
        await client.post(NOTIFICATION_URL, json=payload)
        return
    except:
        await asyncio.sleep(delay)
        delay *= 2
</code></pre>
<p>Características:</p>
<ul>
<li>
<p><strong>3 tentativas</strong></p>
</li>
<li>
<p><strong>Backoff exponencial</strong> (0.5 → 1 → 2 segundos)</p>
</li>
<li>
<p><strong>Logs detalhados</strong>:</p>
<ul>
<li>
<p><code inline="">notification_sent</code></p>
</li>
<li>
<p><code inline="">notification_failed</code></p>
</li>
</ul>
</li>
</ul>
<p>Isso atende ao requisito de <em>resiliência</em>.</p>
<hr>
<h1>5. Logging</h1>
<p>O serviço de notificações deve:</p>
<ul>
<li>
<p>Registrar envio bem-sucedido.</p>
</li>
<li>
<p>Registrar tentativas com erro.</p>
</li>
<li>
<p>Registrar payloads enviados (pelo menos o tipo da notificação e o e-mail).</p>
</li>
</ul>
<p>Como o código completo não foi fornecido, assumimos o seguinte padrão:</p>
<pre><code class="language-ts">console.log({
  event: "notification_sent",
  tipo,
  destinatario
})
</code></pre>
<hr>
<h1>6. Segurança</h1>
<p>Como o serviço está na rede interna do Docker Compose, chamadores externos <strong>não têm acesso direto</strong>.</p>
<p>Boas práticas aplicáveis:</p>
<ul>
<li>
<p>Somente o API Gateway expõe <code inline="">/emails</code> externamente (se desejado).</p>
</li>
<li>
<p>O serviço <strong>não exige autenticação própria</strong> pois o acesso é restrito ao ambiente interno.</p>
</li>
<li>
<p>Em produção, recomenda-se:</p>
<ul>
<li>
<p>Service Token para chamadas internas</p>
</li>
<li>
<p>mTLS entre serviços</p>
</li>
<li>
<p>Rate limiting no gateway (proteção contra flooding)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h1>7. Resumo</h1>

Recurso | Detalhes
-- | --
Função | Enviar e-mails transacionais
Endpoint | POST /emails
Quem chama | servico_eventos
Porta interna | 8004
Segurança | Isolado via rede Docker
Tipos suportados | inscrição, cancelamento, check-in
Resiliência | 3 tentativas + backoff exponencial
Logs | success / failure / metadata


<hr>
