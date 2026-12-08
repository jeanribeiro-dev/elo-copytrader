# Arquitetura do Pipeline de Tempo Real & Reconciliação (`Plano de Dados Local`)

> [!NOTE]
> Este documento detalha o funcionamento interno do motor local do **Elo CopyTrader** sob a ótica de **Engenharia de Dados e Sistemas Distribuídos** — mantendo em sigilo proprietário implementações, endereços de memória internos e código-fonte.

---

## 1. Princípio Arquitetural: Reconciliação Orientada a Estado vs. Eventos Isolados / OCR

Sistemas tradicionais de automação em plataformas fechadas costumam falhar por duas razões estruturais:

1. **Dependência de Tela e OCR:** Capturar pixels da tela obriga todas as contas seguidoras (*Slaves*) a permanecerem visíveis em primeiro plano, desperdiça CPU, quebra com mudança de zoom/tema e só percebe a operação *depois* que a ordem virou posição (forçando entrada atrasada a mercado).
2. **Acoplamento apenas a Eventos Transitórios:** Confiar em hooks de clique de mouse na *Master* gera *drift* (deriva de estado) assim que ocorre uma rejeição parcial, reconexão de corretora ou edição rápida de preço.

O **Elo CopyTrader** adota **reconciliação determinística orientada a estado**: a cada ciclo de execução, o motor ingere um *snapshot* estruturado da verdade transacional (posições e ordens do dia), compara o estado desejado calculado a partir da *Master* contra o estado real de cada *Slave*, e aplica apenas o *diff* mínimo necessário com vínculo idempotente.

---

## 2. Pipeline em 4 Camadas

### Camada 1 — Descoberta Determinística de Instâncias
- Cada instância aberta do **Profit (Pro / One)** no Windows é identificada por executável e assinatura de janela, recebendo uma chave única de sessão em runtime: `(pid, start_time, hwnd)`.
- Não depende de diretório fixo de instalação: corretoras distintas (XP, Clear, BTG, Genial, Toro, etc.) e contas em **CPFs diferentes** rodam isoladamente no mesmo host e são mapeadas aos perfis do usuário pelo caminho do executável e metadados da conta ativa.

### Camada 2 — Ingestão *Read-Only* de Estado Estruturado
- Sem OCR e sem gravar na memória de estado do Profit, a leitura extrai um *snapshot* imutável contendo:
  - **Cabeçalho de Sessão:** `broker_id`, `broker_name`, `account_id`, `titular`.
  - **Posições Consolidadas por Ativo:** `asset`, `net_quantity`, `buy_quantity`, `sell_quantity`, `buy_avg_price`, `sell_avg_price`, `open_result`, `daily_result`.
  - **Árvore de Ordens do Dia:** `profit_id`, `order_id`, `cl_ord_id`, `side`, `order_type` (Mercado, Limite, Stop), `status` (Aberta, Executada, Cancelada, Rejeitada), `quantity`, `leaves_quantity`, `price`, `stop_price`.
- As contas são agrupadas por **família de ativo (`WIN` / `WDO`)**, permitindo inclusive operar **múltiplas Masters independentes** (ex.: uma Master para Mini Índice e outra Master dedicada ao Mini Dólar, ou múltiplas Masters no mesmo ativo com roteamento explícito por Slave).

### Camada 3 — Motor de Reconciliação, Multiplicadores & Vínculo Idempotente 1:1
- **Escalonamento Determinístico:** Aplica multiplicadores inteiros ou fracionados (`1x`, `2x`, `0.5x`, etc.) por conta Slave sobre a posição líquida e sobre a quantidade remanescente (`leaves_quantity`) de cada ordem pendente válida (filtrando automaticamente saídas OCO nativas da Master para evitar duplicação).
- **Vínculo Persistido (`order_links`):** Toda ordem apregoada replicada recebe um vínculo 1:1 persistente entre a ordem da Master e a ordem correspondente em cada Slave (`master_order_id ↔ slave_profit_id`). Isso permite:
  - **Arraste / Edição de Preço:** Alterou o preço no gráfico da Master? Apenas a ordem vinculada é editada no mesmo preço (incluindo *stop_offset* em ordens Stop).
  - **Cancelamento Individual:** Cancelou uma ordem pendente na Master? Somente aquela ordem específica é cancelada na Slave — **ordens manuais abertas separadamente pelo operador nunca são tocadas**.
- **Despacho Paralelo por Destino (`ThreadPoolExecutor`):** O envio e a confirmação de IDs rodam em paralelo entre todas as contas Slaves, evitando que a lentidão momentânea de uma corretora atrase a replicação das demais.

### Camada 4 — Execução em 2º Plano & Cadeia de Fallback
- **Envio sem Foco Visual:** As ações na boleta da conta Slave ocorrem com a janela minimizada em segundo plano, respeitando janela determinística de *debounce* (`~120 ms`) após preenchimento de preço para garantir aceitação interna pelo controle da plataforma.
- **Cadeia de Fallback no Cancelamento Individual:**
  1. Tenta o botão direto quando há exatamente 1 ordem aberta no ativo em segundo plano;
  2. Se a confirmação não ocorrer dentro da janela de espera (`CancelUnconfirmedError`), alterna automaticamente para a ação exata via menu contextual da ordem vinculada no gráfico ou pela grade de ordens.
- **Confirmação Automática de Diálogos de Roteamento:** Janelas modais de confirmação (`TConfirmationRoteamentoForm`, `TMessageForm` e `"Confirmação de Operação"` no Profit Pro / One) são detectadas pelo processo proprietário exacto (`pid`) e confirmadas no botão único esperado (`OK` / `Sim` / `Confirmar`), evitando travamentos em zeragens (`ZERO`) e cancelamentos sem recorrer a atalhos globais de teclado.

---

## 3. Ciclo de Vida de Uma Ordem Replicada

```mermaid
flowchart TD
    A["Master cria, arrasta, cancela ou zera"] --> B["Ingestao Read-Only (Snapshot Master + Slaves)"]
    B --> C{"Diff de Estado\npor Familia WIN / WDO"}

    C -->|"Nova Ordem Limite / Stop"| D["Valida estrategia <Nenhuma> + Calcula Multiplicador"]
    D --> E["Despacho Paralelo em 2o Plano"]
    E --> F["Persiste Vinculo 1:1 (order_links)"]

    C -->|"Preco Alterado na Master"| G["Localiza Ordem Vinculada na Slave"]
    G --> H["Edita Preco e Confirma Modal"]

    C -->|"Ordem Cancelada na Master"| I["Cancela Somente a Ordem Vinculada"]
    I --> J["Fallback: Botao Unico -> Menu -> Lista"]

    C -->|"Posicao Liquida Divergente / Zero"| K["Envia Ordem a Mercado ou Zera Posicao"]
    K --> L["Auto-confirma Dialogo de Operacao"]

    F --> M{"ID / Estado\nConfirmado?"}
    H --> M
    J --> M
    L --> M

    M -->|"Sim"| N["Ciclo Consistente"]
    M -->|"Divergencia ou Copia Parcial"| O["Pausa Copia por Seguranca + Alerta na UI"]
```

---

## 4. Guardrails *Fail-Safe* (Tolerância Zero a Divergência Silenciosa)

Em sistemas financeiros, **falhar fechado e avisar** é infinitamente mais seguro do que tentar "adivinhar" e duplicar contratos:

1. **Bloqueio Preventivo de Estratégia OCO:** Antes de apregoar ou enviar ordem a mercado, o adaptador verifica duplamente se a estratégia da boleta Slave está selecionada como `<Nenhuma>`. Se houver OCO ativo por engano na Slave, o envio é abortado imediatamente para evitar disparo de *stops* e *gains* duplicados fora do controle da Master.
2. **Detecção de Cópia Parcial:** Se múltiplas Slaves recebem uma ordem e qualquer uma delas não retornar confirmação inequívoca de ID dentro da janela de tolerância, o motor **pausa a cópia automaticamente** com relatório detalhado indicando exatamente qual conta e qual ordem falharam.
3. **Cooldown Anti-Duplicação (`0.8s`):** Ordens a mercado e zeragens (`ZERO`) respeitam *cooldown* por par `(slave_pid, contrato)` para impedir reenvio em cascata enquanto a corretora ainda está liquidando o preenchimento anterior.
4. **Escopo de Conta Única por Instância:** Se uma mesma instância apresentar ambiguidade de contas ou ausência de identificação validada na corretora, a execução é bloqueada na inspeção inicial (`inspect()`).
