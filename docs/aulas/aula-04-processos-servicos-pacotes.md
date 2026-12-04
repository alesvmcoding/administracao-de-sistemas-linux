# Aula 04 — Processos, serviços e pacotes

> Trilha de aprendizado: Administração de Sistemas Linux  
> Ambiente: Ubuntu Server (LAB-LINUX-01)  
> Metodologia: teoria, laboratório e simulação de chamados  
> Status: Concluída

## Índice

- [1. Objetivo](#1-objetivo)
- [2. Módulo 01 — Processos, sinais e controle de jobs](#2-módulo-01--processos-sinais-e-controle-de-jobs)
- [3. Módulo 02 — Systemd, serviços e daemons](#3-módulo-02--systemd-serviços-e-daemons)
- [4. Módulo 03 — Gerenciamento de pacotes com apt](#4-módulo-03--gerenciamento-de-pacotes-com-apt)
- [5. Troubleshooting](#5-troubleshooting)
- [6. Atividades práticas](#6-atividades-práticas)
- [7. Competências desenvolvidas](#7-competências-desenvolvidas)
- [8. Evolução do aprendizado](#8-evolução-do-aprendizado)
- [9. Consolidação do aprendizado](#9-consolidação-do-aprendizado)
- [10. Observação documental](#10-observação-documental)
- [11. Próxima aula](#11-próxima-aula)
- [12. Navegação](#12-navegação)

---

## 1. Objetivo

Desenvolver autonomia operacional para monitorar e controlar processos em execução, administrar serviços gerenciados pelo `systemd`, investigar falhas por meio do `journalctl` e conduzir o ciclo de vida de pacotes com o `apt` em servidores Ubuntu Server.

No cotidiano de suporte técnico e infraestrutura, esses três pilares atuam em conjunto: uma aplicação instalada por pacote executa como um ou mais processos, frequentemente orquestrados como serviços pelo `systemd`. Compreender como essas camadas se relacionam permite diagnosticar lentidões, indisponibilidades e efeitos colaterais de atualizações com método e segurança.

### 1.1. Escopo da aula

- **Módulo 01 — Processos, sinais e controle de jobs:** hierarquia `PID`/`PPID`, estados de processos, monitoramento com `ps`, `top` e `htop`, encerramento seguro com `kill` e `pkill` e controle de tarefas na sessão (`Ctrl+C`, `Ctrl+Z`, `jobs`, `bg` e `fg`).
- **Módulo 02 — Systemd, serviços e daemons:** papel do `systemd` (`PID 1`), diferença entre `daemon` e `unit`, inspeção e controle com `systemctl`, diferença entre execução atual e inicialização no boot, escolha entre `reload` e `restart` e diagnóstico de logs com `journalctl`.
- **Módulo 03 — Gerenciamento de pacotes com `apt`:** atualização de índices versus instalação e atualização de pacotes, análise de dependências antes de confirmar operações, consulta com `apt policy`, diferença entre `apt remove` e `apt purge` e uso consciente de `apt autoremove`.

### 1.2. Ambiente utilizado

| Recurso | Configuração |
|---|---|
| Sistema operacional | Ubuntu Server |
| Virtualização | Oracle VirtualBox |
| Hostname | `LAB-LINUX-01` |
| Usuário administrativo | `lab_user` |
| Acesso remoto | OpenSSH (`ssh.service`) |
| Gerenciador de inicialização | `systemd` (`PID 1`) |
| Gerenciador de pacotes | `apt` / `dpkg` |

---

## 2. Módulo 01 — Processos, sinais e controle de jobs

### 2.1. Para que serve entender processos no suporte e na infraestrutura

Todo programa, comando ou serviço em execução no Linux corresponde a um ou mais processos gerenciados pelo kernel. Em incidentes reais de suporte técnico — como servidor lento, memória esgotada, terminal travado ou serviço que não libera uma porta —, saber identificar qual processo está rodando, quem o iniciou, em que estado ele se encontra e quanto de CPU e RAM está consumindo é o primeiro passo para agir sem reiniciar o servidor desnecessariamente.

### 2.2. Conceitos fundamentais

| Conceito | Descrição | Por que importa no diagnóstico |
|---|---|---|
| Processo | Instância de um programa em execução na memória, com contexto próprio | Permite isolar o componente exato que está falhando ou consumindo recursos |
| `PID` (Process ID) | Identificador numérico único atribuído ao processo enquanto está ativo | É o alvo preciso para inspeção e envio de sinais sem afetar outros processos |
| `PPID` (Parent Process ID) | `PID` do processo pai que originou o processo atual | Revela a hierarquia (ex.: sessões ou workers filhos de um daemon ou shell) |
| Relação pai/filho | Estrutura em árvore onde processos geram subprocessos a partir do `PID 1` | Ajuda a entender se um processo será recriado pelo pai ou se pertence a um serviço |
| Estado do processo (`STAT`) | Condição atual de execução controlada pelo kernel | Diferencia um processo ativo de um processo aguardando E/S ou suspenso pelo usuário |
| Sinal (`signal`) | Notificação enviada ao processo para controlar seu comportamento | Permite encerramento gracioso antes de recorrer a uma interrupção forçada |

#### Principais estados de processos observados no monitoramento

| Código | Estado | Interpretação prática |
|---|---|---|
| `R` | Running / Runnable | Em execução na CPU ou pronto na fila aguardando tempo de processador |
| `S` | Interruptible sleep (dormindo) | Aguardando um evento ou entrada (ex.: daemon aguardando conexão de rede); é o estado mais comum em processos saudáveis ociosos |
| `T` | Stopped (suspenso) | Execução pausada, geralmente por `Ctrl+Z` ou por sinal de parada (`SIGTSTP`/`SIGSTOP`) |
| `D` | Uninterruptible sleep | Aguardando operação de E/S (geralmente disco); não responde imediatamente a sinais até concluir a espera |
| `Z` | Zombie | Processo já encerrado cujo registro permanece na tabela aguardando coleta do código de saída pelo processo pai |

!!! note "Nem todo processo em estado `S` está travado"
    Em servidores Linux, a maioria dos daemons e shells aparece em estado `S` (dormindo) grande parte do tempo. Isso indica apenas que estão aguardando uma nova solicitação, pacote de rede ou comando. Já o estado `T` indica explicitamente que o processo foi suspenso e não voltará a avançar até receber instrução de retomada (`bg`/`fg` ou `SIGCONT`).

### 2.3. Monitoramento de processos e consumo de recursos

A escolha da ferramenta depende do tipo de investigação necessária:

| Ferramenta | Tipo de leitura | Quando usar | O que observar |
|---|---|---|---|
| `ps` | Fotografia instantânea (estática) | Pesquisar `PID`/`PPID`, conferir estado exato de um processo ou combinar com `grep` em diagnósticos e scripts | Colunas `USER`, `PID`, `PPID`, `STAT`, `%CPU`, `%MEM` e `CMD` |
| `top` | Monitoramento contínuo em tempo real (nativo) | Investigar picos de CPU, consumo de memória, load average e processos ativos em qualquer servidor Linux | Cabeçalho de carga/CPU/RAM, lista ordenada por consumo e coluna `S` (estado) |
| `htop` | Monitoramento interativo aprimorado | Navegar visualmente por árvore de processos, filtrar por nome/usuário e enviar sinais de forma assistida | Barras de CPU/memória por núcleo, visão em árvore (`F5`), filtro (`F4`) e busca (`F3`) |

Exemplos de referência para inspeção:

```bash
# Listar todos os processos com usuário, consumo de CPU/memória, estado e comando
ps aux

# Exibir relação pai e filho (PID e PPID) em formato padrão completo
ps -ef

# Consultar colunas específicas para diagnóstico objetivo
ps -eo pid,ppid,user,stat,%cpu,%mem,cmd --sort=-%cpu | head -n 15

# Monitorar consumo de CPU, memória e processos em tempo real
top

# Monitoramento interativo com visão em árvore (quando o pacote htop estiver instalado)
htop
```

**Guia rápido para ler as colunas de `ps aux` e `ps -ef`:**

| Coluna | Significado | O que observar em incidentes |
|---|---|---|
| `USER` / `UID` | Conta sob a qual o processo está rodando | Identifica se é processo de sistema (`root`, `systemd-*`) ou de um usuário/aplicação específica |
| `PID` | Identificador único do processo | Alvo exato para inspeção (`ps -p PID`) ou envio de sinal (`kill PID`) |
| `PPID` | `PID` do processo pai (visível no `ps -ef`) | Mostra se o processo é filho de `PID 1` (`systemd`) ou de outro daemon/shell (se for gerenciado pelo `systemd`, encerrar o filho pode fazê-lo ser reiniciado automaticamente) |
| `%CPU` / `%MEM` | Percentual atual de processador e memória RAM | Aponta rapidamente gargalos e processos fora de controle |
| `STAT` | Estado de execução (`R`, `S`, `T`, `D`, `Z`) | Diferencia processo ocioso normal (`S`), em uso de CPU (`R`) ou suspenso no terminal (`T`) |
| `COMMAND` / `CMD` | Executável e argumentos que iniciaram o processo | Confirma exatamente qual programa ou script você está prestes a encerrar |

### 2.4. Envio de sinais com `kill` e `pkill`

O nome `kill` costuma induzir à ideia de que o comando apenas "mata" processos à força, mas sua função real é **enviar sinais** a um ou mais processos.

| Sinal | Número | Ação | Quando usar |
|---|---:|---|---|
| `SIGTERM` | `15` | Solicita encerramento gracioso (padrão do `kill`) | **Sempre como primeira opção:** permite que o processo feche arquivos, libere locks e encerre conexões com segurança |
| `SIGKILL` | `9` | Força o encerramento imediato pelo kernel, sem chance de tratamento | **Último recurso:** apenas quando o processo não responde ao `SIGTERM` e o impacto da parada abrupta foi avaliado |
| `SIGHUP` | `1` | Historicamente desconexão de terminal; usado por muitos daemons para recarregar configuração | Quando suportado pelo daemon específico (em serviços `systemd`, preferir `systemctl reload`) |

```bash
# 1. Confirmar o PID e o comando antes de enviar qualquer sinal
ps -ef | grep -i nome_processo

# 2. Priorizar o encerramento seguro (SIGTERM - sinal 15, padrão)
kill 12345
# Forma explícita equivalente:
kill -15 12345

# 3. Validar se o processo encerrou
ps -p 12345

# 4. Somente se não responder ao SIGTERM, recorrer ao encerramento forçado (SIGKILL - sinal 9)
kill -9 12345
```

O comando `pkill` envia sinais selecionando processos por critério (como nome ou usuário), sem precisar informar o `PID` manualmente. Por atingir todos os processos que correspondam ao padrão informado, a boa prática é **validar antes com `pgrep -a`** quais processos serão afetados:

```bash
# Verificar primeiro quais processos correspondem ao critério
pgrep -a sleep

# Enviar SIGTERM apenas após confirmar o alvo
pkill sleep
```

!!! warning "Priorize sempre o encerramento seguro"
    Evite usar `kill -9` como reflexo imediato. Forçar o encerramento sem tentar `SIGTERM` pode deixar arquivos temporários órfãos, corromper gravações em andamento ou manter travas (`locks`) que dificultam a reinicialização da aplicação.

### 2.5. Controle de tarefas na sessão do terminal (`jobs`)

Ao executar comandos interativos em um terminal, nem sempre é necessário abrir outra sessão SSH ou encerrar um comando demorado. O shell permite controlar tarefas (*jobs*) vinculadas à sessão atual:

| Ação / Comando | O que faz | Estado resultante | Quando usar |
|---|---|---|---|
| `Ctrl+C` | Envia `SIGINT` ao processo em primeiro plano | Encerrado | Quando você deseja interromper definitivamente o comando atual |
| `Ctrl+Z` | Envia `SIGTSTP` ao processo em primeiro plano | Suspenso (`T`) | Quando precisa pausar uma tarefa e recuperar o prompt sem encerrá-la |
| `jobs` | Lista tarefas controladas pela sessão atual do shell (com número `[1]`, `[2]`...) | — | Para conferir quais tarefas estão suspensas ou rodando em segundo plano |
| `bg %1` | Retoma o job `1` em segundo plano (*background*) | Em execução (`R`/`S`) | Quando a tarefa não precisa do teclado e pode continuar enquanto você usa o terminal |
| `fg %1` | Traz o job `1` de volta ao primeiro plano (*foreground*) | Em execução (`R`/`S`) | Quando precisa interagir novamente com o comando ou encerrá-lo com `Ctrl+C` |

Exemplo de referência do fluxo de controle de jobs:

```bash
# Iniciar uma tarefa de demonstração em primeiro plano
sleep 300

# Pressionar Ctrl+Z para suspender (o processo entra em estado T)
# Consultar os jobs da sessão atual
jobs

# Retomar o job 1 em segundo plano para continuar usando o prompt
bg %1

# Conferir o estado do processo em paralelo
ps -o pid,ppid,stat,cmd -C sleep

# Trazer de volta ao primeiro plano quando necessário (e encerrar com Ctrl+C ou kill)
fg %1
```

### 2.6. Comandos estudados no Módulo 01

| Comando / Atalho | Finalidade |
|---|---|
| `ps aux` / `ps -ef` | Listar processos ativos, usuários, consumo de recursos e relação `PID`/`PPID` |
| `top` | Monitorar processos, carga média, CPU e memória em tempo real |
| `htop` | Monitorar e gerenciar processos em interface interativa |
| `jobs` | Listar tarefas suspensas ou em segundo plano na sessão atual do shell |
| `bg [%n]` | Retomar uma tarefa suspensa em segundo plano |
| `fg [%n]` | Trazer uma tarefa em segundo plano ou suspensa para o primeiro plano |
| `kill [-sinal] PID` | Enviar um sinal a um processo específico (`SIGTERM`/15 por padrão) |
| `pkill [-sinal] padrao` | Enviar um sinal a processos selecionados por nome ou critério |
| `Ctrl+C` / `Ctrl+Z` | Interromper (`SIGINT`) ou suspender (`SIGTSTP`, estado `T`) o processo em primeiro plano |

---

## 3. Módulo 02 — Systemd, serviços e daemons

### 3.1. Papel do `systemd` (`PID 1`) e diferença entre `daemon` e `unit`

No Ubuntu Server, o `systemd` é o primeiro processo iniciado pelo kernel durante o boot, ocupando sempre o **`PID 1`**. Ele atua como gerenciador de sistema e serviços: inicializa recursos em paralelo, monitora processos em segundo plano, aplica políticas de reinicialização e centraliza o registro de eventos via `journald`.

Uma confusão frequente no início dos estudos é tratar `daemon` e `unit` como sinônimos. Embora trabalhem juntos, representam camadas diferentes:

| Conceito | O que é | Exemplo no `LAB-LINUX-01` |
|---|---|---|
| `daemon` | Processo real em execução contínua em segundo plano, atendendo requisições sem vínculo com um terminal interativo | Processo `/usr/sbin/sshd` escutando na porta TCP `22` |
| `unit` | Definição declarativa (arquivo de configuração) que descreve para o `systemd` como iniciar, parar, recarregar e monitorar um recurso | Arquivo da unidade `ssh.service` gerenciada pelo `systemd` |

Em resumo: o **`daemon`** é o processo que faz o trabalho; a **`unit`** é a ficha técnica que ensina o `systemd` a controlar esse processo (e outros recursos como sockets, timers e pontos de montagem).

### 3.2. Inspeção de estado e detecção de falhas

Antes de alterar qualquer serviço em produção ou laboratório, é indispensável inspecionar sua situação atual:

| Comando | Finalidade | O que observar na saída |
|---|---|---|
| `systemctl status ssh` | Exibir visão detalhada da unidade | Linhas `Loaded` (habilitação no boot), `Active` (estado atual e tempo), `Main PID` e últimas linhas de log |
| `systemctl is-active ssh` | Retornar somente o estado de execução atual | `active`, `inactive` ou `failed` (útil em validação rápida e scripts) |
| `systemctl is-enabled ssh` | Retornar se o serviço inicia automaticamente no boot | `enabled`, `disabled`, `static` ou `masked` |
| `systemctl is-failed ssh` | Verificar objetivamente se a unidade está em estado de falha | `failed` (com falha) ou `active`/`inactive` (sem falha registrada) |

```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
systemctl is-failed ssh
```

**Guia rápido para ler a saída de `systemctl status <servico>` linha por linha:**

| Campo da saída | O que informa | Como interpretar no troubleshooting |
|---|---|---|
| `Loaded:` | Caminho do arquivo `.service` e política de boot (`enabled`/`disabled`) | Confirma se a unit existe, onde está definida e se subirá após um reboot |
| `Active:` | Estado atual (`active (running)`, `inactive (dead)` ou `failed`) e há quanto tempo está nesse estado | Um tempo muito curto (poucos segundos) sugere reinicialização recente ou loop de falhas |
| `Main PID:` | `PID` do processo principal do daemon e código de saída em caso de erro | Liga a camada do `systemd` à camada de processos (Módulo 01) |
| `Memory:` / `CPU:` | Consumo agregado de recursos da unidade | Ajuda a correlacionar lentidão do servidor com um serviço específico |
| Bloco final de linhas | Últimas mensagens do `journald` para aquela unit | Dá o primeiro indício da falha, mas deve ser aprofundado com `journalctl -xeu <unidade> --no-pager` |

### 3.3. Execução atual vs. inicialização no boot (`reload` vs. `restart`)

No `systemd`, **controlar se o serviço está rodando agora** e **configurar se ele sobe automaticamente no próximo boot** são operações independentes:

| Dimensão | Operações | Efeito prático |
|---|---|---|
| Execução atual (tempo real) | `start`, `stop`, `reload`, `restart` | Altera apenas o estado presente do serviço; não muda o comportamento após reinicialização do servidor |
| Inicialização no boot | `enable`, `disable` | Cria ou remove links simbólicos para subir (ou não) a unidade no boot; não inicia nem para o serviço imediatamente (salvo com `--now`) |

#### Quando preferir `reload` em vez de `restart`

| Ação | Comportamento interno | Quando escolher |
|---|---|---|
| `sudo systemctl reload servico` | Solicita ao daemon que releia seus arquivos de configuração sem encerrar o processo principal | **Preferível em serviços ativos em produção** (quando suportado pela unidade): aplica ajustes sem derrubar conexões em andamento |
| `sudo systemctl restart servico` | Interrompe completamente o processo atual e inicia uma nova instância | Necessário quando o serviço está parado/com falha, quando a unidade não suporta `reload` ou quando a mudança exige reinicialização completa |

!!! danger "Cuidado operacional após falha por mudança de configuração"
    Quando um serviço entra em falha logo após uma edição de configuração, **não execute `sudo systemctl restart` às cegas repetidamente**. Leia primeiro o `systemctl status` e os logs completos com `journalctl -xeu <servico> --no-pager` para identificar a diretiva inválida ou o erro de permissão/porta. Reiniciar sem corrigir a causa apenas repete a falha e pode agravar a indisponibilidade.

### 3.4. Leitura de logs por unidade com `journalctl`

O `systemctl status` mostra apenas um resumo com poucas linhas recentes. Para investigação real de incidentes, o comando `journalctl` permite consultar os registros completos mantidos pelo `systemd-journald`:

```bash
# Consultar as últimas 15 entradas da unidade ssh sem paginação interativa
journalctl -u ssh -n 15 --no-pager

# Consultar logs detalhados com explicações adicionais (-x) posicionados no fim (-e)
journalctl -xeu ssh --no-pager
```

| Parâmetro | Significado | Utilidade no diagnóstico |
|---|---|---|
| `-u <unidade>` | Filtra registros de uma unidade específica (ex.: `ssh` / `ssh.service`) | Elimina ruído de outros serviços e foca no componente afetado |
| `-n <qtd>` | Limita a saída às últimas `N` linhas | Facilita inspeção rápida e coleta limpa de evidências |
| `-x` | Acrescenta textos explicativos do catálogo de mensagens quando disponíveis | Ajuda a interpretar causas comuns de falhas de inicialização |
| `-e` | Posiciona diretamente no final dos registros mais recentes | Acelera a leitura do evento que acabou de ocorrer |
| `--no-pager` | Imprime diretamente no terminal sem abrir o paginador `less` | Evita truncamento lateral e facilita leitura/cópia de linhas completas |

### 3.5. Fluxo de diagnóstico de serviços no `systemd`

```mermaid
flowchart TD
    A["Serviço indisponível ou falha após manutenção"] --> B["Consultar estado: systemctl status e is-active"]
    B --> C["Ler logs detalhados: journalctl -xeu unidade --no-pager"]
    C --> D{"Erro de configuração ou sintaxe identificado?"}
    D -->|Sim| E["Corrigir configuração e validar sintaxe"]
    D -->|Não| F["Investigar porta, permissões e dependências"]
    E --> G{"Serviço estava ativo e suporta reload?"}
    F --> G
    G -->|Sim| H["Aplicar sudo systemctl reload unidade"]
    G -->|Não| I["Aplicar sudo systemctl restart unidade"]
    H --> J["Validar is-active, is-enabled e status"]
    I --> J
```

### 3.6. Comandos estudados no Módulo 02

| Comando | Finalidade |
|---|---|
| `systemctl status servico` | Inspecionar estado detalhado, `PID`, habilitação e linhas recentes de log |
| `systemctl is-active servico` | Confirmar se a unidade está em execução no momento |
| `systemctl is-enabled servico` | Confirmar se a unidade está configurada para iniciar no boot |
| `systemctl is-failed servico` | Verificar se a unidade encontra-se em estado de falha |
| `sudo systemctl start\|stop servico` | Iniciar ou parar um serviço na execução atual |
| `sudo systemctl reload servico` | Recarregar configurações de um serviço ativo sem interromper o processo |
| `sudo systemctl restart servico` | Parar e iniciar novamente um serviço |
| `sudo systemctl enable\|disable servico` | Habilitar ou desabilitar inicialização automática no boot |
| `journalctl -u servico -n 15 --no-pager` | Consultar os últimos registros da unidade sem paginador |
| `journalctl -xeu servico --no-pager` | Consultar logs recentes detalhados com mensagens explicativas para troubleshooting |

### 3.7. Evidências práticas observadas no `LAB-LINUX-01` e avaliação

Durante a prática do Módulo 02 no servidor `LAB-LINUX-01`, foi executado o comando:

```bash
journalctl -u ssh -n 15 --no-pager
```

Na saída real observada no laboratório, foram identificados três marcos operacionais fundamentais para leitura de histórico de serviços:

| Evidência observada no `LAB-LINUX-01` | Interpretação técnica |
|---|---|
| Encerramento gracioso do `sshd` com sinal `15` (`SIGTERM`) | Confirma parada ordenada do daemon antes de reinicialização/desligamento, em contraste com queda abrupta (`SIGKILL`) |
| Marcador de boot do sistema no journal | Permite separar eventos da inicialização anterior dos eventos do boot atual durante análises de linha do tempo |
| Registro de autenticação de `lab_user` a partir de `10.0.2.2` | Confirma acesso SSH bem-sucedido originado pelo gateway NAT do host VirtualBox após o restabelecimento do serviço |

Na avaliação do Módulo 02, obteve-se a nota **`8,0/10`**, abrangendo teoria e a simulação de chamado de falha no `ssh.service` após alteração de configuração (documentada integralmente no [Chamado 009](../chamados/chamado-009.md)).

---

## 4. Módulo 03 — Gerenciamento de pacotes com `apt`

### 4.1. Atualização de índices vs. instalação e atualização de pacotes

Em distribuições baseadas em Debian e Ubuntu, o `apt` atua como interface de alto nível sobre o `dpkg`, resolvendo dependências automaticamente a partir dos repositórios configurados. Um erro clássico de administração é confundir atualização de catálogo com atualização de software:

| Operação | Comando | O que altera no servidor |
|---|---|---|
| Atualizar índices | `sudo apt update` | Baixa apenas as listas mais recentes de pacotes e versões disponíveis nos repositórios; **não** instala nem atualiza nenhum software |
| Instalar pacote | `sudo apt install pacote` | Baixa e instala o pacote solicitado junto às dependências necessárias |
| Atualizar pacotes instalados | `sudo apt upgrade` | Instala novas versões dos pacotes já presentes no sistema conforme o índice atualizado |

!!! warning "Confira sempre as dependências antes de confirmar"
    Ao executar `apt install`, `apt upgrade` ou `apt remove`, o `apt` apresenta um resumo dos pacotes que serão instalados, atualizados ou removidos antes de pedir confirmação (`S/n`). Ler essa lista antes de prosseguir evita efeitos colaterais graves, como a remoção acidental de bibliotecas compartilhadas ou a atualização inesperada de um componente crítico que possa quebrar aplicações em produção.

### 4.2. Consulta de pacotes com `apt policy`

Antes de instalar ou atualizar um software — ou ao diagnosticar conflitos de versão —, o comando `apt policy` mostra de forma objetiva o que está instalado, qual versão candidata seria instalada e de qual repositório ela provém:

```bash
apt policy tree
apt policy openssh-server
```

| Campo observado no `apt policy` | Significado |
|---|---|
| `Installed` | Versão atualmente instalada no servidor (ou `(none)` se não estiver instalado) |
| `Candidate` | Versão que o `apt` selecionaria em uma instalação ou atualização |
| Tabela de versões (`Version table`) | Lista todas as versões conhecidas, sua prioridade numérica e o repositório/arquivo de origem |

### 4.3. Instalação, remoção (`remove` vs. `purge`) e pacotes órfãos (`autoremove`)

Remover um pacote no Linux exige decidir o que fazer com os arquivos de configuração e com as dependências que deixaram de ser usadas por outros softwares:

| Comando | Remove binários do pacote? | Mantém arquivos de configuração em `/etc`? | Remove dependências órfãs automaticamente? | Quando usar |
|---|---|---|---|---|
| `sudo apt install pacote` | — | Cria configurações padrão | — | Instalar software necessário após `sudo apt update` |
| `sudo apt remove pacote` | Sim | **Sim** (mantém configurações) | **Não** (apenas exibe aviso) | Quando o pacote pode ser reinstalado no futuro preservando ajustes |
| `sudo apt purge pacote` | Sim | **Não** (apaga arquivos de configuração gerenciados) | **Não** | Quando é necessário remover completamente o software e limpar configurações antigas ou corrompidas |
| `sudo apt autoremove` | Remove apenas pacotes órfãos | Mantém configurações dos órfãos (use `--purge` para apagar também) | Sim, mediante confirmação explícita | Para limpar dependências instaladas automaticamente que não são mais exigidas por nenhum pacote |

!!! info "Comportamento do `apt remove` em relação ao `autoremove`"
    O comando `sudo apt remove` **não** executa a remoção automática de pacotes órfãos. Quando detecta dependências sem uso remanescente, o `apt` apenas exibe uma notificação sugerindo executar `sudo apt autoremove`. Isso protege o administrador, permitindo revisar a lista de pacotes órfãos antes de confirmar a limpeza.

### 4.4. Comandos estudados no Módulo 03

| Comando | Finalidade |
|---|---|
| `sudo apt update` | Atualizar os índices locais de pacotes a partir dos repositórios configurados |
| `sudo apt upgrade` | Atualizar os pacotes instalados para versões mais recentes |
| `apt policy pacote` | Consultar versão instalada, versão candidata e repositórios de origem do pacote |
| `sudo apt install pacote` | Instalar um pacote e suas dependências após conferência |
| `sudo apt remove pacote` | Remover os arquivos do pacote mantendo seus arquivos de configuração |
| `sudo apt purge pacote` | Remover o pacote e os arquivos de configuração gerenciados por ele |
| `sudo apt autoremove` | Remover explicitamente dependências órfãs não mais necessárias, mediante conferência |

### 4.5. Evidência prática no `LAB-LINUX-01` — Ciclo de vida do pacote `tree`

Para observar na prática o funcionamento integrado entre `apt` e `dpkg`, foi realizado no `LAB-LINUX-01` o teste completo de instalação e remoção do pacote `tree`:

```bash
sudo apt update
apt policy tree
sudo apt install tree
sudo apt remove tree
```

Observações registradas na execução prática em laboratório:

| Etapa prática | Comportamento observado no `LAB-LINUX-01` |
|---|---|
| `sudo apt install tree` | Leitura das listas de pacotes, construção da árvore de dependências, download do pacote `.deb`, desempacotamento e configuração conduzidos pelo `dpkg`, incluindo atualização de gatilhos (como páginas de manual) |
| `sudo apt remove tree` | Desinstalação dos arquivos do pacote pelo `dpkg` e apresentação do aviso do `apt` sobre o uso explícito de `sudo apt autoremove` quando existirem pacotes instalados automaticamente que não sejam mais necessários |

---

## 5. Troubleshooting

### 5.1. Falha no serviço `ssh.service` após alteração de configuração

**Sintoma**

O serviço `ssh.service` entra em estado de falha (`failed`) após manutenção em sua configuração, impedindo novas conexões remotas ao servidor.

**Causa**

Alteração incorreta ou diretiva inválida aplicada ao serviço antes da recarga/reinicialização, seguida de tentativa de reinicialização sem leitura prévia dos registros de erro.

**Diagnóstico**

```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-failed ssh
journalctl -xeu ssh --no-pager
```

**Solução**

1. Ler a mensagem exata do erro no `journalctl -xeu ssh --no-pager` antes de tentar reiniciar o serviço novamente.
2. Localizar a linha indicada no arquivo de configuração (`cat -n /etc/ssh/sshd_config`), corrigir a diretiva inválida (`sudo nano /etc/ssh/sshd_config`) e validar a sintaxe com `sudo sshd -t` *(referência complementar)*.
3. Aplicar `sudo systemctl restart ssh` (ou `sudo systemctl reload ssh` caso o serviço já estivesse ativo e suportasse recarga sem interrupção).
4. Confirmar a normalização com `systemctl is-active ssh`, `systemctl is-enabled ssh` e `systemctl status ssh`.

**Aprendizado**

Reiniciar um serviço às cegas não corrige erros de configuração e pode agravar a indisponibilidade. Inspecionar o status e os logs da unidade antes de agir acelera a resolução e evita retrabalho.

**Referência:** [Chamado 009](../chamados/chamado-009.md).

### 5.2. Processo suspenso em estado `T` após `Ctrl+Z`

**Sintoma**

Um comando aparentemente "sumiu" do terminal ou mantém um recurso ocupado mesmo depois de o prompt voltar a aceitar digitação.

**Causa**

Utilização de `Ctrl+Z` (`SIGTSTP`) no lugar de `Ctrl+C` (`SIGINT`), deixando o processo pausado em estado `T` (*stopped*) na sessão atual em vez de encerrado.

**Diagnóstico**

```bash
jobs
ps -eo pid,ppid,stat,cmd | grep -w T
```

**Solução**

Decidir se a tarefa deve continuar ou ser encerrada:

```bash
# Retomar em segundo plano
bg %1

# Ou trazer ao primeiro plano para finalizar com Ctrl+C
fg %1

# Ou encerrar diretamente com sinal gracioso (SIGTERM)
kill <PID>
```

**Aprendizado**

Diferenciar interrupção (`Ctrl+C`) de suspensão (`Ctrl+Z`) evita acúmulo de processos parados em sessões administrativas e facilita o uso produtivo do terminal.

### 5.3. Uso prematuro de `kill -9` (`SIGKILL`)

**Sintoma**

Aplicação apresenta arquivos temporários residuais, bloqueios presos ou necessidade de recuperação após ser finalizada manualmente.

**Causa**

Envio direto de `SIGKILL` (`kill -9`) sem tentar primeiro o encerramento gracioso com `SIGTERM` (`kill` / `kill -15`).

**Diagnóstico**

```bash
ps -ef | grep -i nome_processo
```

**Solução**

Adotar sempre o escalonamento seguro: validar o `PID`, enviar `kill <PID>` (`SIGTERM`), aguardar e verificar se o processo encerrou; somente em caso de não resposta comprovada recorrer a `kill -9 <PID>`.

**Aprendizado**

`SIGTERM` permite que o software encerre com integridade; `SIGKILL` é recurso de exceção.

### 5.4. Confusão entre remoção de pacote, remoção de configurações e limpeza de órfãos

**Sintoma**

Ao reinstalar um software anteriormente removido com `apt remove`, configurações antigas voltam a ser aplicadas; ou o administrador espera que `apt remove` limpe automaticamente todas as dependências não utilizadas.

**Causa**

Desconhecimento da diferença entre `apt remove` (preserva arquivos de configuração), `apt purge` (remove configurações gerenciadas) e `apt autoremove` (comando explícito para dependências órfãs).

**Diagnóstico**

```bash
apt policy pacote
```

**Solução**

- Utilizar `sudo apt purge pacote` quando for desejável eliminar também os arquivos de configuração do pacote.
- Revisar a lista apresentada antes de executar `sudo apt autoremove` para remover dependências órfãs com segurança.

**Aprendizado**

Entender o ciclo de vida no `apt` evita tanto configurações residuais indesejadas quanto remoções acidentais de dependências.

---

## 6. Atividades práticas

| Chamado | Cenário técnico | Documentação |
|---|---|---|
| 009 | Diagnóstico de falha no serviço `ssh.service` após manutenção de configuração | [Consultar](../chamados/chamado-009.md) |

### 6.1. Chamado 009 — Falha no serviço `ssh.service` após manutenção de configuração

Simulação integrante da avaliação do Módulo 02 no `LAB-LINUX-01` (nota `8,0/10`). O cenário trabalhou a investigação de indisponibilidade do serviço `ssh.service` após alteração de configuração, reforçando a disciplina de consultar `systemctl status` e `journalctl -xeu ssh --no-pager` antes de executar `sudo systemctl restart ssh`, além de validar estado atual (`is-active`), inicialização no boot (`is-enabled`) e critérios de decisão entre `reload` e `restart`.

Conhecimentos relacionados:

- Arquitetura do `systemd` (`PID 1`), `daemon` e `unit`.
- Consulta de status e falhas com `systemctl`.
- Análise de logs por unidade com `journalctl`.
- Diferenciação entre `reload` e `restart` em serviços ativos.
- Validação pós-correção de disponibilidade e inicialização automática.

### 6.2. Práticas complementares em laboratório

- Inspeção real de histórico do OpenSSH no `LAB-LINUX-01` via `journalctl -u ssh -n 15 --no-pager`, identificando encerramento gracioso (`SIGTERM` / sinal `15`), marcador de boot e autenticação de `lab_user` a partir de `10.0.2.2`.
- Exercício completo do ciclo de vida de pacotes com `tree` (`sudo apt install tree` e `sudo apt remove tree`), observando as etapas do `apt`/`dpkg` e o aviso de `autoremove`.

---

## 7. Competências desenvolvidas

### Processos, sinais e jobs

- [x] Compreender `PID`, `PPID` e relação hierárquica entre processos pai e filho.
- [x] Monitorar processos, estados (`S`, `T`, `R`) e consumo de CPU/memória com `ps`, `top` e `htop`.
- [x] Enviar sinais com `kill` e `pkill`, priorizando `SIGTERM` antes de `SIGKILL`.
- [x] Controlar tarefas na sessão do terminal com `Ctrl+C`, `Ctrl+Z`, `jobs`, `bg` e `fg`.

### Systemd, serviços e logs de unidade

- [x] Explicar o papel do `systemd` (`PID 1`) e diferenciar `daemon` de `unit`.
- [x] Inspecionar serviços com `systemctl status`, `is-active`, `is-enabled` e `is-failed`.
- [x] Diferenciar controle de execução atual (`start`, `stop`, `reload`, `restart`) de inicialização no boot (`enable`, `disable`).
- [x] Escolher adequadamente entre `reload` e `restart` em serviços ativos.
- [x] Investigar falhas de serviços com `journalctl -u` e `journalctl -xeu --no-pager` antes de reiniciar.

### Gerenciamento de pacotes com `apt`

- [x] Diferenciar atualização de índices (`apt update`) de instalação/atualização de pacotes (`apt install`, `apt upgrade`).
- [x] Avaliar dependências e origem de versões com `apt policy` antes de confirmar alterações.
- [x] Diferenciar `apt remove`, `apt purge` e o papel explícito de `apt autoremove`.

As competências acima representam os conteúdos estudados e praticados nesta etapa da trilha no ambiente `LAB-LINUX-01`.

---

## 8. Evolução do aprendizado

### 8.1. Conhecimentos iniciais

Antes desta aula, o gerenciamento de pacotes e serviços havia sido introduzido de forma básica na Aula 01 para viabilizar o acesso remoto via OpenSSH. A Aula 04 aprofundou a visão de execução interna do Linux, conectando processos, sinais, gerenciamento de unidades pelo `systemd`, leitura de logs por serviço e manutenção segura de pacotes.

### 8.2. Dificuldades identificadas

- Diferenciar conceitualmente `daemon` (processo em execução) e `unit` (definição controlada pelo `systemd`).
- Lembrar de consultar os logs da unidade com `journalctl` antes de tentar reiniciar um serviço em falha após mudança de configuração.
- Distinguir na prática quando `reload` é preferível a `restart` em serviços ativos.
- Compreender que `apt remove` mantém arquivos de configuração e não remove automaticamente pacotes órfãos sem `apt autoremove`.

### 8.3. Ações de desenvolvimento

- Prática direta no `LAB-LINUX-01` com comandos de inspeção de processos, controle de jobs e envio de sinais.
- Leitura guiada de saída real do `journalctl -u ssh -n 15 --no-pager` correlacionando sinal `SIGTERM`, evento de boot e autenticação de `lab_user`.
- Avaliação formal do Módulo 02 (nota `8,0/10`) com simulação de incidente no `ssh.service`.
- Teste prático de instalação e remoção do pacote `tree`, observando etapas do `apt`/`dpkg` e avisos de dependências.

### 8.4. Evolução observada

| Conhecimento | Evolução |
|---|---|
| Processos e estados | Leitura segura de `PID`, `PPID`, estados `S`/`T` e consumo de CPU/memória |
| Sinais e controle de jobs | Priorização de `SIGTERM` sobre `SIGKILL` e domínio de `Ctrl+Z`, `jobs`, `bg` e `fg` |
| Arquitetura `systemd` | Separação clara entre `daemon` e `unit`, e entre execução atual e boot |
| Diagnóstico de serviços | Investigação com `systemctl` e `journalctl -xeu --no-pager` antes de reiniciar |
| Manutenção de pacotes | Conferência de dependências, uso de `apt policy` e distinção entre `remove`, `purge` e `autoremove` |

---

## 9. Consolidação do aprendizado

A conclusão dos três módulos da Aula 04 consolidou uma visão operacional integrada de servidores Linux:

1. **Processos** mostram o que está acontecendo na memória e na CPU neste instante, permitindo intervenções graduais e seguras (`SIGTERM` antes de `SIGKILL`; `jobs`/`bg`/`fg` para tarefas da sessão).
2. **Systemd e `journalctl`** dão controle estruturado sobre a disponibilidade dos serviços e fornecem evidências objetivas para diagnosticar falhas sem agir às cegas (`status` + `journalctl -xeu` antes de `restart`; `reload` quando possível em serviço ativo; validar sempre `is-active` e `is-enabled`).
3. **`apt` e `dpkg`** garantem previsibilidade na instalação, atualização e remoção de software, reduzindo riscos de quebra de dependências ou resíduos de configuração (`apt update` ≠ `apt upgrade`; revisar dependências; `remove` ≠ `purge`; `autoremove` explícito).

### 9.1. Como pensar como administrador Linux na Aula 04

- **Processo consumindo muito recurso ou travado?** Confirme `PID`, `PPID` e `CMD` primeiro (`ps`/`top`/`htop`). Se pertencer a um serviço do `systemd`, administre via `systemctl` em vez de matar o processo avulso; se for processo avulso, tente `kill PID` (`SIGTERM`) antes de `kill -9 PID` (`SIGKILL`).
- **Serviço falhou após manutenção?** Nunca dê `restart` em loop às cegas. Leia `systemctl status` e `journalctl -xeu <unidade> --no-pager`, localize e corrija a configuração, valide sintaxe (ex.: `sudo sshd -t`), suba o serviço (`reload` se ativo, `restart` se parado/em falha) e confirme `is-active` + `is-enabled`.
- **Vai instalar, atualizar ou remover um pacote?** Atualize o índice (`sudo apt update`), consulte origem e versão (`apt policy`), leia a lista de dependências antes de confirmar, escolha conscientemente entre `remove` (mantém configs) e `purge` (apaga configs) e só rode `sudo apt autoremove` após revisar os pacotes listados.

---

## 10. Observação documental

Este documento foi consolidado no fechamento da Aula 04 com base nas atividades reais executadas no laboratório `LAB-LINUX-01` (Ubuntu Server, usuário `lab_user`) e na avaliação do Módulo 02 (nota `8,0/10`).

Em conformidade com as diretrizes de integridade documental do repositório:

- Os eventos citados nas seções 3.7 e 4.5 (saída observada de `journalctl -u ssh -n 15 --no-pager` com sinal `15`/`SIGTERM`, marcador de boot e autenticação de `lab_user` via `10.0.2.2`, bem como o ciclo prático com o pacote `tree`) correspondem a evidências reais observadas no laboratório, descritas de forma factual sem transcrição bruta fabricada.
- Os blocos de comandos e fluxogramas apresentados ao longo dos módulos constituem procedimentos técnicos de referência para estudo e resposta rápida a incidentes.

---

## 11. Próxima aula

Com a conclusão de processos, serviços e pacotes, a próxima etapa da trilha aprofundará a investigação de logs do sistema operacional, correlação de eventos e diagnóstico integrado de incidentes.

**Próxima aula:** Aula 05 — Logs e diagnóstico (consultar [Planejamento das próximas aulas](planejamento-aulas-03-a-05.md)).

---

## 12. Navegação

- [Página inicial](../index.md)
- [Aula anterior — Arquivos e diretórios](aula-03-arquivos-e-diretorios.md)
- [Chamado 009 — Falha no serviço SSH](../chamados/chamado-009.md)
- [Catálogo de comandos](../comandos/catalogo-de-comandos.md)
- [Base de troubleshooting](../troubleshooting/README.md)
- [Planejamento das próximas aulas](planejamento-aulas-03-a-05.md)
