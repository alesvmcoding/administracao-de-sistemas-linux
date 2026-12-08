# Aula 05 — Logs e diagnóstico

> Trilha de aprendizado: Administração de Sistemas Linux  
> Ambiente: Ubuntu Server (LAB-LINUX-01)  
> Metodologia: teoria, laboratório e simulação de chamados  
> Status: Concluída

## Índice

- [1. Objetivo](#1-objetivo)
- [2. Módulo 01 — Fundamentos de logs](#2-módulo-01--fundamentos-de-logs)
- [3. Módulo 02 — Consulta de eventos do sistema com journalctl](#3-módulo-02--consulta-de-eventos-do-sistema-com-journalctl)
- [4. Módulo 03 — Diagnóstico integrado de incidentes](#4-módulo-03--diagnóstico-integrado-de-incidentes)
- [5. Troubleshooting](#5-troubleshooting)
- [6. Atividades práticas](#6-atividades-práticas)
- [7. Competências desenvolvidas](#7-competências-desenvolvidas)
- [8. Evolução do aprendizado](#8-evolução-do-aprendizado)
- [9. Consolidação do aprendizado](#9-consolidação-do-aprendizado)
- [10. Referências oficiais](#10-referências-oficiais)
- [11. Observação documental](#11-observação-documental)
- [12. Continuidade](#12-continuidade)
- [13. Navegação](#13-navegação)

---

## 1. Objetivo

Consolidar a análise de registros do sistema operacional e o diagnóstico integrado de incidentes no Ubuntu Server (`LAB-LINUX-01`), conectando recursos computacionais, rede, portas em escuta, permissões, processos, serviços no `systemd` e logs.

Em atendimentos de infraestrutura, ler logs apenas quando um serviço cai não basta: é necessário saber onde cada camada registra seus eventos (`/var/log`, `journald` e buffer do kernel), interpretar severidades sem confundir ruído com falha crítica, respeitar o fuso horário do servidor e construir uma linha do tempo fiel às evidências antes de aplicar correções.

### 1.1. Escopo da aula

- **Módulo 01 — Fundamentos de logs:** finalidade e anatomia de registros, níveis de severidade da RFC 5424 (`0` a `7`), estrutura de `/var/log`, papel do grupo `adm` e do `logrotate`, diferenças entre `rsyslog` e `systemd-journald`, e leitura do kernel com `dmesg`.
- **Módulo 02 — Consulta de eventos do sistema com `journalctl`:** filtros combináveis por unidade (`-u`), identificador (`-t`), inicialização (`--list-boots`, `-b`, `-b -1`), prioridade (`-p`), janela temporal (`--since` / `--until`), acompanhamento em tempo real (`-f`), mensagens do kernel (`-k`), conversão de fuso UTC vs. horário local e distinção do homônimo `ext4 journal`.
- **Módulo 03 — Diagnóstico integrado de incidentes:** método científico de troubleshooting (observar, formular hipótese, testar uma variável por vez, separar mitigação de causa raiz), correlação de mudanças recentes, inspeção de inodes (`df -i`) e sockets (`ss -tlnp`), e redação de parecer técnico em cinco blocos.

### 1.2. Ambiente utilizado

| Recurso | Configuração |
|---|---|
| Sistema operacional | Ubuntu Server |
| Virtualização | Oracle VirtualBox |
| Hostname | `LAB-LINUX-01` |
| Usuário administrativo | `lab_user` (membro de `adm` e `sudo`) |
| Fuso horário observado | UTC (`+00:00`) |
| Serviços de log observados | `systemd-journald` (persistente em `/var/log/journal`) e `rsyslog` (`/var/log`) |

---

## 2. Módulo 01 — Fundamentos de logs

### 2.1. Finalidade dos logs e anatomia de um registro

Logs registram em ordem cronológica eventos do kernel, dos serviços e das sessões de usuários. No Linux, os arquivos de registro variáveis ficam em `/var/log`.

Uma linha clássica de log traz quatro campos principais para montar a linha do tempo do incidente:

```text
2026-12-08T19:22:50.610315+00:00  LAB-LINUX-01  systemd-logind[931]:  New session '3' of user 'lab_user' ...
└──────────────┬───────────────┘  └────┬─────┘  └─────────┬────────┘  └─────────────────┬──────────────────┘
     Timestamp (com fuso)             Host           Processo[PID]             Mensagem do evento
```

| Campo | O que informa | Por que importa na investigação |
|---|---|---|
| Timestamp | Data, hora e deslocamento de fuso (`+00:00` indica UTC) | Permite alinhar registros de serviços diferentes e converter corretamente para o horário do chamado |
| Hostname | Nome do servidor emissor (`LAB-LINUX-01`) | Evita misturar registros em ambientes com coleta centralizada |
| `processo[PID]` | Nome do daemon ou componente e seu `PID` naquele momento | Liga o registro do log diretamente aos comandos de processo (`ps`, `pgrep`) |
| Mensagem | Ação ou erro relatado (conta, IP, arquivo ou falha) | Separa fato confirmado (ex.: tentativa recusada) de suposição |

### 2.2. Classificação de eventos (severidades da RFC 5424)

O protocolo Syslog (RFC 5424) define oito níveis numéricos de severidade de `0` a `7`. Quanto menor o número, maior a urgência operacional:

| Código | Nível | Significado | Prioridade na triagem |
|---:|---|---|---|
| `0` | `emerg` | Sistema inutilizável | Crítica imediata |
| `1` | `alert` | Ação corretiva imediata necessária | Crítica imediata |
| `2` | `crit` | Condições críticas em componente essencial | Alta |
| `3` | `err` | Condições de erro operacional | Alta |
| `4` | `warning` | Alerta: comportamento anômalo sem parada total imediata | Média (avaliar impacto) |
| `5` | `notice` | Condição normal, porém significativa | Baixa / contexto |
| `6` | `info` | Mensagem informativa de rotina | Contexto histórico |
| `7` | `debug` | Detalhamento para depuração | Apenas sob demanda |

### 2.3. Diretório `/var/log`, `rsyslog`, `systemd-journald` e kernel

No Ubuntu Server moderno, duas camadas trabalham lado a lado:

- **`systemd-journald`:** coleta mensagens do boot, do kernel e das unidades do `systemd` em formato binário estruturado e indexado, consultável via `journalctl`. Quando `/var/log/journal` existe, o histórico persiste entre reinicializações.
- **`rsyslog` (`/var/log`):** quando ativo, grava arquivos em texto plano roteados por categoria (*facility*), como `/var/log/syslog`, `/var/log/auth.log` e `/var/log/kern.log`. O `logrotate` arquiva, comprime e descarta arquivos antigos automaticamente para impedir o esgotamento do disco.

| Fonte | Conteúdo principal | Uso no diagnóstico |
|---|---|---|
| `/var/log/syslog` | Eventos gerais do sistema e serviços em plano de fundo | Cruzar eventos de múltiplos daemons em uma janela de tempo |
| `/var/log/auth.log` | Autenticações SSH, falhas de senha, `su`, `sudo` e sessões PAM | Investigar bloqueios de acesso, sessões abertas e uso de privilégios |
| `/var/log/kern.log` | Eventos do kernel e drivers gravados pelo `rsyslog` | Analisar erros de sistema de arquivos, disco, rede e segurança |
| `/var/log/dpkg.log` e `/var/log/apt/` | Instalações, atualizações e remoções de pacotes | Conferir o que mudou antes de uma falha após manutenção |
| `dmesg` / `journalctl -k` | *Kernel ring buffer* (boot, drivers, hardware, AppArmor, I/O) | Inspecionar eventos diretos do kernel; no Ubuntu com `kernel.dmesg_restrict=1`, `dmesg` exige `sudo` |

### 2.4. Comandos estudados no Módulo 01

```bash
id                                 # conferir participação no grupo adm
ls -lh /var/log                    # listar arquivos de log existentes e permissões
tail -n 15 /var/log/auth.log       # consultar eventos recentes de autenticação
tail -n 15 /var/log/syslog         # consultar eventos gerais recentes do sistema
sudo dmesg -T | tail -n 15         # ler mensagens recentes do kernel com data/hora legível
```

### 2.5. Evidências práticas observadas no `LAB-LINUX-01`

Durante as inspeções do Módulo 01 no `LAB-LINUX-01`, foram observados os seguintes registros reais:

- `id` confirmou `uid=1000(lab_user)` pertencente aos grupos `4(adm)` e `27(sudo)`, explicando a leitura direta dos arquivos com permissão `-rw-r-----` (`640`) e grupo proprietário `adm` sem precisar de `sudo`.
- `ls -lh /var/log` exibiu `auth.log`, `kern.log` e `syslog` sob grupo `adm`, arquivos rotacionados e comprimidos (`dmesg.0` e `dmesg.1.gz` a `dmesg.4.gz`) mantidos pelo `logrotate`, e o diretório `journal/` com grupo `systemd-journal` confirmando persistência do journal.
- A leitura de `/var/log/auth.log` registrou abertura de sessão com timestamp em UTC (`+00:00`) emitida por `systemd-logind[931]` para `lab_user`.
- `dmesg -T` exigiu `sudo` por restrição padrão do kernel no Ubuntu e exibiu evento real de auditoria `AppArmor` (`apparmor="DENIED"`, operação `open` bloqueada para o perfil `who` em `/etc/passwd`, `pid=1382`).

---

## 3. Módulo 02 — Consulta de eventos do sistema com `journalctl`

### 3.1. Filtros combináveis por unidade, boot, prioridade e período

O `journalctl` consulta diretamente os campos estruturados armazenados pelo `systemd-journald`, permitindo combinar filtros sem encadear vários `grep`:

| Opção | Finalidade | Exemplo de uso |
|---|---|---|
| `-u <unidade>` | Filtra registros de uma unit específica do `systemd` | `journalctl -u ssh --no-pager` |
| `-t <identificador>` | Filtra pelo campo `SYSLOG_IDENTIFIER` (como tags enviadas pelo `logger -t`) | `journalctl -b -t app-saipher --no-pager` |
| `--list-boots` | Lista inicializações armazenadas (índice relativo, Boot ID de 32 caracteres, início e fim) | `journalctl --list-boots` |
| `-b` / `-b -1` | Seleciona apenas o boot atual (`0`) ou o boot anterior (`-1`) | `journalctl -b -1 -p err --no-pager` |
| `-p <nível>` | Filtra a severidade indicada **e todas as mais graves** (ou faixa `DE..ATÉ`) | `journalctl -p err -b --no-pager` / `-p warning..err` |
| `--since` / `--until` | Recorta janela temporal com expressões absolutas ou relativas (`systemd.time(7)`) | `journalctl --since "-30min" --no-pager` |
| `-f` | Acompanha novas entradas em tempo real (encerrar com `Ctrl+C`) | `journalctl -u ssh -f` |
| `-k` | Exibe somente mensagens do kernel | `journalctl -k -b --no-pager` |
| `--no-pager` | Imprime direto no terminal sem abrir paginador | `journalctl -b -p warning -n 20 --no-pager` |
| `--disk-usage` | Mostra o espaço em disco ocupado pelos arquivos do journal | `journalctl --disk-usage` |

### 3.2. Conversão de fuso UTC e o homônimo `ext4 journal`

- **Fuso horário:** quando o servidor opera em UTC (`+00:00`) e o usuário relata um incidente em horário de Brasília (`-03:00`), é preciso somar 3 horas ao horário local para montar filtros absolutos no `--since` e `--until` (por exemplo, `14:30` BRT equivale a `17:30:00` UTC).
- **Homônimo `ext4 journal` vs. `systemd-journald`:** uma linha de erro do kernel como `EXT4-fs error (device sda2): Detected aborted journal` refere-se ao **diário de transações do sistema de arquivos `ext4`** em disco, não ao serviço de logs `systemd-journald`. Além disso, essa mensagem sozinha indica apenas que o kernel abortou o journal da partição `sda2`; confirmar a causa física exige correlacionar mensagens anteriores no `dmesg` / `journalctl -k`.

### 3.3. Evidências práticas observadas no `LAB-LINUX-01`

- `journalctl --list-boots` exibiu 6 boots gravados no journal persistente, com o boot atual (`0`) iniciado às `19:19:19` UTC de `2026-12-08`.
- `journalctl -b -p warning -n 20 --no-pager` exibiu alertas reais de prioridade `warning` do kernel (`workqueue: drm_fb_helper_damage_work hogged CPU for >10000us ...`).
- A comparação prática entre `journalctl -u ssh --since "-60min" --no-pager` e `journalctl -u ssh -f` demonstrou a diferença entre recorte histórico pontual e acompanhamento contínuo ao vivo com retorno ao prompt via `Ctrl+C`.

---

## 4. Módulo 03 — Diagnóstico integrado de incidentes

### 4.1. Método científico de troubleshooting e pontos cegos comuns

Investigar um incidente com método evita alterações às cegas que mascaram a causa ou agravam a indisponibilidade:

```mermaid
flowchart TD
    A["1. Observar sintomas reais<br>(recursos, portas, serviços e logs)"] --> B["2. Verificar mudanças recentes<br>(apt history e configs em /etc)"]
    B --> C["3. Formular 1 hipótese testável"]
    C --> D["4. Testar 1 variável por vez<br>(sem ação destrutiva)"]
    D --> E{"Hipótese confirmada?"}
    E -->|Não| C
    E -->|Sim| F["5. Mitigar ou corrigir e validar<br>(separar mitigação de causa raiz)"]
    F --> G["6. Registrar parecer em 5 blocos"]
```

Pontos cegos importantes verificados neste módulo:

- **Espaço em blocos (`df -h`) vs. inodes (`df -i`):** um sistema de arquivos pode ter gigabytes livres em `df -h`, mas atingir `100%` de uso em `df -i` por excesso de arquivos pequenos ou logs sem rotação, causando falha `No space left on device`.
- **Serviço ativo (`systemctl`) vs. porta aberta (`ss -tlnp`):** confirmar que uma unit está `active (running)` não garante que o processo está escutando na porta e no endereço esperados; `ss -tlnp` confirma os sockets TCP em escuta e os processos proprietários.
- **Mitigação vs. causa raiz:** restaurar a operação com segurança é prioridade durante a indisponibilidade, mas o chamado só deve cravar causa raiz quando houver evidência objetiva e validação pós-correção.

### 4.2. Estrutura de parecer técnico em 5 blocos

1. **Sintoma relatado:** o que falhou e desde quando.
2. **Linha do tempo (com fuso):** horário exato do evento no log separado do horário da coleta.
3. **Evidências observadas:** números medidos (`available`, `df -h`, `df -i`, `ss -tlnp`) e linhas literais relevantes do log.
4. **Ações e validações:** o que foi alterado (uma variável por vez) e qual teste comprovou o estado após o ajuste.
5. **Conclusão / status:** causa confirmada com prova ou andamento pendente de validação complementar.

### 4.3. Evidências práticas observadas no `LAB-LINUX-01`

No levantamento integrado do `LAB-LINUX-01`, foram coletados os seguintes indicadores reais:

- `timedatectl` confirmou relógio em `UTC`.
- Disco raiz com `9%` de uso em blocos (`df -h /`) e `5%` em inodes (`df -i /`).
- `ss -tlnp` confirmou portas TCP `22` (`sshd`) e `53` (`systemd-resolved`) em escuta.
- `systemctl --failed --no-pager` retornou `0 loaded units listed` e `journalctl --disk-usage` registrou `68.5M`.
- `journalctl -b -p err -n 15 --no-pager` registrou 3 mensagens do kernel às `19:19:27` UTC (`8s` após o boot) emitidas pelo driver gráfico virtual `vmwgfx 0000:00:02.0: [drm] *ERROR*` no VirtualBox, triadas como aviso esperado de hipervisor sem interface gráfica e sem impacto nos serviços do servidor.

---

## 5. Troubleshooting

### 5.1. Ausência aparente de `/var/log/syslog` por truncamento com `head`

**Sintoma**

Ao listar `/var/log` com `ls -lh /var/log | head -n 25`, o arquivo `/var/log/syslog` não apareceu na saída, sugerindo que ele não existia no servidor.

**Causa**

O comando `ls` ordena alfabeticamente e `head -n 25` interrompeu a listagem na letra `l` (`landscape`), ocultando todas as entradas posteriores, inclusive `syslog`.

**Diagnóstico**

```bash
ls -lh /var/log/syslog
```

**Solução**

Consultar diretamente o caminho desejado com `ls -lh /var/log/syslog` em vez de inferir ausência a partir de listagens truncadas por `head`.

**Aprendizado**

Saída cortada por `head` nunca comprova inexistência de arquivos abaixo do ponto de corte.

### 5.2. `journalctl -u` retornando `-- No entries --` para registros do `logger`

**Sintoma**

A consulta `journalctl -u app-saipher` retornou `-- No entries --` e gerou arquivos de evidência com `17` bytes e relatórios vazios (`0` linhas no `wc -l`).

**Causa**

A opção `-u` filtra unidades gerenciadas pelo `systemd` (como `ssh.service`). Mensagens enviadas por `logger -t app-saipher` usam o campo `SYSLOG_IDENTIFIER` (tag), e não uma unit do `systemd`.

**Diagnóstico**

```bash
journalctl -b -t app-saipher --no-pager
grep "app-saipher" /var/log/syslog
```

**Solução**

Substituir `-u` por `-t <tag>` no `journalctl` e, ao filtrar arquivos de texto com `grep`, buscar pela tag ou usar `-p warning` no `journalctl` em vez de esperar as palavras literais `"ERROR"` ou `"WARNING"` no corpo da mensagem.

**Aprendizado**

Conferir o campo correto de filtragem (`-u` para unit vs. `-t` para tag/identificador) e validar o tamanho e conteúdo do arquivo gerado antes de arquivar evidências.

### 5.3. Confusão entre `ext4 journal` e `systemd-journald`

**Sintoma**

Interpretação de mensagens do kernel contendo `Detected aborted journal` (`EXT4-fs error`) como falha do serviço de logs `systemd-journald`.

**Causa**

Homônimo técnico: tanto o sistema de arquivos `ext4` quanto o daemon de logs do `systemd` utilizam o termo *journal*.

**Diagnóstico**

```bash
journalctl -k -b --no-pager | grep -iE "ext4|journal"
```

**Solução**

Verificar o componente emissor na linha do log (`kernel: EXT4-fs error (device ...)` aponta o diário de transações do disco; falhas do daemon de logs aparecem sob `systemd-journald`).

**Aprendizado**

Sempre ler quem emitiu o evento na linha do log antes de atribuir a causa a um serviço.

### 5.4. Triagem de erros `vmwgfx` no VirtualBox e diferença de fuso UTC

**Sintoma**

Presença de 3 linhas `*ERROR*` no `journalctl -b -p err` no VirtualBox e divergência de 3 horas entre o horário relatado no chamado e os registros do servidor.

**Causa**

O driver de vídeo virtual `vmwgfx` registra avisos de incompatibilidade no boot em VMs VirtualBox sem afetar serviços de rede/SSH; além disso, o servidor registra eventos em UTC (`+00:00`) enquanto os relatos locais usam `-03:00` (Brasília).

**Diagnóstico**

```bash
timedatectl status | head -n 5
journalctl -b -p err -n 15 --no-pager
systemctl --failed --no-pager
```

**Solução**

Inspecionar as linhas literais do erro e os serviços ativos para descartar impacto operacional, e somar `3` horas ao horário local (`BRT + 3h = UTC`) ao usar `--since` e `--until`.

**Aprendizado**

Contar quantos erros existem não basta: é necessário ler as mensagens literais e alinhar todos os horários ao mesmo fuso antes de montar a linha do tempo.

**Referência:** [Chamado 010](../chamados/chamado-010.md).

---

## 6. Atividades práticas

| Chamado | Cenário técnico | Documentação |
|---|---|---|
| 010 | Diagnóstico integrado de incidentes e análise de logs (`app-saipher`) | [Consultar](../chamados/chamado-010.md) |

### 6.1. Chamado 010 — Diagnóstico integrado de incidentes e análise de logs

Simulação prática executada ao final da Aula 05 no `LAB-LINUX-01`, integrando as cinco aulas da trilha: levantamento de linha de base (`hostname`, fuso UTC, RAM `available`, `df -h`, `df -i`, `ss -tlnp`), investigação de eventos injetados com `logger` via `journalctl -b -t` e `/var/log/syslog`, correção de permissão (`740` para `750`), preservação de evidência original e extração de críticos (`wc -l`), encerramento gracioso com validação de processo de teste (`SIGTERM`) e elaboração de parecer técnico em 5 blocos seguido de limpeza do diretório de laboratório.

---

## 7. Competências desenvolvidas

### Fundamentos de logs e fontes do sistema

- [x] Interpretar a anatomia de um registro de log (timestamp com fuso, hostname, `processo[PID]` e mensagem).
- [x] Classificar eventos conforme os níveis de severidade da RFC 5424 (`0` a `7`).
- [x] Diferenciar arquivos texto em `/var/log` (`rsyslog` + `logrotate`) do journal binário estruturado (`systemd-journald`).
- [x] Consultar registros de autenticação (`/var/log/auth.log`), sistema (`/var/log/syslog`) e kernel (`dmesg -T`, `/var/log/kern.log`).

### Consulta avançada com `journalctl`

- [x] Combinar filtros por unit (`-u`), identificador (`-t`), boot (`--list-boots`, `-b`, `-b -1`), prioridade (`-p`) e janela temporal (`--since` / `--until`).
- [x] Acompanhar logs em tempo real com `journalctl -f` e consultar uso de espaço com `--disk-usage`.
- [x] Converter horários locais (`-03:00`) para UTC (`+00:00`) durante buscas em logs e distinguir `ext4 journal` de `systemd-journald`.

### Diagnóstico integrado e registro técnico

- [x] Aplicar o ciclo científico de troubleshooting (observar, levantar hipótese, testar uma variável por vez, validar).
- [x] Verificar esgotamento de inodes (`df -i`) e portas TCP em escuta (`ss -tlnp`) em investigações de serviços.
- [x] Redigir parecer técnico estruturado separando horário do evento, horário da coleta, evidências literais e validações pendentes.

---

## 8. Evolução do aprendizado

### 8.1. Conhecimentos iniciais

Antes da Aula 05, os logs haviam sido explorados por arquivos de texto estáticos com `grep` na Aula 03 ([Chamado 008](../chamados/chamado-008.md)) e por unidade isolada do `systemd` (`journalctl -xeu ssh`) na Aula 04 ([Chamado 009](../chamados/chamado-009.md)).

### 8.2. Dificuldades identificadas

- Inferir ausência de `/var/log/syslog` a partir de uma saída truncada por `head -n 25`.
- Diferenciar o homônimo `ext4 journal` (transações de sistema de arquivos) do serviço `systemd-journald`.
- Lembrar de cabeça todas as flags combinadas de `journalctl` (`-b` vs. `-b -1`, `-t` vs. `-u`, `-p`) junto com a conversão para UTC.
- Separar o horário real do evento no log do horário da coleta ao redigir o parecer final e evitar concluir recuperação da aplicação sem novo teste após o ajuste.

### 8.3. Ações de desenvolvimento

- Inspeção real no `LAB-LINUX-01` das permissões do grupo `adm`, `sudo dmesg -T`, `--list-boots` e alertas de kernel.
- Adoção de uma sequência fixa de quatro perguntas para construir filtros no `journalctl` (*O quê? Qual boot? Qual janela em UTC? Qual gravidade + `--no-pager`?*).
- Triagem das 3 mensagens reais `vmwgfx` no boot da VM para distinguir ruído de hipervisor de incidentes operacionais.
- Execução integrada do [Chamado 010](../chamados/chamado-010.md), incluindo autocorreção de `-u` para `-t` e de buscas em `/var/log/syslog`.

### 8.4. Evolução observada

| Conhecimento | Evolução |
|---|---|
| Fontes de log no Ubuntu | Localização segura em `/var/log`, entendimento do grupo `adm`, `logrotate` e restrição de `dmesg` |
| Filtros no `journalctl` | Combinação consciente de `-t`/`-u`, `-b`/`-b -1`, `-p`, `--since` em UTC, `-f` e `--no-pager` |
| Triagem de evidências | Leitura literal de erros (`vmwgfx`, `AppArmor`) e separação entre fato observado e hipótese |
| Diagnóstico integrado | Verificação conjunta de `free -h` (`available`), `df -h`, `df -i`, `ss -tlnp`, `systemctl` e logs |

---

## 9. Consolidação do aprendizado

1. **Fonte certa por camada:** autenticação fica em `/var/log/auth.log` e `journalctl -u ssh`; kernel e disco em `dmesg -T` / `journalctl -k` / `/var/log/kern.log`; visão geral e tags customizadas em `/var/log/syslog` e `journalctl -t`.
2. **Quatro perguntas antes de rodar `journalctl`:** defina alvo (`-u` ou `-t` ou `-k`), boot (`-b` ou `-b -1`), janela em UTC (`--since` / `--until`) e severidade + saída limpa (`-p` + `--no-pager`).
3. **Parecer fiel ao terminal:** informe números medidos, linhas literais, o fuso horário do evento e apenas conclusões validadas após a última alteração.

---

## 10. Referências oficiais

- [RFC 5424 — The Syslog Protocol (IETF)](https://www.rfc-editor.org/rfc/rfc5424)
- [Ubuntu Server Official Documentation](https://documentation.ubuntu.com/server/)
- [`journalctl(1)` — systemd manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [`systemd-journald.service(8)` — systemd manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-journald.service.html)
- [`systemd.time(7)` — systemd manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.time.html)
- [`hier(7)` — Linux manual page](https://man7.org/linux/man-pages/man7/hier.7.html)
- [`dmesg(1)` — Linux manual page](https://man7.org/linux/man-pages/man1/dmesg.1.html)
- [`syslog(3)` — Linux manual page](https://man7.org/linux/man-pages/man3/syslog.3.html)
- [`logger(1)` — Linux manual page](https://www.man7.org/linux/man-pages/man1/logger.1.html)
- [`df(1)` — Linux manual page](https://www.man7.org/linux/man-pages/man1/df.1.html)
- [`ss(8)` — Linux manual page](https://www.man7.org/linux/man-pages/man8/ss.8.html)
- [`logrotate(8)` — Linux manual page](https://www.man7.org/linux/man-pages/man8/logrotate.8.html)
- [Google SRE — Effective Troubleshooting](https://sre.google/)

---

## 11. Observação documental

Este documento consolida a Aula 05 com base nas práticas executadas no servidor `LAB-LINUX-01` (usuário `lab_user`) e na simulação integrada do [Chamado 010](../chamados/chamado-010.md). Todas as saídas citadas (permissões do grupo `adm`, linha de `systemd-logind[931]`, evento `AppArmor DENIED`, 6 boots no `--list-boots`, alertas `drm_fb_helper_damage_work`, uso de blocos `9%` / inodes `5%`, portas `22` e `53`, `68.5M` no journal e 3 mensagens `vmwgfx`) correspondem a observações reais do laboratório, sem fabricação de resultados e sem exposição de dados privados.

---

## 12. Continuidade

Com a conclusão da Aula 05 e do Chamado 010, encerra-se o ciclo inicial de Administração de Sistemas Linux (Aulas 01 a 05), formando a base para estudos avançados em redes, monitoramento, automação e SRE.

**Planejamento desta etapa:** [Planejamento das aulas 01 a 05](planejamento-aulas-01-a-05.md).

---

## 13. Navegação

- [Página inicial](../index.md)
- [Aula anterior — Processos, serviços e pacotes](aula-04-processos-servicos-pacotes.md)
- [Chamado 010 — Diagnóstico integrado de incidentes e análise de logs](../chamados/chamado-010.md)
- [Catálogo de comandos](../comandos/catalogo-de-comandos.md)
- [Base de troubleshooting](../troubleshooting/README.md)
- [Planejamento das aulas 01 a 05](planejamento-aulas-01-a-05.md)
