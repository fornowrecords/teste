# Implementação do Modelo de Negócio: Agente de Procurement Internacional (PMEs)

Este documento responde às 8 perguntas operacionais com foco em execução **€0-10/mês** (primeiros 6 meses), priorizando simplicidade, automação progressiva e controlo de churn.

## 1) Workflow N8N: TED RSS diário → filtro CPV → multi-lote → score → Sheets → alerta

## 1.1 Desenho do workflow (nós)

1. **Cron** (08:00, diário)
2. **Set (CPVs)**: lista CPV por nicho/cliente (ex.: `33141000, 39518000, 33192000`)
3. **HTTP Request**: TED RSS/ATOM por query base
4. **RSS Read / XML Parse**: converter feed em items
5. **IF (deduplicação)**: ignorar `notice_id` já existente
6. **Function Item (normalização)**: extrair
   - `notice_id`
   - `title`
   - `buyer`
   - `country`
   - `value_estimated`
   - `deadline`
   - `cpv_raw`
   - `url`
   - `description`
7. **Function (filtros de negócio)**
   - CPV match múltiplo
   - valor > 200k
   - deadline > 10 dias
8. **Function (detetar multi-lote)**
   - regex em título/descrição (`Lot 1`, `LOT 2`, `Lote 3`, `Section II.2`)
9. **Function (score 1-10)**
10. **Google Sheets (Append Row)**
11. **IF score > 7**
12. **Gmail/Email** (notificação para si)

## 1.2 Lógica de score sugerida (1-10)

Use um score aditivo com clamp final entre 1 e 10:

- Base = 3
- CPV match exato principal: +2
- CPV secundário relevante: +1
- Valor entre €200k e €800k: +1
- Valor entre €800k e €2M: +2
- Multi-lote detectado: +2
- Deadline >= 30 dias: +1
- País alvo preferencial (onde tem rede): +1
- Penalização documentação complexa / idioma sem cobertura: -1

`score_final = Math.max(1, Math.min(10, soma))`

## 1.3 Exemplo Function Node (multi-lote + score)

```javascript
const item = $json;
const txt = `${item.title || ''} ${item.description || ''}`.toLowerCase();

const lotRegex = /(lot\s*\d+|lote\s*\d+|section\s*ii\.2)/gi;
const lotMatches = txt.match(lotRegex) || [];
const isMultiLot = lotMatches.length >= 2;

const cpvList = (item.cpv_raw || '').split(/[;,\s]+/).filter(Boolean);
const targetCpvs = ['33141000', '39518000', '33192000'];
const exactMatch = cpvList.some(c => targetCpvs.includes(c));
const partialMatch = cpvList.some(c => targetCpvs.some(t => c.startsWith(t.slice(0,4))));

let score = 3;
if (exactMatch) score += 2;
if (!exactMatch && partialMatch) score += 1;

const value = Number(item.value_estimated || 0);
if (value >= 200000 && value < 800000) score += 1;
if (value >= 800000 && value <= 2000000) score += 2;

if (isMultiLot) score += 2;

const deadlineDays = Number(item.deadline_days || 0);
if (deadlineDays >= 30) score += 1;
if (['DE','FR','ES','PT','IT'].includes(item.country)) score += 1;
if (item.language_risk === true) score -= 1;

score = Math.max(1, Math.min(10, score));

return [{
  json: {
    ...item,
    is_multi_lot: isMultiLot,
    lot_hits: lotMatches.length,
    score,
    recommended: score >= 7 ? 'YES' : 'NO'
  }
}];
```

---

## 2) Claude API no N8N (emails, análise, avisos)

## 2.1 Padrão recomendado

- Nó **HTTP Request** com `POST` para Anthropic Messages API.
- Guardar API key em **N8N Credentials** (não hardcode).
- Resposta em **JSON estruturado** para facilitar automação.

Endpoint:
- `https://api.anthropic.com/v1/messages`

Headers essenciais:
- `x-api-key: {{ANTHROPIC_API_KEY}}`
- `anthropic-version: 2023-06-01`
- `content-type: application/json`

## 2.2 Prompt para análise de licitação (score/probabilidade/recomendação)

Use saída JSON obrigatória:

```json
{
  "model": "claude-3-5-sonnet-latest",
  "max_tokens": 1200,
  "messages": [
    {
      "role": "user",
      "content": "Analisa esta licitação para a empresa X. Responde APENAS JSON válido com campos: score_1_10, prob_win_pct, recommendation(ADVANCE|SKIP|EVALUATE), reasons[], risks[], checklist[]. Licitação: ... Perfil empresa: ..."
    }
  ]
}
```

## 2.3 Prompt para email de cotação personalizado

Campos input: `supplier_name`, `lot_specs`, `deadline`, `buyer`, `tone`.

Output JSON:
- `subject`
- `email_body_pt`
- `email_body_en`

Assim o N8N escolhe idioma por país.

## 2.4 Prompt para aviso semanal ao cliente

Input:
- perfil cliente (CPVs, países, capacidades)
- top 3-5 licitações semana
- créditos disponíveis

Output JSON:
- `headline`
- `items[]` com recomendação
- `cta`
- `credit_status`

Depois gerar template final via N8N (Markdown/HTML) e enviar por Gmail.

---

## 3) Oracle Cloud VPS always-free + Docker + N8N + firewall

## 3.1 Provisionamento VM

1. Criar conta Oracle Cloud Free Tier
2. Criar **Compute Instance** ARM (Ampere A1) Always Free
3. Selecionar Ubuntu 22.04
4. Shape mínimo recomendado: 2 OCPU / 12GB RAM (se disponível), senão 1 OCPU
5. Adicionar chave SSH pública

## 3.2 Abertura de portas

- No **VCN Security List**: abrir inbound TCP 5678 (N8N)
- Opcional HTTPS: 443
- SSH: 22 apenas para o seu IP

Também abrir no firewall da VM:

```bash
sudo ufw allow 22/tcp
sudo ufw allow 5678/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

## 3.3 Docker + N8N via compose

```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n:latest
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=n8n.seudominio.com
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://n8n.seudominio.com/
      - TZ=Europe/Lisbon
      - N8N_ENCRYPTION_KEY=trocar_por_chave_forte
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=trocar_password
    volumes:
      - ./n8n_data:/home/node/.n8n
```

Subir:

```bash
docker compose up -d
```

## 3.4 SSL opcional (fortemente recomendado)

Mais simples:
- Cloudflare Tunnel (sem abrir 5678 público)

Alternativa:
- Nginx + Certbot Let’s Encrypt.

---

## 4) Google Sheets como database (3 sheets)

## 4.1 Estrutura ideal

### Sheet 1: `Licitacoes`

Campos mínimos:
- `notice_id` (unique)
- `date_found`
- `source` (TED)
- `title`
- `buyer`
- `country`
- `cpv_raw`
- `value_estimated`
- `deadline`
- `is_multi_lot`
- `score`
- `recommendation`
- `status` (new|sent_client|won|lost|skip)
- `client_target`
- `url`

### Sheet 2: `Prospects`

- `company_id`
- `company_name`
- `segment`
- `country`
- `email`
- `cpv_fit`
- `last_contact_date`
- `last_thread_id`
- `reply_class` (no_reply|quote|interest|not_fit)
- `next_action`
- `owner`

### Sheet 3: `Clientes`

- `client_id`
- `company_name`
- `tier`
- `monthly_fee`
- `contract_start`
- `min_term_end`
- `cpv_focus`
- `credits_balance`
- `credits_cap`
- `last_weekly_alert`
- `health_score`
- `health_color`
- `last_call_date`
- `mrr_status`

## 4.2 Integração N8N

- Google Sheets node (OAuth)
- Operações principais:
  - `Append`
  - `Lookup` por chave (`notice_id`, `client_id`)
  - `Update`

## 4.3 Fórmulas úteis

- Semáforo prazo:
`=IF(TODAY()>deadline,"EXPIRADA",IF(deadline-TODAY()<=7,"URGENTE","OK"))`

- Health color:
`=IFS(health_score>=80,"VERDE",health_score>=50,"AMARELO",TRUE,"VERMELHO")`

- Créditos disponíveis:
`=MIN(credits_cap, base_credits + earned_credits - used_credits)`

---

## 5) Tracking de prospeção (Gmail → N8N → classificação → follow-up)

## 5.1 Pipeline de resposta

1. Trigger Gmail (novos emails com label `procurement-outreach`)
2. Extrair `threadId`, remetente, corpo
3. Claude classifica resposta:
   - `COTACAO_VALIDA`
   - `INTERESSE_SERVICO`
   - `SEM_INTERESSE`
   - `PEDIDO_INFO`
4. Update `Prospects` em Sheets
5. Criar tarefa follow-up:
   - interesse: call em 48h
   - cotação válida: guardar preço + prazo
   - sem interesse: cadência de reativação 60 dias

## 5.2 Regras automáticas follow-up

- Se `INTERESSE_SERVICO` → enviar calendário + 2 slots
- Se `PEDIDO_INFO` → enviar one-pager serviço
- Se `no_reply` por 5 dias → follow-up #1
- Se `no_reply` por 12 dias → follow-up #2 (último)

---

## 6) Sistema de créditos em Sheets

## 6.1 Modelo de dados

Criar sheet adicional opcional `CreditosLedger` (recomendado):

- `entry_id`
- `client_id`
- `type` (`EARN`, `USE`, `EXPIRE`, `ADJUST`)
- `credits`
- `effective_date`
- `expiry_date`
- `note`

Saldo = soma(EARN) - soma(USE) - soma(EXPIRE), limitado por cap.

## 6.2 Lógica de acumulação

- Tier 2: +1 crédito por trimestre, cap 2
- Tier 3: +1 crédito por mês, cap 3
- Expiração recomendada: 9-12 meses para evitar passivo infinito

## 6.3 Notificações automáticas

- Quando saldo = 0 e cliente quer avançar:
  - email: “Sem créditos disponíveis. Quer candidatura extra por €600?”
- Quando saldo > 0 e existe oportunidade score>7:
  - CTA: “Tem X créditos, quer usar 1 agora?”

---

## 7) Dashboard cliente (fase avançada)

## 7.1 Comparativo rápido

- **Bubble**
  - Prós: rápido para portal cliente
  - Contras: lógica complexa pode encarecer
  - Fit: MVP visual com login

- **Retool**
  - Prós: excelente interno (backoffice), muito rápido
  - Contras: menos “cara de produto” para cliente final
  - Fit: dashboard operacional interno

- **Custom (Next.js + Supabase)**
  - Prós: controlo total, escalável
  - Contras: maior esforço técnico
  - Fit: quando passar 20+ clientes pagos

## 7.2 Recomendação por fase

- 0-10 clientes: Google Sheets + Looker Studio (quase zero custo)
- 10-20 clientes: Retool interno + portal simples
- 20+ clientes: migrar para Supabase + app custom

## 7.3 Features mínimas viáveis

1. Licitações recomendadas (top 5)
2. Botão “Quero avançar”
3. Créditos disponíveis
4. Histórico candidaturas
5. ROI acumulado (€ ganho / € pago)

---

## 8) Anti-churn automação (cliente vermelho)

## 8.1 Definição de cliente vermelho

Regra simples:
- 90 dias sem avançar candidatura **OU**
- 60 dias sem responder emails/calls **OU**
- health score < 50

## 8.2 Workflow retenção

1. Cron semanal
2. Ler `Clientes`
3. IF `health_color = VERMELHO`
4. Criar tarefa call retenção (Google Calendar + email interno)
5. Enviar email cliente personalizado (Claude)
6. Atualizar status `retention_flow = active`

## 8.3 Template email retenção

Assunto: `Ajustamos a estratégia para gerar resultados este trimestre?`

Corpo:
- reconhecer contexto
- mostrar 1-2 oportunidades concretas
- propor call de 15 min
- oferecer ajuste de foco CPV/país

---

## Plano de implementação em 30 dias (prático)

### Semana 1
- Criar Sheets (Licitacoes, Prospects, Clientes, opcional CreditosLedger)
- Configurar N8N local/cloud
- Subir workflow TED ingestão + score + append

### Semana 2
- Integrar Gmail outbound + tracking respostas
- Integrar Claude para classificação e geração email

### Semana 3
- Workflow avisos semanais cliente
- Workflow créditos (earn/use/notificação)

### Semana 4
- Workflow anti-churn + health score
- Dashboard simples (Looker Studio)
- Revisão métricas: MRR, churn, tempo até 1ª win

---

## KPIs operacionais mínimos (desde o dia 1)

- `outreach_emails_sent_week`
- `reply_rate`
- `interest_rate`
- `calls_booked`
- `clients_signed`
- `weekly_alerts_sent`
- `credits_used`
- `win_rate`
- `monthly_churn`
- `time_to_first_win_days`

Se monitorizar estes 10 KPIs, consegue otimizar crescimento sem aumentar horas de trabalho.
