# Segurança, Licenciamento Ed25519, Quotas e Empacotamento com Nuitka

Fazer o motor de cópia funcionar na minha própria máquina foi só metade do trabalho. Quando chegou a hora de transformar o projeto em um produto para outros operadores usarem no dia a dia, surgiram quatro problemas bem práticos que não dava para resolver no improviso:

1. Evitar que uma única assinatura fosse compartilhada em vários computadores ao mesmo tempo.
2. Não derrubar o operador no meio do pregão se a internet oscilar ou o servidor de licenças ficar temporariamente inacessível.
3. Atualizar o aplicativo nos clientes com segurança, sem jamais interromper ou corromper uma cópia ativa.
4. Distribuir o executável no Windows sem entregar código Python aberto (`.py` ou `.pyc`) fácil de extrair.

Neste documento explico como resolvi cada um desses pontos na prática e os motivos das escolhas técnicas.

---

## 1. Assinatura assimétrica Ed25519 e vínculo com a máquina (`HWID`)

Logo no início descartei a ideia de validar licença apenas com um `true/false` vindo de uma resposta JSON simples do servidor. Se o cliente só checa um booleano ou grava uma data em arquivo local, qualquer edição manual no disco ou proxy local enganaria o aplicativo.

A solução foi separar as responsabilidades com criptografia assimétrica (**Ed25519**):

- **A chave privada nunca sai da VPS.** Só o backend tem permissão para assinar tokens de licença.
- **No cliente vai embutida apenas a chave pública (`Ed25519PublicKey`).** Mesmo que alguém abra o binário e encontre a chave pública, ela só serve para verificar assinatura, nunca para gerar uma licença válida.
- **Vínculo de hardware (`machine_id`):** no Windows, o app lê o `MachineGuid` em `SOFTWARE\Microsoft\Cryptography` (com fallback por endereço MAC e nome do computador caso o registro não responda), aplica um prefixo próprio e calcula um hash `SHA-256` truncado em 32 caracteres hexadecimais. O servidor nunca recebe o GUID bruto da máquina, apenas esse identificador derivado.
- **Conferência dupla no token:** a assinatura cobre um JSON canônico em `base64url`. Ao validar localmente, o aplicativo confere a assinatura Ed25519 e garante que o `cpf` (validado em Módulo 11) e o `machine_id` dentro do payload batem exatamente com o usuário e o computador atuais. Se qualquer campo do arquivo local (`license.json`) for alterado fora do servidor, a verificação falha na hora (`INVALID_TOKEN` ou `MACHINE_MISMATCH`).

---

## 2. Tolerância offline de 24h sem abrir brecha no relógio

Em dia de mercado agitado, travar a tela do trader porque o roteador reiniciou ou a rota até a VPS falhou por alguns minutos seria péssimo. Por outro lado, liberar modo offline infinito criaria um atalho óbvio: ativar o sistema por 7 dias, cortar a internet e continuar usando para sempre.

Adotei uma janela de contingência offline de **24 horas** a partir da última confirmação online assinada pelo servidor, combinada com três travas simples contra manipulação de horário:

```mermaid
flowchart TD
    A["Inicio ou Verificacao da Licenca"] --> B{"Conexao HTTPS com a VPS OK?"}
    B -->|"Sim"| C["Valida Assinatura Ed25519, CPF e machine_id"]
    C --> D["Salva cache assinado + timestamp do servidor em license.json"]
    B -->|"Sem rede"| E["Le cache local assinado em license.json"]
    E --> F{"Assinatura, CPF e HWID conferem?"}
    F -->|"Nao"| X1["Bloqueia: INVALID_TOKEN ou MACHINE_MISMATCH"]
    F -->|"Sim"| G{"Relogio do Windows voltou mais de 5 min?"}
    G -->|"Sim"| X2["Bloqueia: CLOCK_TAMPERED"]
    G -->|"Nao"| H{"Passou de expires_at?"}
    H -->|"Sim"| X3["Bloqueia: EXPIRED"]
    H -->|"Nao"| I{"Mais de 24h desde server_time?"}
    I -->|"Sim"| X4["Bloqueia: OFFLINE_EXPIRED"]
    I -->|"Nao"| OK["Autorizado em contingencia (exibe horas restantes)"]
```

Na prática, essas três regras funcionam juntas assim:

- **Bloqueio de relógio atrasado (`CLOCK_TAMPERED`):** o cliente guarda o maior `last_verified_server_time` já observado. Se o relógio do Windows for jogado para trás além da tolerância de `5 minutos` (`_CLOCK_SKEW_TOLERANCE`), a licença é bloqueada até o horário ser corrigido e validado online.
- **Relógio monotônico na sessão:** enquanto o app está aberto, ele também acompanha o tempo decorrido via `time.monotonic()`. Isso impede que alguém congele ou atrase a hora do sistema operacional no meio de uma sessão já iniciada.
- **Vencimento real sempre manda:** a tolerância de 24h nunca estende o plano além da data `expires_at` assinada no token. Se a assinatura vence hoje às 18h, às 18h01 o acesso expira mesmo dentro das 24h de cache.

---

## 3. Controle de quotas sem apagar a configuração do usuário

Cada plano tem limites explícitos de quantas contas **Master** e **Slave** podem operar simultaneamente (`max_masters` e `max_slaves`), e esses números vêm assinados dentro do próprio payload Ed25519 para impedir adulteração local.

Um detalhe que fez bastante diferença na experiência de uso: se o usuário tinha 4 Slaves configuradas em um plano anterior e mudou para um plano de 2 Slaves (ou deixou perfis antigos salvos no `config.json`), o aplicativo **não apaga nem sobrescreve os perfis salvos no disco**. Ao carregar ou atualizar as instâncias, o controlador simplesmente desarma o excesso em memória e mostra um aviso claro pedindo para escolher quais contas manter ativas dentro da quota. Além disso, o usuário pode limpar a licença local e trocar o CPF na própria interface, mas só enquanto a cópia estiver pausada.

---

## 4. Auto-Update com verificação SHA-256 e proteção de sessão

Atualizar um software que envia ordens para corretora exige cuidado redobrado. Nunca se pode reiniciar o programa de surpresa enquanto existe posição ou ordem aberta sendo replicada.

O módulo de atualização (`UpdateManager`) segue quatro regras rígidas:

1. **Bloqueio durante cópia ativa:** o botão de download e preparação recusa a operação se `copy_active` estiver verdadeiro. O usuário precisa pausar a cópia antes de baixar e aplicar a versão nova.
2. **Atualização obrigatória sem derrubar sessão em andamento:** quando um release é marcado como `mandatory`, ele impede iniciar uma nova cópia ou sincronização após atualizar/abrir, mas não mata no meio uma cópia que já estava rodando naquele instante.
3. **Conferência de integridade (`SHA-256`) e anti Zip-Slip:** após o download em `%LOCALAPPDATA%\ProfitCopytradePrototype\updates`, o cliente calcula o hash `SHA-256` do arquivo gravado. Se o digest não bater com o valor publicado pelo servidor, o arquivo é excluído na hora. Caso o pacote venha em `.zip`, cada entrada tem seu caminho resolvido para rejeitar *path traversal*.
4. **Execução desacoplada do instalador:** no Windows, um executável em execução não consegue substituir o próprio arquivo. Por isso o app dispara o novo instalador em processo separado (`DETACHED_PROCESS` e `CREATE_NEW_PROCESS_GROUP`) com flags silenciosas (`/SILENT /SP- /CLOSEAPPLICATIONS /RESTARTAPPLICATIONS`), permitindo que o Inno Setup feche os arquivos em uso, atualize tudo e reabra o programa limpo.

---

## 5. Por que saí do PyInstaller para Nuitka + MSVC + Inno Setup 6

Nos primeiros testes gerei executáveis com PyInstaller, mas abandonei rapidamente para a versão comercial por dois motivos práticos:

- O PyInstaller apenas empacota os `.pyc` dentro de um bootloader. Em poucos segundos qualquer ferramenta pública extrai o bytecode e reconstrói boa parte da lógica em Python legível.
- Algumas dependências carregadas dinamicamente às vezes falhavam apenas no ambiente do usuário final, depois do instalador já distribuído.

O pipeline atual (`build_protected.ps1` + `EloCopyTrader.iss`) resolve os dois lados:

1. **Compilação nativa em C (`Nuitka` + `MSVC`):** o Nuitka converte os módulos Python em código C e compila tudo diretamente com o compilador da Microsoft (`MSVC`) para binário nativo x64 em modo `--standalone`, sem distribuir arquivos `.py` ou `.pyc` soltos. A interface desktop web (`web_ui/`) também passa por etapa de cópia limpa antes de entrar no pacote.
2. **Smoke test automático pós-build:** logo após o Nuitka terminar a linkagem, o script executa `EloCopyTrader.exe --package-check` no próprio binário recém-compilado. Se qualquer módulo essencial (`cryptography`, `comtypes.gen.Accessibility`, `tkinter`, WebView) falhar ao carregar, o build aborta antes mesmo de gerar o instalador.
3. **Instalador Inno Setup 6 sem privilégio de administrador:** o instalador comprime o pacote em `lzma2/ultra64`, instala em `{localappdata}\Programs\EloCopyTrader` (`PrivilegesRequired=lowest`, sem precisar de senha de admin em máquinas corporativas ou restritas) e gerencia fechamento e reabertura automática em upgrades.

Vale ser transparente sobre o limite dessa proteção: nenhum executável desktop é 100% impossível de analisar com engenharia reversa dedicada. Por isso a proteção crítica de negócio nunca fica só na ofuscação do binário, e sim no servidor validando assinatura **Ed25519**, quotas, vencimento e vínculo de máquina. Do ponto de vista de privacidade do operador, o aplicativo também nunca pede, lê ou armazena senha do Profit ou da corretora, trabalhando apenas sobre as instâncias já autenticadas pelo próprio trader no Windows.
