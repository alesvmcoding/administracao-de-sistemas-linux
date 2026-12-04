# Aula 01 — Fundamentos Linux

> Trilha de aprendizado: Administração de Sistemas Linux  
> Ambiente: Ubuntu Server (LAB-LINUX-01)  
> Metodologia: teoria, laboratório e simulação de chamados  
> Status: Concluída

## Índice

- [1. Objetivo](#1-objetivo)
- [2. Ambiente de laboratório](#2-ambiente-de-laboratório)
- [3. Identificação do ambiente](#3-identificação-do-ambiente)
- [4. Diagnóstico de rede](#4-diagnóstico-de-rede)
- [5. Gerenciamento de pacotes](#5-gerenciamento-de-pacotes)
- [6. Configuração do SSH](#6-configuração-do-ssh)
- [7. Gerenciamento de serviços](#7-gerenciamento-de-serviços)
- [8. Acesso remoto](#8-acesso-remoto)
- [9. Estrutura de diretórios](#9-estrutura-de-diretórios)
- [10. Troubleshooting](#10-troubleshooting)
- [11. Atividades práticas](#11-atividades-práticas)
- [12. Competências desenvolvidas](#12-competências-desenvolvidas)
- [13. Evolução do aprendizado](#13-evolução-do-aprendizado)
- [14. Observação documental](#14-observação-documental)
- [15. Próxima aula](#15-próxima-aula)
- [16. Navegação](#16-navegação)

---

## 1. Objetivo

Desenvolver conhecimentos fundamentais de administração de servidores Linux, utilizando um ambiente de laboratório para simular situações encontradas no cotidiano de profissionais de suporte técnico e infraestrutura.

Na prática corporativa, a primeira responsabilidade de um administrador ao conectar-se a um servidor — seja para uma manutenção planejada ou para atender um incidente crítico — é **reconhecer o terreno antes de agir**: confirmar em qual máquina está, com qual usuário, como estão memória, disco e CPU, se a rede e o DNS respondem e se o acesso remoto (SSH) está íntegro. Sem esse levantamento disciplinado, aumenta o risco de executar alterações no servidor errado ou atacar um sintoma sem entender a causa.

Esta etapa contempla:

- Identificação de ambientes Linux e leitura de informações do sistema operacional.
- Análise prática de recursos computacionais (RAM, swap, disco, carga média e processos).
- Diagnóstico progressivo de conectividade em camadas e resolução de nomes (DNS).
- Gerenciamento básico de pacotes com `apt`.
- Administração de serviços com `systemctl` e configuração de acesso remoto via OpenSSH.
- Compreensão da estrutura de diretórios Linux e raciocínio de troubleshooting.

## 2. Ambiente de laboratório

Para aplicação dos conhecimentos, foi utilizado um servidor
Linux virtualizado, permitindo a execução de procedimentos
administrativos e testes em um ambiente controlado.

| Recurso | Configuração |
|---|---|
| Virtualização | VirtualBox |
| Sistema operacional | Ubuntu Server |
| Hostname | LAB-LINUX-01 |
| Usuário administrativo | lab_user |
| Processadores virtuais | 2 vCPUs |
| Memória alocada | 4 GB |
| Memória identificada | Aproximadamente 3,3 GiB |
| Disco virtual | 40 GB |
| Interface de rede | enp0s3 |
| Endereço IP | 10.0.2.15 |
| Gateway | 10.0.2.2 |
| Modo de rede | NAT |
| Serviço remoto | OpenSSH |
| Porta SSH | TCP 22 |
| Porta redirecionada | TCP 2222 |

## 3. Identificação do ambiente

### 3.1. Comandos estudados

| Comando | Finalidade |
|---|---|
| `hostname` | Identificar o nome do servidor |
| `whoami` | Identificar o usuário conectado |
| `id` | Consultar UID, GID e grupos |
| `cat /etc/os-release` | Identificar a distribuição Linux |
| `uptime` | Consultar tempo de atividade e carga média |
| `free -h` | Consultar utilização de memória |
| `df -h /` | Consultar utilização do sistema de arquivos raiz |
| `top` | Monitorar processos e recursos em tempo real |

### 3.2. Identificação do sistema

```bash
hostname
whoami
id
cat /etc/os-release
```

Esses comandos permitem realizar o levantamento inicial das características do ambiente antes de iniciar qualquer atividade administrativa ou investigação técnica.

**Como interpretar o que observar em cada saída:**

| Comando | O que observar na saída | Por que isso importa antes de agir |
|---|---|---|
| `hostname` | Nome lógico do servidor (ex.: `LAB-LINUX-01`) | Evita o erro grave de aplicar comandos no servidor errado quando há múltiplas abas SSH abertas |
| `whoami` | Nome do usuário da sessão atual (ex.: `lab_user`) | Confirma se você está como usuário comum ou como `root` antes de rodar operações sensíveis |
| `id` | `uid`, `gid` e lista `groups` (incluindo `sudo`, quando houver) | Mostra exatamente quais permissões de grupo e delegações administrativas a conta possui |
| `cat /etc/os-release` | Campos `NAME`, `VERSION_ID` e `PRETTY_NAME` | Identifica a distribuição e a versão (ex.: Ubuntu Server), definindo o gerenciador de pacotes (`apt`) e o comportamento padrão dos serviços |

### 3.3. Análise de recursos

```bash
free -h
df -h /
uptime
top
```

**Para que serve cada comando e como ler seus indicadores:**

| Comando | O que analisa | O que observar na saída | Sinal de alerta operacional |
|---|---|---|---|
| `free -h` | Memória RAM e `swap` em formato legível (`-h`) | Principalmente `available` (disponível real) e `swap used` | `available` muito baixo acompanhado de crescimento contínuo na `swap` |
| `df -h /` | Ocupação do sistema de arquivos raiz (`/`) | Colunas `Size`, `Used`, `Avail`, `Use%` e `Mounted on` | `Use%` próximo de `90%–100%` (disco cheio impede gravação de logs, travando serviços e logins) |
| `uptime` | Tempo ligado, usuários logados e `load average` (últimos 1, 5 e 15 minutos) | Comparar os três números do `load average` com a quantidade de vCPUs (no `LAB-LINUX-01`, `2` vCPUs) | Carga sustentada acima do número de núcleos indica fila de processos aguardando CPU ou E/S |
| `top` | Processos e consumo em tempo real | Cabeçalho de CPU/memória e processos no topo da lista (`%CPU`, `%MEM`, `COMMAND`) | Um único processo consumindo CPU ou memória de forma anormal e contínua |

### 3.4. Interpretação da memória RAM

| Indicador | Descrição |
|---|---|
| total | Memória total identificada pelo sistema |
| used | Memória utilizada conforme contabilização do sistema |
| free | Memória atualmente não utilizada |
| available | Estimativa de memória disponível para aplicações sem recorrer à swap |
| swap | Espaço utilizado como extensão da memória |

Uma quantidade reduzida de memória livre não significa
necessariamente que o servidor está com falta de memória.

A análise deve considerar principalmente o campo available,
a utilização de swap e o comportamento dos processos.

## 4. Diagnóstico de rede

### 4.1. Comandos estudados

| Comando | Finalidade |
|---|---|
| `ip addr` | Consultar interfaces e endereços IP |
| `ip -br addr` | Consultar interfaces de forma resumida |
| `ip route` | Consultar tabela de roteamento |
| `ping` | Realizar testes de conectividade |
| `resolvectl status` / `resolvectl query` | Consultar servidores DNS ativos e testar resolução de nomes *(referência complementar no Ubuntu)* |
| `getent hosts` | Testar resolução de nomes pelo sistema (`/etc/hosts` e DNS) sem depender de ICMP *(referência complementar)* |

### 4.2. Identificação das configurações de rede

```bash
ip -br addr
ip route
```

**Como interpretar as saídas:**

- Em `ip -br addr`, observar três colunas: **nome da interface** (`lo` para loopback, `enp0s3` para rede), **estado operacional** (`UP` indica interface ativa; `DOWN` indica desativada) e **endereço IP/máscara** (ex.: `10.0.2.15/24`). Se a interface estiver `DOWN` ou sem endereço IPv4, nenhum teste externo funcionará.
- Em `ip route`, procurar a linha iniciada por `default via <IP> dev <interface>` (no laboratório, `default via 10.0.2.2 dev enp0s3`). Ela informa qual é o **gateway padrão** — a porta de saída do servidor para alcançar redes externas. Sem rota padrão, o servidor só fala com a própria rede local.

### 4.3. Testes de conectividade

```bash
ping -c 4 127.0.0.1
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
ping -c 4 google.com
```

*(A opção `-c 4` limita o teste a 4 pacotes; sem ela, o `ping` no Linux executa indefinidamente até ser interrompido com `Ctrl+C`.)*

| Destino | Camada testada | O que significa se **falhar** |
|---|---|---|
| `127.0.0.1` | Comunicação local (loopback) | Falha na pilha de rede local do próprio sistema operacional |
| `10.0.2.2` | Comunicação com o gateway | Problema na interface local, cabo/rede virtual, IP/máscara incorretos ou bloqueio local |
| `8.8.8.8` | Conectividade externa por IP | Falha de rota padrão, saída NAT/roteador, link de internet ou bloqueio de ICMP |
| `google.com` | Resolução de nomes (DNS) + saída | Se o IP externo respondeu mas o domínio falhou, o foco imediato é o **DNS** |

### 4.4. Como pensar a sequência de diagnóstico de rede

A lógica do troubleshooting de rede é **partir sempre de dentro para fora** (do próprio servidor até a internet), eliminando uma camada por vez para não perder tempo investigando o ponto errado:

1. Identificar a interface de rede e confirmar estado `UP` (`ip -br addr`).
2. Confirmar se há endereço IP atribuído.
3. Confirmar a existência da rota padrão / gateway (`ip route`).
4. Testar o loopback (`127.0.0.1`) — valida a pilha TCP/IP local.
5. Testar o gateway (`10.0.2.2`) — valida a saída para a rede local/NAT.
6. Testar um endereço IP externo (`8.8.8.8`) — valida roteamento e acesso externo sem depender de DNS.
7. Testar um nome de domínio (`google.com` e `resolvectl query` / `getent hosts`) — valida resolução de nomes (DNS).

### 4.5. Diagnóstico e tratativa de possíveis problemas de DNS

Quando a comunicação com um endereço IP externo funciona (`ping -c 4 8.8.8.8`), mas a resolução de nomes apresenta falha (`ping -c 4 google.com`), o DNS deve ser investigado de forma estruturada.

A ausência de resposta ao `ping`, isoladamente, não comprova indisponibilidade, pois o protocolo ICMP pode estar bloqueado. Por isso, a continuidade da análise verifica os servidores DNS configurados, o serviço resolvedor local e a resolução direta de nomes sem depender de ICMP *(procedimento técnico de referência complementar)*:

```bash
# 1. Conferir a configuração de resolução apontada pelo sistema
cat /etc/resolv.conf

# 2. Consultar os servidores DNS ativos por interface no Ubuntu Server
resolvectl status

# 3. Testar a resolução de nomes diretamente, sem depender de ICMP
resolvectl query google.com
getent hosts google.com

# 4. Verificar o estado e os logs do serviço resolvedor local
systemctl status systemd-resolved
journalctl -u systemd-resolved -n 15 --no-pager
```

**Como interpretar e agir conforme a causa identificada:**

| Achado no diagnóstico | Ação corretiva de referência |
|---|---|
| `systemd-resolved` parado (`inactive`) ou em falha (`failed`) | Ler os logs com `journalctl -u systemd-resolved -n 15 --no-pager`, corrigir eventual erro apontado e restabelecer com `sudo systemctl restart systemd-resolved` |
| `resolvectl status` não exibe nenhum servidor DNS na interface (`enp0s3`) | Conferir a conectividade/configuração de rede do ambiente (no laboratório, a interface NAT do VirtualBox e a rede do host) e inspecionar em leitura os arquivos em `/etc/netplan/` com `ls -l /etc/netplan/` e `cat` antes de planejar ajuste de rede |
| `resolvectl query google.com` resolve o IP, mas `ping google.com` falha | O DNS está funcional; o bloqueio é no tráfego ICMP (firewall ou política de rede), não na resolução de nomes |

**Validação pós-tratativa:**

```bash
resolvectl status
getent hosts google.com
ping -c 4 google.com
```

## 5. Gerenciamento de pacotes

O gerenciamento de pacotes foi estudado utilizando o APT,
disponível em distribuições baseadas no Debian, como o Ubuntu.

### 5.1. Comandos estudados

| Comando | Finalidade |
|---|---|
| `sudo apt update` | Atualizar índices dos repositórios |
| `sudo apt upgrade` | Atualizar pacotes instalados |
| `sudo apt install pacote` | Instalar um pacote |
| `apt list --upgradable` | Listar atualizações disponíveis |
| `sudo apt upgrade --simulate` | Simular uma atualização |

### 5.2. Atualização dos índices

```bash
sudo apt update
```

Atualiza as informações dos pacotes disponíveis nos
repositórios configurados.

Esse procedimento não atualiza automaticamente os
pacotes instalados.

### 5.3. Atualização de pacotes

```bash
sudo apt upgrade
```

Realiza a atualização dos pacotes instalados, conforme
as atualizações disponíveis e as dependências aplicáveis.

### 5.4. Instalação de pacotes

```bash
sudo apt install openssh-server
```

### 5.5. Análise antes de atualizar

```bash
apt list --upgradable
sudo apt upgrade --simulate
```

### 5.6. Boas práticas

- Avaliar dependências.
- Verificar compatibilidade com aplicações.
- Analisar possíveis impactos operacionais.
- Respeitar janelas de manutenção.
- Evitar atualizações indiscriminadas em produção.
- Considerar que uma simulação não garante a
  compatibilidade das aplicações.

## 6. Configuração do SSH

O SSH permite realizar a administração remota de
servidores Linux por meio de uma conexão criptografada.

### 6.1. Instalação

```bash
sudo apt update
sudo apt install openssh-server -y
```

### 6.2. Inicialização do serviço

```bash
sudo systemctl start ssh
```

### 6.3. Inicialização automática

```bash
sudo systemctl enable ssh
```

### 6.4. Inicialização e habilitação simultâneas

```bash
sudo systemctl enable --now ssh
```

### 6.5. Validação

```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
sudo ss -tlnp
```

**Como interpretar `sudo ss -tlnp`:**

- `-t`: mostra somente conexões/portas TCP.
- `-l`: lista apenas portas em estado de escuta (`LISTEN`), ou seja, serviços aguardando conexões.
- `-n`: exibe números de porta (`22`) em vez de traduzir para nomes, agilizando a leitura.
- `-p`: mostra o processo e o `PID` dono da porta (exige `sudo` para exibir processos de outros usuários, como o `sshd`).

Ao ver o endereço `0.0.0.0:22` (ou `[::]:22`) em estado `LISTEN` associado ao `sshd`, confirma-se que o servidor está efetivamente pronto para aceitar conexões SSH na rede.

Durante o laboratório, o serviço SSH foi instalado, iniciado e habilitado para inicialização automática.

## 7. Gerenciamento de serviços

O systemctl permite consultar e administrar serviços
gerenciados pelo systemd.

### 7.1. Comandos estudados

| Comando | Finalidade |
|---|---|
| `systemctl status ssh` | Consultar estado detalhado |
| `sudo systemctl start ssh` | Iniciar serviço |
| `sudo systemctl stop ssh` | Parar serviço |
| `sudo systemctl restart ssh` | Reiniciar serviço |
| `sudo systemctl enable ssh` | Habilitar inicialização automática |
| `sudo systemctl disable ssh` | Desabilitar inicialização automática |
| `systemctl is-active ssh` | Verificar se o serviço está ativo |
| `systemctl is-enabled ssh` | Verificar inicialização automática |
| `sudo ss -tlnp` | Consultar portas TCP em escuta |

### 7.2. Estados dos serviços

| Estado | Descrição |
|---|---|
| active | Serviço ativo |
| inactive | Serviço inativo |
| enabled | Inicialização automática habilitada |
| disabled | Inicialização automática desabilitada |
| failed | Serviço apresentou falha |

### 7.3. Conceito consolidado

O estado atual de um serviço e sua configuração de
inicialização automática são informações independentes.

Um serviço pode estar ativo sem estar habilitado
para iniciar automaticamente com o sistema.

## 8. Acesso remoto

Para permitir o acesso ao servidor virtualizado pelo
computador Windows, foi configurado o redirecionamento
de portas no VirtualBox.

### 8.1. Configuração NAT

| Parâmetro | Configuração |
|---|---|
| Protocolo | TCP |
| IP do host | 127.0.0.1 |
| Porta do host | 2222 |
| Porta do convidado | 22 |

### 8.2. Estrutura da comunicação

```mermaid
flowchart LR
    A["Windows / PowerShell"]
    B["VirtualBox NAT - Porta 2222"]
    C["Ubuntu Server - Porta 22"]
    D["OpenSSH"]

    A --> B
    B --> C
    C --> D
```

### 8.3. Conexão pelo PowerShell

```powershell
ssh -p 2222 lab_user@127.0.0.1
```

### 8.4. Resultado do laboratório

O acesso remoto foi estabelecido, permitindo administrar
o servidor Linux diretamente pelo terminal do Windows,
sem depender da interface do VirtualBox.

## 9. Estrutura de diretórios

Durante esta etapa, foram estudados os principais
diretórios do sistema de arquivos Linux.

| Diretório | Finalidade |
|---|---|
| `/` | Raiz do sistema de arquivos |
| `/home` | Diretórios pessoais dos usuários |
| `/root` | Diretório pessoal do usuário root |
| `/etc` | Arquivos de configuração |
| `/var/log` | Logs do sistema e aplicações |
| `/tmp` | Arquivos temporários |
| `/usr` | Programas e recursos do sistema |
| `/opt` | Aplicações e recursos adicionais |

O conhecimento dessa estrutura acelera drasticamente a resposta a incidentes: quando um serviço apresenta erro de comportamento, o administrador vai direto a `/etc` (configurações) e `/var/log` (registros); quando uma aplicação de terceiros precisa de manutenção, verifica `/opt`; quando há suspeita de disco cheio por arquivos temporários ou logs, avalia `/tmp` e `/var/log`.

### 9.1. Como pensar como administrador Linux na Aula 01

Ao encerrar esta etapa, o modelo mental consolidado para qualquer atendimento inicial segue quatro perguntas em ordem:

1. **Onde estou e quem sou?** (`hostname`, `whoami`, `id`, `cat /etc/os-release`) — garante contexto antes de mexer no sistema.
2. **O servidor tem recursos saudáveis?** (`free -h`, `df -h /`, `uptime`, `top`) — verifica se falta RAM (`available`), disco (`Use%`) ou CPU antes de culpar a aplicação.
3. **A comunicação de rede e DNS está íntegra?** (`ip -br addr`, `ip route`, `ping` progressivo, `resolvectl status`/`query`, `getent hosts`) — isola exatamente em qual camada a comunicação para.
4. **O serviço está ativo, habilitado e escutando na porta certa?** (`systemctl status`/`is-active`/`is-enabled`, `sudo ss -tlnp`) — separa falhas internas do serviço de falhas de rede/NAT.

## 10. Troubleshooting

Esta seção documenta dificuldades encontradas durante
o aprendizado e os conhecimentos adquiridos a partir
da investigação e resolução dos problemas.

### 10.1. Comando cat aparentemente travado

**Sintoma**

O terminal permaneceu aguardando uma ação após a
execução do comando `cat`.

**Causa**

O comando foi executado sem informar um arquivo,
fazendo com que aguardasse dados pela entrada padrão.

**Solução**

Utilizar `Ctrl+C` ou `Ctrl+D` para encerrar a operação.

**Aprendizado**

Compreensão do funcionamento básico da entrada padrão
e da necessidade de interpretar o comportamento dos
comandos antes de considerar uma falha no sistema.

### 10.2. Sintaxe incorreta do systemctl

**Sintoma**

Falha ao consultar o estado do serviço SSH.

**Comando incorreto**

```bash
systemctl ssh status
```

**Comando correto**

```bash
systemctl status ssh
```

**Aprendizado**

Compreensão da estrutura dos comandos systemctl:

```text
systemctl ACAO SERVICO
```

### 10.3. Dificuldade de acesso remoto

**Sintoma**

Dificuldade inicial para estabelecer uma conexão SSH
com o servidor virtualizado.

**Pontos analisados**

- Instalação do OpenSSH.
- Estado do serviço.
- Porta TCP utilizada.
- Configuração de rede da máquina virtual.
- Redirecionamento de portas.
- Porta informada no cliente SSH.

**Solução**

Aplicar a ação correspondente à causa identificada no diagnóstico:

| Causa identificada | Ação corretiva de referência |
|---|---|
| Pacote `openssh-server` ausente (`apt policy openssh-server`) | `sudo apt update` e `sudo apt install openssh-server -y` |
| Serviço inativo ou desabilitado no boot | `sudo systemctl enable --now ssh` |
| Serviço em falha (`failed`) | Ler `journalctl -xeu ssh --no-pager` antes de reiniciar; validar sintaxe com `sudo sshd -t` e reiniciar com `sudo systemctl restart ssh` |
| Porta TCP `22` ausente em `sudo ss -tlnp` | Verificar status e logs do `ssh.service` para confirmar se o daemon `sshd` subiu corretamente |
| Serviço ativo no Linux, mas conexão recusada no host | Conferir a regra NAT no VirtualBox (`127.0.0.1:2222` → porta convidado `22`) e a opção `-p 2222` no comando `ssh` |

**Validação:** confirmar `systemctl is-active ssh` (`active`), `systemctl is-enabled ssh` (`enabled`), `sudo ss -tlnp` (TCP `22`) e nova conexão remota via `ssh -p 2222 lab_user@127.0.0.1`.

**Aprendizado**

Compreensão da relação entre serviços, portas de rede,
virtualização e acesso remoto.

### 10.4. Falha na resolução de nomes (DNS)

**Sintoma**

O servidor alcança endereços IP externos (`ping -c 4 8.8.8.8`), mas falha ao acessar destinos por nome de domínio (`ping -c 4 google.com`).

**Diagnóstico**

```bash
cat /etc/resolv.conf
resolvectl status
resolvectl query google.com
getent hosts google.com
systemctl status systemd-resolved
journalctl -u systemd-resolved -n 15 --no-pager
```

**Solução / Orientação técnica**

- Se o serviço `systemd-resolved` estiver inativo ou com falha, verificar os logs e restabelecer com `sudo systemctl restart systemd-resolved` (e `sudo systemctl enable systemd-resolved` se desabilitado).
- Se não houver servidor DNS listado para a interface (`enp0s3`), verificar a entrega de rede/NAT no VirtualBox e no host e consultar a configuração de rede em `/etc/netplan/` antes de aplicar correções autorizadas.
- Validar a recuperação com `resolvectl query google.com`, `getent hosts google.com` e `ping -c 4 google.com`.

**Aprendizado**

Identificar que a falha é de DNS é apenas a primeira etapa: é necessário verificar o serviço resolvedor (`systemd-resolved`), os servidores DNS ativos na interface (`resolvectl status`) e validar a resolução de nomes sem depender apenas do protocolo ICMP.

**Referência:** [Chamado 002](../chamados/chamado-002.md#103-falha-na-resolução-de-nomes-dns).

## 11. Atividades práticas

Os conhecimentos desta aula foram associados a cenários
de atendimento técnico, simulando atividades de suporte
e administração de infraestrutura.

| Chamado | Descrição | Documentação |
|---|---|---|
| 001 | Identificação e diagnóstico de servidor Linux | [Consultar](../chamados/chamado-001.md) |
| 002 | Diagnóstico de conectividade e SSH | [Consultar](../chamados/chamado-002.md) |

### 11.1. Chamado 001

Cenário relacionado ao levantamento de informações
de um servidor Linux.

Conhecimentos relacionados:

- Identificação do sistema operacional.
- Identificação do servidor.
- Análise de memória.
- Análise de armazenamento.
- Monitoramento de processos.
- Levantamento de configurações de rede.

### 11.2. Chamado 002

Cenário relacionado ao diagnóstico de conectividade
e à administração de acesso remoto.

Conhecimentos relacionados:

- Diagnóstico de redes.
- Endereçamento IP.
- Gateway e DNS.
- Instalação do OpenSSH.
- Gerenciamento de serviços.
- Redirecionamento de portas.

## 12. Competências desenvolvidas

- [x] Identificação de servidores Linux.
- [x] Consulta de informações do sistema operacional.
- [x] Análise básica de memória RAM.
- [x] Análise de armazenamento.
- [x] Monitoramento básico de processos.
- [x] Identificação de interfaces de rede.
- [x] Diagnóstico de conectividade.
- [x] Identificação de problemas de resolução DNS.
- [x] Gerenciamento básico de pacotes.
- [x] Administração de serviços com `systemctl`.
- [x] Instalação e configuração do OpenSSH.
- [x] Configuração de redirecionamento NAT.
- [x] Administração remota pelo terminal.
- [x] Troubleshooting básico de infraestrutura.
- [x] Documentação de procedimentos técnicos.

As competências acima representam os conteúdos
estudados e praticados nesta etapa da trilha,
não uma certificação profissional.

## 13. Evolução do aprendizado

### 13.1. Conhecimentos iniciais

O início da trilha foi direcionado à familiarização
com o terminal Linux, identificação do ambiente e
execução de comandos administrativos fundamentais.

### 13.2. Dificuldades identificadas

- Interpretação dos indicadores de memória.
- Identificação de processos em execução.
- Diferenciação entre serviços ativos e habilitados.
- Compreensão dos comandos `apt update` e `apt upgrade`.
- Sintaxe dos comandos administrativos.
- Configuração do acesso remoto em ambiente virtualizado.

### 13.3. Ações de desenvolvimento

- Revisão dos conceitos fundamentais.
- Repetição dos procedimentos em laboratório.
- Simulação de situações de suporte técnico.
- Investigação de erros durante a execução.
- Correção de comandos e procedimentos.
- Consolidação dos conhecimentos por meio de
  exercícios teóricos e práticos.

### 13.4. Evolução observada

| Conhecimento | Evolução |
|---|---|
| Identificação do ambiente | Utilização dos comandos fundamentais de identificação |
| Memória RAM | Compreensão da diferença entre `free` e `available` |
| Armazenamento | Identificação da utilização do sistema de arquivos |
| Processos | Consulta de processos e consumo de recursos |
| Redes | Aplicação de uma sequência lógica de diagnóstico |
| DNS | Identificação de possíveis falhas de resolução |
| Pacotes | Diferenciação entre atualização de índices e pacotes |
| Serviços | Compreensão dos estados e da inicialização automática |
| SSH | Configuração e utilização de acesso remoto |
| Troubleshooting | Investigação de erros de sintaxe e configuração |

### 13.5. Resultado do aprendizado

Ao concluir esta etapa, foi possível consolidar os
conhecimentos fundamentais de administração Linux
e desenvolver maior autonomia na identificação
de ambientes e execução de procedimentos básicos.

A evolução foi acompanhada por revisões, exercícios
e atividades práticas, permitindo identificar
dificuldades e trabalhar continuamente na sua correção.

## 14. Observação documental

Os chamados 001 e 002 foram reconstruídos
retrospectivamente com base nos conteúdos estudados
e nas informações disponíveis do laboratório.

Os documentos representam cenários técnicos de
referência, não transcrições integrais dos
atendimentos originais.

## 15. Próxima aula

Com a conclusão dos fundamentos Linux, a próxima
etapa é direcionada à administração de usuários,
grupos, proprietários e permissões.

Esses conhecimentos serão utilizados como base
para as próximas atividades de administração
de servidores.

**Próxima aula:** [Aula 02 — Usuários, grupos e permissões](aula-02-usuarios-grupos-permissoes.md)

---

## 16. Navegação

- [Página inicial](../index.md)
- [Chamado 001](../chamados/chamado-001.md)
- [Chamado 002](../chamados/chamado-002.md)
- [Próxima aula — Usuários, grupos e permissões](aula-02-usuarios-grupos-permissoes.md)
