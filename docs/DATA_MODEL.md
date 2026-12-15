# Modelagem de Dados, Persistência Transacional & Auditoria (`SQLite WAL` + Estado Local)

> [!NOTE]
> Este documento detalha a arquitetura de persistência, o esquema relacional do plano de controle SaaS e as garantias de atomicidade e idempotência do estado local do **Elo CopyTrader** — mantendo em sigilo proprietário implementações internas, chaves e dados de clientes.

---

## 1. Arquitetura de Persistência Híbrida

Para equilibrar **execução determinística em milissegundos** na estação do trader e **consistência transacional/financeira** no servidor de licenciamento, os dados são separados em duas camadas complementares:

| Camada | Engine / Formato | Responsabilidade | Garantias Principais |
|---|---|---|---|
| **Plano de Controle SaaS (VPS)** | **SQLite 3 (`WAL Mode`)** | Licenças, vínculo de hardware (`HWID`), releases `SHA-256`, webhooks financeiros, cupons e trilha de auditoria. | Chaves estrangeiras ativas, migrações idempotentes, trilha auditável e prevenção de *deadlocks/file locks* no Windows. |
| **Plano de Dados Local (Estação)** | **JSON com Escrita Atômica** | Vínculo persistente 1:1 de ordens (`order_links.json`) e perfis de roteamento desarmados (`config.json`). | Escrita em `.tmp` + substituição atômica (`Path.replace()`), prevenindo corrupção em quedas de energia ou travamentos. |

---

## 2. Modelo Entidade-Relacionamento (`SQLite WAL`)

O banco relacional na VPS (`LicenseDatabase`) centraliza **7 tabelas** normalizadas com integridade referencial ativada (`PRAGMA foreign_keys=ON`):

```mermaid
erDiagram
    LICENSES ||--o{ DEVICES : "possui (ON DELETE CASCADE)"
    LICENSES ||--o{ BILLING_EVENTS : "historico financeiro"
    LICENSES ||--o{ COUPON_REDEMPTIONS : "resgate unico por CPF"
    LICENSES ||--o{ AUDIT_LOGS : "trilha por target_cpf"

    LICENSES {
        int id PK
        string cpf UK
        string full_name
        string status
        string plan_name
        int max_masters
        int max_slaves
        int max_devices
        string expires_at
        string account_type
        string billing_status
        string last_payment_at
        float last_payment_value
        string last_payment_method
        string next_due_date
        string asaas_subscription_id
        string overdue_since
        int trial_used
        string updated_at
    }

    DEVICES {
        int id PK
        int license_id FK
        string machine_id UK
        string machine_name
        string first_seen_at
        string last_seen_at
        int active
    }

    RELEASES {
        int id PK
        string version UK
        string download_url
        string sha256
        int file_size
        int mandatory
        int published
        string created_at
    }

    BILLING_EVENTS {
        int id PK
        string provider
        string external_id
        string cpf
        string event_type
        int days_granted
        string payload_json
        string status
        string created_at
    }

    COUPON_REDEMPTIONS {
        int id PK
        string coupon_code
        string cpf
        string plan_code
        string subscription_id
        string payment_id
        string status
        string updated_at
    }

    AUDIT_LOGS {
        int id PK
        string actor
        string action
        string target_cpf
        string details
        string created_at
    }

    ADMIN_SESSIONS {
        string token PK
        string username
        string expires_at
        string created_at
    }
```

### Resumo das Tabelas e Índices

| Tabela | Chaves / Constraints Críticas | Papel no Sistema |
|---|---|---|
| `licenses` | `cpf UNIQUE NOT NULL` | Fonte única de verdade do assinante: status (`PENDING`, `ACTIVE`, `SUSPENDED`, `EXPIRED`), quotas (`max_masters`, `max_slaves`, `max_devices`), expiração UTC e ciclo financeiro (`account_type`, `billing_status`, `last_payment_*`, `next_due_date`, `overdue_since`, `trial_used`). |
| `devices` | `UNIQUE(license_id, machine_id)` + `ON DELETE CASCADE` | Controle estrito de *Hardware ID* (`HWID`) ativo. Impede compartilhamento simultâneo fora da quota e permite *Resetar PC* com limpeza transacional. |
| `releases` | `version UNIQUE NOT NULL` | Catálogo de versões publicadas com hash `sha256` e flag `mandatory` para governança do Auto-Update. |
| `billing_events` | `UNIQUE(provider, external_id)` | Log imutável de webhooks de pagamento com armazenamento integral do `payload_json` para reconciliação e auditoria financeira. |
| `coupon_redemptions` | `UNIQUE(coupon_code, cpf)` | Garante aplicação única por CPF (ex.: `TESTE10`), rastreando ciclo `PENDING → PAID` vinculado ao `payment_id`. |
| `audit_logs` | Índice `idx_audit_created (created_at DESC)` | Trilha cronológica de mutações administrativas, aprovações, resets de hardware, publicações de release e webhooks. |
| `admin_sessions` | `token PRIMARY KEY` | Sessões autenticadas do painel gerencial com limpeza automática de tokens expirados na criação/validação. |

Índices adicionais (`idx_licenses_status`, `idx_devices_license`, `idx_audit_created`) otimizam listagens filtradas no painel administrativo e consultas em tempo real no login dos clientes.

---

## 3. Confiabilidade Transacional, Concorrência & Migrações Idempotentes

Em ambiente Windows Server com múltiplas requisições simultâneas (clientes validando licença, webhooks de pagamento e painel admin), bancos SQLite mal configurados sofrem com bloqueios de escrita (`database is locked`). A camada `LicenseDatabase` elimina esses riscos com quatro controles:

1. **Modo `WAL` (`Write-Ahead Logging`):** Ativado em conjunto com `timeout=15.0` e `threading.RLock`, permitindo leituras concorrentes sem bloquear escritas curtas transacionais.
2. **Fechamento Determinístico de Conexões (`@contextmanager`):** Em Python no Windows, o bloco `with sqlite3.connect(...)` faz `commit/rollback` da transação, **mas não fecha o descriptor de arquivo**. O método `_connect()` encapsula a conexão em `try ... with conn: yield conn ... finally: conn.close()`, liberando o arquivo imediatamente após cada operação e evitando vazamento de *handles*.
3. **Migrações Idempotentes de Schema:** Durante `init_db()`, o sistema inspeciona dinamicamente `PRAGMA table_info(licenses)` e aplica `ALTER TABLE ADD COLUMN` apenas para colunas ausentes, permitindo evolução contínua de produção sem downtime nem scripts manuais frágeis.
4. **Resolução Dinâmica de Expiração (`effective_license_status`):** Mesmo que nenhum *cron* ou *background job* tenha atualizado o registro físico ainda, toda leitura calcula em tempo real se `expires_at <= utc_now()`, convertendo o estado efetivo para `EXPIRED` com zero janela de tolerância indevida após o vencimento.

---

## 4. Idempotência Financeira, Trial Automático (7 dias) & Rollback de Cupons

A camada de dados trata finanças sob o princípio de **execução exatamente-uma-vez (*idempotency*) e falha fechada**:

```mermaid
flowchart TD
    W["Webhook Asaas Recebido\n(payment_approved / overdue / refunded)"] --> IDEM{"(provider, external_id)\nja existe em billing_events?"}
    IDEM -->|"Sim"| SKIP["Retorna duplicate=True\n(Zero efeito colateral)"]
    IDEM -->|"Nao"| EVAL["Atualiza licenses\n(account_type=PAID, status=ACTIVE,\n+days_granted na validade restante)"]
    EVAL --> LOGB["Grava billing_events\n+ payload_json completo"]
    LOGB --> AUD["Registra em audit_logs\n(actor=webhook:asaas)"]
```

- **Liberação Automática de Teste Grátis (7 dias) com Anti-Abuso por Hardware:** Ao registrar um novo CPF via aplicativo, o backend verifica se o `machine_id` já utilizou algum trial anterior em `devices JOIN licenses WHERE trial_used = 1 OR account_type = 'TRIAL'`. Se for máquina inédita, ativa imediatamente por 7 dias (`Essencial 1M · 2S`); se o computador já consumiu teste em outro CPF, cria como `PENDING` para análise administrativa.
- **Extensão Justa na Renovação:** Quando um cliente renova antes do vencimento, `apply_billing_event()` soma os dias contratados sobre `max(expires_at, utc_now())`, preservando os dias restantes já pagos.
- **Ciclo Transacional & Rollback de Cupom Promocional (`1º mês com desconto`):** Para cupons válidos apenas no 1º ciclo mensal (ex.: `TESTE10`), o checkout cria a assinatura com o valor promocional, aguarda a geração da 1ª fatura e só então executa `PUT /subscriptions/{id}` com `updatePendingPayments: false` restaurando o valor cheio a partir do 2º mês. Se qualquer etapa intermediária falhar, um **rollback automático** (`DELETE /subscriptions/{id}`) cancela a assinatura no gateway para nunca deixar uma cobrança recorrente presa no valor promocional.

---

## 5. Estado Local & Escrita Atômica na Estação do Trader

Na máquina do usuário, latência e integridade após quedas de energia são críticas. Ambos os artefatos locais usam gravação atômica (**escreve em `.tmp` → `os.replace` / `Path.replace`**):

1. **`order_links.json` (Vínculo Idempotente 1:1 de Ordens):**
   - Cada ordem pendente replicada persiste um registro imutável (`OrderLink`) com 13 campos: `master_pid`, `master_profit_id`, `slave_pid`, `slave_profit_id`, `master_order_id`, `slave_order_id`, `asset`, `side`, `quantity`, `price`, `stop_price`, `last_event_id` e `order_type`.
   - **Regra *Fail-Closed* (`match_new_destination_order`):** Ao confirmar uma nova ordem apregoando na conta Slave, o motor exige exatamente **1** nova ordem compatível em ativo, lado, tipo, quantidade escalada pelo multiplicador, preço e `stop_price` (`abs_tol=1e-6`). Se encontrar `0` ou `>= 2` candidatas, rejeita com erro explícito em vez de adivinhar o vínculo.
2. **`config.json` (Configuração Salva Sempre Desarmada — `schema_version: 1`):**
   - Armazena apelidos únicos, papéis por família (`WIN` e `WDO`: `DESATIVADO`, `MASTER`, `SLAVE`), multiplicadores validados e vínculo explícito de origem (`sources`) quando há múltiplas Masters operando na mesma família de ativo.
   - Nunca salva instâncias armadas em processo fixo: ao reiniciar, cada perfil precisa ser reassociado deterministicamente ao processo ativo, evitando disparo acidental em conta errada.

---

## 6. Trilha de Auditoria & Visibilidade Operacional

Todas as mutações relevantes — criação/aprovação de licenças, concessão de dias, resets de `HWID`, publicação/remoção de releases, vínculo de novos PCs e eventos financeiros do Asaas — gravam um registro imutável em `audit_logs` com timestamp UTC (`YYYY-MM-DDTHH:MM:SSZ`), ator (`admin`, `client`, `webhook:asaas`) e resumo estruturado.

No painel web administrativo, uma única consulta agregada entrega para cada assinante o status efetivo, o tipo de conta (`Teste 7d`, `Pago` ou `Em Aberto`), a última cobrança confirmada, a próxima data de vencimento, a lista de dispositivos vinculados e as últimas ocorrências de `billing_events` em visualizador expansível (*accordion*).
