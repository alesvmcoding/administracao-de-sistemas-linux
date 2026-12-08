# Administração de Sistemas Linux

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![MkDocs](https://img.shields.io/badge/MkDocs-526CFE?style=for-the-badge&logo=materialformkdocs&logoColor=white)
![Status](https://img.shields.io/badge/Projeto-Em%20desenvolvimento-blue?style=for-the-badge)

## Sobre o projeto

Este repositório reúne estudos práticos de administração de sistemas Linux, infraestrutura de TI e suporte técnico, baseados em cenários comuns do ambiente corporativo.

O projeto combina teoria, laboratório em máquina virtual, simulações de chamados técnicos, troubleshooting e documentação de procedimentos. O foco inclui investigação de problemas, controle de acesso, organização de evidências e registro técnico, não apenas memorização de comandos.

## Portal de documentação

Todo o conteúdo do projeto está organizado em um portal de documentação desenvolvido com MkDocs Material e publicado através do GitHub Pages.

**Acesse:** [Portal de Administração de Sistemas Linux](https://alesvmcoding.github.io/administracao-de-sistemas-linux/)

## Objetivos

- Desenvolver conhecimentos em administração de servidores Linux.
- Compreender a estrutura e o funcionamento do sistema operacional.
- Administrar usuários, grupos e permissões.
- Aplicar boas práticas de segurança e controle de acesso.
- Gerenciar arquivos, diretórios, processos e serviços.
- Desenvolver habilidades de troubleshooting.
- Analisar logs e identificar possíveis causas de incidentes.
- Coletar, organizar e preservar evidências técnicas.
- Documentar procedimentos e atendimentos técnicos.
- Construir uma base de conhecimento para estudos em infraestrutura, Cloud, DevOps e SRE.

## Ambiente de laboratório

As atividades rodam em máquina virtual para simular cenários de suporte sem afetar ambientes de produção.

| Recurso | Configuração |
|---|---|
| Sistema operacional | Ubuntu Server |
| Virtualização | Oracle VirtualBox |
| Hostname | `LAB-LINUX-01` |
| Usuário administrativo | `lab_user` |
| Memória RAM reconhecida | Aproximadamente 3,3 GiB |
| Armazenamento | 40 GB |
| Configuração de rede | NAT |
| Endereço IP interno | `10.0.2.15` |
| Gateway | `10.0.2.2` |
| Acesso remoto | OpenSSH |
| Porta SSH do servidor | `22` |
| Porta redirecionada no host | `2222` |
| Documentação | MkDocs Material |
| Versionamento | Git e GitHub |

### Arquitetura do laboratório

```mermaid
flowchart TD
    A["Computador Host"] --> B["Oracle VirtualBox"]
    B --> C["Ubuntu Server"]
    A -->|"SSH - Porta 2222"| C
    C --> D["Usuários e permissões"]
    C --> E["Arquivos e diretórios"]
    C --> F["Serviços e processos"]
    C --> G["Logs e evidências"]
    D --> H["Simulações de chamados"]
    E --> H
    F --> H
    G --> H
    H --> I["Documentação técnica"]
    I --> J["GitHub e MkDocs"]
```

## Metodologia de estudo

O desenvolvimento do projeto segue uma metodologia orientada à prática:

1. Estudo dos conceitos fundamentais.
2. Conhecimento dos comandos e suas aplicações.
3. Execução de atividades em laboratório.
4. Simulação de chamados técnicos.
5. Investigação e identificação de problemas.
6. Validação dos resultados.
7. Documentação dos procedimentos e aprendizados.
8. Versionamento e publicação da documentação.

## Conteúdo programático

### Aula 01 — Fundamentos Linux

- Identificação do sistema operacional.
- Estrutura de diretórios Linux.
- Identificação de recursos computacionais.
- Monitoramento básico de memória e armazenamento.
- Configuração e diagnóstico de rede.
- Testes de conectividade.
- Identificação de problemas de DNS.
- Gerenciamento básico de pacotes.
- Instalação e configuração do OpenSSH.
- Acesso remoto ao servidor.

[Consultar documentação da Aula 01](docs/aulas/aula-01-fundamentos-linux.md)

### Aula 02 — Usuários, grupos e permissões

- Administração de usuários e grupos.
- Identificação de UID e GID.
- Grupos primários e suplementares.
- Administração de privilégios.
- Permissões de leitura, escrita e execução.
- Representação numérica de permissões.
- Alteração de proprietários e grupos.
- Controle de acesso a arquivos e diretórios.
- Bloqueio e expiração de contas.
- Revogação de acessos.
- Preservação de informações durante desligamentos.

[Consultar documentação da Aula 02](docs/aulas/aula-02-usuarios-grupos-permissoes.md)

### Aula 03 — Arquivos e diretórios

- Navegação usando caminhos absolutos e relativos.
- Criação e organização de diretórios.
- Criação, cópia, movimentação e exclusão de arquivos.
- Pesquisa de arquivos com `find`.
- Pesquisa indexada com `locate` e `plocate`.
- Atualização da base de indexação.
- Visualização e manipulação de conteúdo.
- Pesquisa textual com `grep`.
- Expressões regulares estendidas.
- Pipes e redirecionamentos.
- Contagem de linhas e registros.
- Comparação de arquivos com `diff`.
- Interpretação de códigos de saída.
- Coleta e organização de evidências.
- Classificação de eventos informativos, alertas e erros.
- Análise de logs e diagnóstico preliminar.
- Elaboração de registros técnicos.

[Consultar documentação da Aula 03](docs/aulas/aula-03-arquivos-e-diretorios.md)

### Aula 04 — Processos, serviços e pacotes

- Identificação e hierarquia de processos (`PID`, `PPID` e relação pai/filho).
- Monitoramento de estados (`R`, `S`, `T`) e consumo de CPU/memória (`ps`, `top`, `htop`).
- Envio de sinais com `kill` e `pkill`, priorizando encerramento gracioso (`SIGTERM`) antes de `SIGKILL`.
- Controle de tarefas na sessão do terminal (`Ctrl+C`, `Ctrl+Z`, `jobs`, `bg`, `fg`).
- Arquitetura do `systemd` (`PID 1`) e diferença entre `daemon` e `unit`.
- Inspeção e controle de serviços (`systemctl status`, `is-active`, `is-enabled`, `is-failed`, `reload`, `restart`, `enable`, `disable`).
- Diagnóstico de falhas de serviços por unidade com `journalctl -u` e `journalctl -xeu --no-pager`.
- Gerenciamento de pacotes com `apt` (`update`, `upgrade`, `policy`, `install`, `remove`, `purge` e `autoremove`).

[Consultar documentação da Aula 04](docs/aulas/aula-04-processos-servicos-pacotes.md)

### Aula 05 — Logs e diagnóstico

- Finalidade e estrutura dos registros de log e severidades da RFC 5424 (`0` a `7`).
- Diretório `/var/log`, grupo `adm`, `rsyslog`, `logrotate`, `systemd-journald` e `dmesg`.
- Consultas combinadas com `journalctl` (`-u`, `-t`, `--list-boots`, `-b`, `-p`, `--since`, `--until`, `-f`, `-k`, `--disk-usage`).
- Conversão de fuso UTC vs. horário local e distinção do homônimo `ext4 journal`.
- Diagnóstico integrado (método SRE, `df -i`, `ss -tlnp`, mudanças recentes e parecer técnico em cinco blocos).

[Consultar documentação da Aula 05](docs/aulas/aula-05-logs-e-diagnostico.md)

### Próximas etapas

- Aprofundamento em redes, monitoramento e serviços de infraestrutura.

## Progresso dos estudos

| Aula | Conteúdo | Situação |
|---|---|---|
| 01 | Fundamentos Linux | Concluída |
| 02 | Usuários, grupos e permissões | Concluída |
| 03 | Arquivos e diretórios | Concluída |
| 04 | Processos, serviços e pacotes | Concluída |
| 05 | Logs e diagnóstico | Concluída |

## Simulações de chamados técnicos

Os chamados técnicos representam situações simuladas de atendimento, administração e investigação de problemas em servidores Linux.

Cada registro apresenta o contexto do atendimento, os procedimentos realizados, as evidências disponíveis e os resultados técnicos.

| Chamado | Cenário técnico |
|---|---|
| [001](docs/chamados/chamado-001.md) | Identificação e levantamento de informações do servidor |
| [002](docs/chamados/chamado-002.md) | Diagnóstico de conectividade e acesso remoto |
| [003](docs/chamados/chamado-003.md) | Administração de usuários e grupos |
| [004](docs/chamados/chamado-004.md) | Configuração de proprietários e permissões |
| [005](docs/chamados/chamado-005.md) | Bloqueio de contas e revogação de acessos |
| [006](docs/chamados/chamado-006.md) | Provisionamento e revogação de acesso técnico |
| [007](docs/chamados/chamado-007.md) | Investigação de permissões em arquivos e diretórios |
| [008](docs/chamados/chamado-008.md) | Coleta de evidências, análise de logs e diagnóstico de incidentes |
| [009](docs/chamados/chamado-009.md) | Diagnóstico de falha no serviço SSH após manutenção de configuração |
| [010](docs/chamados/chamado-010.md) | Diagnóstico integrado de incidentes e análise de logs |

[Consultar catálogo completo de chamados](docs/chamados/README.md)

## Projeto prático — Análise de incidentes

O Chamado 008 simula uma investigação de falhas recorrentes em um servidor de aplicação.

Durante o atendimento, foram realizadas atividades de localização de logs, preservação de evidências, classificação de eventos, geração de relatórios e diagnóstico preliminar.

### Estrutura de organização

```text
chamado-008/
├── evidencias/
│   └── sistema-original.log
└── relatorios/
    ├── alertas.txt
    ├── erros.txt
    ├── eventos-criticos.txt
    └── informativos.txt
```

A estrutura representa o padrão de organização definido para o atendimento.

### Eventos identificados

| Classificação | Quantidade |
|---|---:|
| Informativos | 5 |
| Alertas | 2 |
| Erros | 3 |
| Total de eventos | 10 |

O relatório consolidado de eventos críticos reúne os dois alertas e os três erros, preservando a ordem cronológica dos registros.

### Fluxo de investigação

```mermaid
flowchart TD
    A["Recebimento do incidente"] --> B["Localização dos logs"]
    B --> C["Coleta e preservação da evidência"]
    C --> D["Classificação dos eventos"]
    D --> E["Geração de relatórios"]
    E --> F["Validação da integridade do conteúdo"]
    F --> G["Análise das evidências"]
    G --> H["Diagnóstico preliminar"]
    H --> I{"Causa raiz confirmada?"}
    I -->|Não| J["Recomendar investigações adicionais"]
    I -->|Sim| K["Planejar tratativa"]
    J --> L["Documentar atendimento"]
    K --> L
```

A investigação identificou uma possível relação entre o espaço reduzido em disco e a falha na execução do backup.

Entretanto, as evidências disponíveis não foram suficientes para confirmar a causa raiz ou a resolução das falhas.

O atendimento foi documentado mantendo o incidente em investigação.

## Principais comandos estudados

| Categoria | Comandos |
|---|---|
| Identificação do sistema | `hostname`, `whoami`, `id`, `uptime` |
| Recursos computacionais | `free`, `df -h`, `df -i`, `top`, `htop` |
| Processos, sinais e jobs | `ps`, `top`, `htop`, `pgrep`, `kill`, `pkill`, `jobs`, `bg`, `fg` |
| Rede, portas e DNS | `ip`, `ping`, `ss`, `resolvectl`, `getent hosts` |
| Gerenciamento de pacotes | `apt`, `apt policy` |
| Serviços e logs | `systemctl`, `journalctl`, `dmesg`, `logger`, `logrotate`, `sshd -t` |
| Usuários | `adduser`, `usermod`, `userdel`, `passwd`, `chage` |
| Grupos | `groupadd`, `groups`, `gpasswd`, `getent` |
| Permissões | `chmod`, `chown`, `chgrp` |
| Navegação | `pwd`, `cd`, `ls` |
| Arquivos e diretórios | `mkdir`, `touch`, `cp`, `mv`, `rm`, `rmdir` |
| Pesquisa de arquivos | `find`, `locate`, `updatedb` |
| Visualização e edição de conteúdo | `cat`, `less`, `head`, `tail`, `nano` |
| Pesquisa textual | `grep` |
| Contagem de registros | `wc` |
| Comparação de arquivos | `diff` |
| Sessões e processos de usuários | `who`, `pgrep` |
| Ajuda e documentação | `man`, `--help` |

[Consultar catálogo de comandos](docs/comandos/catalogo-de-comandos.md)

## Base de conhecimento e troubleshooting

A base de conhecimento reúne problemas identificados durante as atividades práticas, suas possíveis causas e os procedimentos utilizados para investigação e correção.

Entre os cenários abordados nas atividades estão:

- Falhas de conectividade e resolução de nomes.
- Problemas de acesso remoto via SSH.
- Erros de autenticação.
- Permissões insuficientes.
- Configuração incorreta de proprietários e grupos.
- Problemas no uso de caminhos absolutos e relativos.
- Falhas na pesquisa de arquivos.
- Desatualização da base de indexação do `locate`.
- Erros de sintaxe em expressões regulares.
- Redirecionamento incorreto de conteúdo.
- Geração de relatórios vazios.
- Interpretação de códigos de saída.
- Falhas na inicialização de serviços no `systemd` após alteração de configuração.
- Processos suspensos (`T`) e encerramento seguro com sinais.
- Diferença entre `apt remove`, `apt purge` e limpeza explícita com `apt autoremove`.
- Uso de `-u` no lugar de `-t` no `journalctl`, fuso UTC, truncamento por `head`, `ext4 journal` e esgotamento de inodes (`df -i`).

[Consultar base de troubleshooting](docs/troubleshooting/README.md)

## Boas práticas aplicadas

- Princípio do menor privilégio.
- Uso consciente de privilégios administrativos.
- Validação de comandos antes de ações destrutivas.
- Preservação de evidências técnicas.
- Organização de arquivos e relatórios.
- Validação de resultados após alterações.
- Separação entre evidências, hipóteses e causas confirmadas.
- Documentação de procedimentos.
- Proteção de informações sensíveis.
- Versionamento da documentação.

## Estrutura do repositório

```text
administracao-de-sistemas-linux/
├── docs/
│   ├── aulas/
│   │   ├── aula-01-fundamentos-linux.md
│   │   ├── aula-02-usuarios-grupos-permissoes.md
│   │   ├── aula-03-arquivos-e-diretorios.md
│   │   ├── aula-04-processos-servicos-pacotes.md
│   │   ├── aula-05-logs-e-diagnostico.md
│   │   └── planejamento-aulas-01-a-05.md
│   ├── chamados/
│   │   ├── README.md
│   │   ├── chamado-001.md
│   │   ├── chamado-002.md
│   │   ├── chamado-003.md
│   │   ├── chamado-004.md
│   │   ├── chamado-005.md
│   │   ├── chamado-006.md
│   │   ├── chamado-007.md
│   │   ├── chamado-008.md
│   │   ├── chamado-009.md
│   │   └── chamado-010.md
│   ├── comandos/
│   │   └── catalogo-de-comandos.md
│   ├── troubleshooting/
│   │   └── README.md
│   └── index.md
├── .gitignore
├── mkdocs.yml
├── PADROES.md
├── requirements.txt
└── README.md
```

## Executando a documentação localmente

### Clonar o repositório

```bash
git clone https://github.com/alesvmcoding/administracao-de-sistemas-linux.git
cd administracao-de-sistemas-linux
```

### Instalar as dependências

```bash
python -m pip install -r requirements.txt
```

### Iniciar o servidor de documentação

```bash
python -m mkdocs serve
```

A documentação estará disponível em <http://127.0.0.1:8000>.

### Validar a documentação

```bash
python -m mkdocs build --strict
```

## Continuidade do projeto

O projeto é atualizado conforme avançam as aulas e atividades práticas. Os temas estudados servem de base para os próximos estudos em:

- Infraestrutura de TI.
- Administração de servidores.
- Monitoramento e observabilidade.
- Automação de processos.
- Cloud Computing.
- DevOps.
- Site Reliability Engineering (SRE).

## Considerações

Todas as atividades ocorrem em ambiente de laboratório, com dados e cenários simulados. Quando necessário, os ambientes são reconstruídos para manter a continuidade dos estudos; essas reconstruções funcionais não recuperam integralmente os registros históricos originais.

O projeto tem finalidade educacional e de desenvolvimento profissional.
