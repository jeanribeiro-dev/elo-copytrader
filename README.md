<p align="center">
  <img src="assets/banner.png" alt="Elo CopyTrader — Copy Trader Local para Profit em Segundo Plano" width="760" />
</p>

<h1 align="center">Elo CopyTrader — Arquitetura, Engenharia de Dados &amp; Estudo de Caso em Produção</h1>

<p align="center">
  <a href="https://elocopytrader.com.br"><img src="https://img.shields.io/badge/Site%20em%20Produ%C3%A7%C3%A3o-elocopytrader.com.br-14B8A6?style=for-the-badge" alt="Site em Produção" /></a>
  <img src="https://img.shields.io/badge/Release%20Atual-v1.0.3-0F2138?style=for-the-badge" alt="Release v1.0.3" />
  <img src="https://img.shields.io/badge/Testes%20Automatizados-65%20OK-22C55E?style=for-the-badge" alt="65 Testes Automatizados" />
  <img src="https://img.shields.io/badge/Persist%C3%AAncia-SQLite%20WAL-3B82F6?style=for-the-badge" alt="SQLite WAL" />
  <img src="https://img.shields.io/badge/Seguran%C3%A7a-Ed25519%20%2B%20SHA--256-F59E0B?style=for-the-badge" alt="Ed25519 + SHA-256" />
  <img src="https://img.shields.io/badge/Empacotamento-Nuitka%20Native%20C-64748B?style=for-the-badge" alt="Nuitka Native C" />
</p>

> [!IMPORTANT]
> **Aviso de Propriedade Intelectual (Código Fechado):** Todo o código-fonte da aplicação desktop, do backend de licenciamento e dos scripts de build é proprietário e mantido em repositório privado (`All Rights Reserved`). Este repositório público documenta exclusivamente a **arquitetura do sistema, a engenharia e modelagem de dados, os mecanismos de segurança/criptografia e os post-mortems reais de produção**.

---

## Visão Executiva

**Produto em produção:** [**elocopytrader.com.br**](https://elocopytrader.com.br) · **Suporte / Contato:** `suporte@elocopytrader.com.br`

O **Elo CopyTrader** é um sistema de replicação local de ordens em tempo real para a plataforma **Profit (Nelogica — Profit Pro e Profit One)** no mercado futuro da B3 (**WIN — Mini Índice** e **WDO — Mini Dólar**), operando integralmente **em segundo plano** e entre **CPFs e corretoras diferentes** no mesmo computador.

Do ponto de vista de **Engenharia de Dados e Sistemas**, o desafio central foi construir um **pipeline determinístico de baixa latência (read-only memory ingestion → reconciliação de estado → vínculo idempotente de ordens)** capaz de manter consistência estrita entre conta *Master* e múltiplas contas *Slave* mesmo diante de janelas minimizadas, latência de confirmação da corretora e falhas parciais — complementado por um **plano de controle SaaS** (`FastAPI` + `SQLite WAL` + assinaturas `Ed25519` + `Auto-Update SHA-256`).

---

## O Problema de Engenharia Resolvido

As duas abordagens tradicionais no ecossistema Profit apresentavam limitações estruturais claras:

| Dimensão Técnica | Copy Nativo (Nelogica) | Copiadores por Tela / OCR | **Elo CopyTrader** |
|---|---|---|---|
| **Múltiplos CPFs / Corretoras** | Bloqueado (exige mesmo titular) | Sim | **Sim** (processos Windows isolados) |
| **Execução em 2º Plano** | Sim | Não (depende de janela visível/OCR) | **Sim** (leitura interna + eventos diretos) |
| **Ordens Pendentes (Limite / Stop)** | Apregoa no book | Não (entra a mercado *após* virar posição) | **Apregoa no book no preço exato** |
| **Edição / Arraste / Cancelamento** | Nativo | Apenas zera/ajusta posição | **Vínculo 1:1 por ID (`order_links`)** |
| **Trava de Segurança OCO** | N/A | Geralmente ausente | **Bloqueia envio se estratégia ≠ `<Nenhuma>`** |

---

## Arquitetura End-to-End

O sistema é dividido em **Plano de Dados Local** (execução em milissegundos na máquina do operador, sem servidor intermediário no roteamento de ordens) e **Plano de Controle Remoto** (licenciamento criptográfico, auditoria e distribuição de atualizações em `https://api.elocopytrader.com.br`).

```mermaid
flowchart LR
    subgraph PC["Estação Windows do Operador (Plano de Dados Local)"]
        M["Profit Master\n(WIN / WDO)"]
        S["Profit Slaves Minimized\n(Múltiplos CPFs / Contas)"]
        ING["Ingestão Read-Only\nRTTI / VCL Memory Snapshot"]
        REC["Motor de Reconciliação\nNet Qty + Diff de Ordens + Multiplicadores"]
        LNK[("order_links.json\nVínculo Idempotente 1:1")]
        EXEC["Executor Win32 / VCL\nBoleta + Fallback Gráfico/Lista"]
        UI["Desktop App\nWebView2 (v1.0.3)"]

        M --> ING
        S --> ING
        ING --> REC
        REC <--> LNK
        REC --> EXEC
        EXEC --> S
        UI <--> REC
    end

    subgraph VPS["VPS Windows Server 2022 · Caddy TLS (Plano de Controle SaaS)"]
        CADDY["Caddy Reverse Proxy\nHTTPS Automático"]
        API["FastAPI Server\nLicenças · Releases · Admin"]
        DB[("SQLite WAL\nlicenses · sessions\nreleases · audit_logs")]
        SIGN["Assinatura Ed25519\n& SHA-256 Releases"]
        SITE["Site Institucional\nelocopytrader.com.br"]

        CADDY --> API
        CADDY --> SITE
        API <--> DB
        API <--> SIGN
    end

    UI -- "HTTPS · Validação CPF + HWID + Ed25519" --> CADDY
    UI -- "HTTPS · Auto-Update + Verificação SHA-256" --> CADDY
```

---

## Pilares de Engenharia de Dados & Confiabilidade

- **Ingestão de Estado Estruturada (Sem OCR):** Leitura direta em memória (somente leitura via `ReadProcessMemory` e resolução dinâmica de metadados RTTI) para posições consolidadas por ativo (`net_quantity`), preços médios, resultado aberto/diário e árvore completa de ordens (`profit_id`, `order_id`, `status`, `order_type`, `price`, `stop_price`).
- **Reconciliação Orientada a Estado e Idempotência:** Em vez de depender apenas de eventos transitórios perdidos, cada ciclo reconcilia o estado completo da Master contra o conjunto de Slaves usando vínculos persistidos em `order_links.json` (`master_order_id ↔ slave_profit_id`), diferenciando entrada, arraste/edição de preço, preenchimento parcial e cancelamento individual.
- **Armazenamento Relacional Confiável (`SQLite WAL`):** No servidor, o banco utiliza modo Write-Ahead Logging com fechamento determinístico de conexões (`@contextmanager`) para evitar locks em concorrência no Windows, registrando toda alteração de licença, reset de HWID, login e publicação de release na tabela `audit_logs`.
- **Criptografia & Integridade Offline/Online:**
  - Validação algorítmica de **CPF (Módulo 11)** no cliente e no servidor.
  - Emissão de tokens de licença assinados com **Ed25519**, vinculados ao **HWID** da máquina, com política estrita de **tolerância offline de até 24h** limitada à data de expiração e guarda contra retrocesso de relógio (*clock-rollback*).
  - Verificação obrigatória de **SHA-256** em todo pacote baixado pelo módulo de Auto-Update.
- **Proteção Determinística de Quotas:** A validação de limites do plano (`max_masters` / `max_slaves`) desarma perfis excedentes em memória durante o carregamento/atualização sem sobrescrever silenciosamente o arquivo de preferências do usuário (`config.json`).

---

## Compilação Nativa (`Nuitka` + `MSVC C/C++`) &amp; Proteção de Dados

Para distribuir o software comercial no Windows sem expor código-fonte nem comprometer dados sensíveis dos operadores, o pipeline separa claramente **blindagem do binário** e **arquitetura Zero-Trust de dados**:

- **Por que não PyInstaller:** Ferramentas de empacotamento tradicionais apenas comprimem bytecode Python (`.pyc`) dentro do executável, permitindo extração e descompilação quase triviais em segundos.
- **Pipeline Nativo (`Python → C → Código de Máquina x64`):**
  1. O **Nuitka** traduz os módulos Python diretamente para código **C** e aciona o compilador **Microsoft Visual C/C++ Build Tools (`MSVC cl 14.3`)** com cache incremental (`clcache`), compilando e linkando **712 arquivos C** diretamente no binário nativo `EloCopyTrader.exe` — sem distribuir `.py` nem `.pyc` soltos.
  2. Logo após a linkagem, o build executa obrigatoriamente um *smoke test* no próprio executável compilado (`--package-check`) para garantir que todas as dependências nativas (`WebView2`, `cryptography`, `comtypes`, `tkinter`) carregam corretamente.
  3. O **Inno Setup 6** empacota a distribuição final em `EloCopyTrader_Setup_v1.0.3.exe` com compressão `lzma2/ultra64` e encerramento/reinício controlado de instâncias durante atualizações.
- **Proteção de Dados e Licenças (Zero-Trust):**
  - No executável do cliente vai embutida **apenas a chave pública `Ed25519`** — a chave privada de assinatura nunca sai da VPS e não existe em nenhum arquivo enviado ao usuário.
  - Toda comunicação cliente ↔ servidor ocorre exclusivamente via **HTTPS/TLS** (Caddy), e o Auto-Update valida o hash **SHA-256** do instalador antes da execução.
  - O aplicativo **nunca solicita, lê ou armazena senhas do Profit ou da corretora**, atuando apenas sobre as sessões locais já autenticadas pelo próprio operador.

---

## Evidências Verificadas em Produção

| Indicador / Artefato | Valor Verificado | Escopo |
|---|---|---|
| **Site & Landing Page** | Online (`HTTP 200`, TLS via Caddy, SEO + Open Graph) | `https://elocopytrader.com.br` |
| **Versão Publicada Atual** | `v1.0.3` (`27.600.833` bytes, SHA-256 verificado no servidor e Auto-Update) | Windows 10/11 (Nuitka Native + Inno Setup 6) |
| **Suíte de Testes Client** | `59 / 59` testes unitários passando (`test_prototype.py` + `test_engine.py`) | Descoberta, RTTI/VCL, vínculo de ordens, quotas, UI Web, confirmações |
| **Suíte de Testes Server** | `6 / 6` testes passando (`test_server.py`) | Licenças, Ed25519, SQLite WAL, releases, webhooks Asaas & rollback de cupom |
| **Smoke Test Binário Nativo** | `--package-check` exit `0` após compilação C (`MSVC cl 14.3`) | Verificação pós-build automatizada |
| **Medição Real de Latência VPS** | `189.0 ms` mín. · `208.3 ms` média · `237.9 ms` máx. (TCP RTT p/ Chicago) | Base quantitativa para arquitetura futura do Copy Remoto (Relay SP) |

---

## Publicação Gradual da Documentação (Roadmap em 6 Etapas)

Este repositório público está sendo estruturado de forma incremental para detalhar cada camada da engenharia do sistema:

- [x] **Etapa 1 — Visão Geral, Arquitetura End-to-End & Site em Produção** (`README.md`)
- [x] **Etapa 2 — Pipeline de Tempo Real, Descoberta VCL/RTTI & Reconciliação de Ordens** ([docs/ARCHITECTURE.md](docs/ARCHITECTURE.md))
- [x] **Etapa 3 — Modelagem de Dados (`SQLite WAL`), Trilha de Auditoria & Estado Local** ([docs/DATA_MODEL.md](docs/DATA_MODEL.md))
- [x] **Etapa 4 — Segurança, Assinatura `Ed25519`, Quotas & Blindagem Nativa Nuitka** ([docs/SECURITY_AND_CRYPTO.md](docs/SECURITY_AND_CRYPTO.md))
- [ ] **Etapa 5 — Post-Mortems Reais de Produção (8 Problemas Diagnosticados e Resolvidos)** (`docs/POSTMORTEMS.md`)
- [ ] **Etapa 6 — Changelog Oficial (`v1.0.0` → `v1.0.3`), Latência Medida & Arquitetura de Copy Remoto** (`CHANGELOG.md` &amp; `docs/BENCHMARKS_AND_ROADMAP.md`)

---

## Autor

**Jean C Ribeiro** — Engenharia de Dados, Automação Financeira & Sistemas Desktop  
GitHub: [@jeanribeiro-dev](https://github.com/jeanribeiro-dev) · Produto: [elocopytrader.com.br](https://elocopytrader.com.br)
