# Administração de Sistemas Linux

![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-yellow)
![Linux](https://img.shields.io/badge/Sistema-Ubuntu%20Server-E95420)
![VirtualBox](https://img.shields.io/badge/Virtualização-VirtualBox-183A61)
![Documentação](https://img.shields.io/badge/Documentação-PT--BR-green)

## Sobre o projeto

Este projeto consiste em um laboratório prático de administração de sistemas Linux, desenvolvido com o objetivo de consolidar conhecimentos em infraestrutura de TI, administração de servidores, segurança, automação e resolução de problemas técnicos.

A iniciativa surgiu da necessidade de aprofundar meus conhecimentos em Linux, complementando minha experiência profissional em suporte técnico, administração de sistemas e operações de TI.

O laboratório busca reproduzir situações encontradas em ambientes corporativos, permitindo desenvolver habilidades técnicas por meio de atividades práticas, simulações de incidentes e requisições de serviço.

Mais do que reunir comandos e conteúdos teóricos, este repositório documenta minha evolução técnica, meu raciocínio durante a resolução de problemas e as competências adquiridas ao longo dos estudos.

## Índice

- [Objetivos](#objetivos)
- [Ambiente de laboratório](#ambiente-de-laboratório)
- [Metodologia de estudo](#metodologia-de-estudo)
- [Trilha de aprendizado](#trilha-de-aprendizado)
- [Aulas](#aulas)
- [Laboratórios e chamados técnicos](#laboratórios-e-chamados-técnicos)
- [Base de conhecimento](#base-de-conhecimento)
- [Evolução técnica](#evolução-técnica)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Projeto prático final](#projeto-prático-final--servidor-linux-do-zero)
- [Integridade documental](#integridade-documental)
- [Perspectivas de evolução](#perspectivas-de-evolução)
- [Referências](#referências)
- [Autor](#autor)

## Objetivos

- Desenvolver autonomia na administração de servidores Linux.
- Compreender o funcionamento do sistema operacional.
- Administrar usuários, grupos e permissões.
- Configurar e gerenciar serviços.
- Diagnosticar problemas de infraestrutura e conectividade.
- Analisar logs e identificar causas de incidentes.
- Automatizar atividades administrativas.
- Aplicar boas práticas de segurança.
- Desenvolver documentação técnica.
- Consolidar uma base para futura especialização em Cloud, DevOps e SRE.

## Ambiente de laboratório

As atividades são realizadas em um ambiente virtualizado, permitindo simular cenários técnicos de maneira controlada e independente de ambientes de produção.

| Componente | Configuração |
|---|---|
| Sistema operacional | Ubuntu Server |
| Virtualização | Oracle VirtualBox |
| Hostname | LAB-LINUX-01 |
| Processadores virtuais | 2 vCPUs |
| Memória RAM alocada | 4 GB |
| Memória RAM identificada | Aproximadamente 3,3 GiB |
| Armazenamento | 40 GB |
| Interface de rede | enp0s3 |
| Modo de rede | NAT |
| Endereço IP | 10.0.2.15 |
| Gateway | 10.0.2.2 |
| Acesso remoto | OpenSSH |
| Porta SSH do servidor | 22 |
| Porta redirecionada no host | 2222 |

### Arquitetura do ambiente

```mermaid
flowchart TD
    A["Computador Host"]
    B["Cliente SSH / Terminal"]
    C["VirtualBox - Rede NAT"]
    D["Ubuntu Server - LAB-LINUX-01"]
    E["Usuários e grupos"]
    F["Serviços e processos"]
    G["Arquivos e permissões"]
    H["Rede e conectividade"]

    A --> B
    B -->|SSH - Porta 2222| C
    C -->|Porta 22| D
    D --> E
    D --> F
    D --> G
    D --> H
```

## Metodologia de estudo

O aprendizado é estruturado de maneira progressiva, combinando fundamentos teóricos com atividades práticas.

Cada etapa de estudo contempla:

1. Apresentação dos conceitos técnicos.
2. Demonstração dos comandos e ferramentas.
3. Execução de atividades no laboratório.
4. Simulação de chamados técnicos.
5. Investigação e resolução dos problemas apresentados.
6. Validação dos resultados.
7. Revisão e aprimoramento dos procedimentos.
8. Documentação dos conhecimentos adquiridos.

Os chamados simulados buscam desenvolver não apenas o conhecimento dos comandos, mas também a capacidade de interpretar sintomas, formular hipóteses, identificar causas e aplicar soluções adequadas.

### Fluxo de atendimento dos chamados

```mermaid
flowchart TD
    A["Recebimento do chamado"]
    B["Análise da solicitação"]
    C["Levantamento de informações"]
    D["Diagnóstico técnico"]
    E["Aplicação da solução"]
    F{"Problema resolvido?"}
    G["Validação dos resultados"]
    H["Documentação técnica"]
    I["Encerramento do chamado"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|Não| D
    F -->|Sim| G
    G --> H
    H --> I
```

## Trilha de aprendizado

### Fundamentos Linux

- [x] Fundamentos do Linux e terminal
- [x] Comandos básicos do sistema operacional
- [x] Identificação de servidores
- [x] Análise básica de recursos computacionais
- [x] Diagnóstico inicial de infraestrutura
- [x] Configuração de acesso remoto via SSH
- [x] Fundamentos de gerenciamento de pacotes
- [x] Fundamentos de gerenciamento de serviços

### Administração de sistemas

- [x] Administração de usuários e grupos
- [x] Gerenciamento de proprietários e permissões
- [x] Controle e revogação de acessos
- [ ] Gerenciamento de arquivos e diretórios
- [ ] Administração de processos e sinais
- [ ] Gerenciamento avançado de serviços com systemd
- [ ] Administração de pacotes e dependências
- [ ] Análise de logs com journald

### Automação

- [ ] Fundamentos de Bash Script
- [ ] Automação de tarefas administrativas
- [ ] Agendamento de tarefas com Cron

### Armazenamento

- [ ] Administração de discos
- [ ] Gerenciamento de partições
- [ ] Sistemas de arquivos
- [ ] Montagem de dispositivos
- [ ] Gerenciamento de volumes com LVM

### Segurança

- [ ] Segurança de servidores Linux
- [ ] Configuração de firewall
- [ ] Hardening de servidores
- [ ] Boas práticas de autenticação

### Projeto integrador

- [ ] Projeto final de administração Linux
- [ ] Documentação completa da infraestrutura
- [ ] Simulação de incidentes integrados

A trilha será atualizada conforme a evolução dos estudos.

## Aulas

| Aula | Conteúdo | Status |
|---|---|---|
| 01 | [Fundamentos do Linux](docs/aulas/aula-01-fundamentos-linux.md) | Concluída |
| 02 | [Usuários, grupos e permissões](docs/aulas/aula-02-usuarios-grupos-permissoes.md) | Concluída |
| 03 a 05 | [Planejamento das próximas aulas](docs/aulas/planejamento-aulas-03-a-05.md) | Planejadas |

Cada aula possui documentação própria, contemplando os conceitos estudados, comandos utilizados, atividades práticas, dificuldades encontradas e conhecimentos adquiridos.

## Laboratórios e chamados técnicos

Os chamados técnicos representam cenários simulados de atendimento e administração de infraestrutura Linux.

O objetivo é aproximar o aprendizado das atividades realizadas no cotidiano de profissionais de suporte técnico e administração de sistemas.

| Chamado | Descrição | Aula | Documentação |
|---|---|---|---|
| [001](docs/chamados/chamado-001.md) | Identificação e diagnóstico de servidor Linux | 01 | Reconstruído |
| [002](docs/chamados/chamado-002.md) | Diagnóstico de conectividade e SSH | 01 | Reconstruído |
| [003](docs/chamados/chamado-003.md) | Provisionamento de usuários e grupos | 02 | Parcialmente recuperado |
| [004](docs/chamados/chamado-004.md) | Configuração de proprietários e permissões | 02 | Reconstruído |
| [005](docs/chamados/chamado-005.md) | Revogação de acessos de usuário | 02 | Reconstruído |
| [006](docs/chamados/chamado-006.md) | Provisionamento de ambiente de suporte | 02 | Parcialmente recuperado |
| [007](docs/chamados/chamado-007.md) | Validação de permissões e revogação de acessos | 02 | Parcialmente recuperado |

### Estrutura da documentação dos chamados

Os chamados são organizados considerando, quando disponíveis, as seguintes informações:

- Contexto da solicitação.
- Descrição do problema.
- Requisitos técnicos.
- Levantamento de informações.
- Diagnóstico realizado.
- Comandos utilizados.
- Dificuldades encontradas.
- Soluções aplicadas.
- Evidências técnicas.
- Validação dos resultados.
- Conhecimentos adquiridos.

[Consultar documentação dos chamados](docs/chamados/README.md)

## Base de conhecimento

Além das aulas e atividades práticas, o projeto mantém uma base de conhecimento para consulta e revisão dos conteúdos estudados.

| Material | Descrição |
|---|---|
| [Catálogo de comandos](docs/comandos/catalogo-de-comandos.md) | Comandos Linux e suas aplicações |
| [Troubleshooting](docs/troubleshooting/README.md) | Procedimentos de diagnóstico e resolução de problemas |

A base de conhecimento será ampliada conforme novos comandos, procedimentos e soluções forem utilizados durante os laboratórios.

## Evolução técnica

Esta seção apresenta os conhecimentos desenvolvidos ao longo do projeto e sua aplicação prática.

| Área | Conhecimentos desenvolvidos |
|---|---|
| Fundamentos Linux | Identificação do sistema operacional, navegação e utilização do terminal |
| Infraestrutura | Análise de memória, armazenamento e recursos computacionais |
| Redes | Identificação de interfaces, endereçamento IP, gateway e diagnóstico de conectividade |
| Acesso remoto | Instalação e configuração do OpenSSH e redirecionamento de portas |
| Serviços | Consulta, inicialização e configuração básica de serviços com systemctl |
| Pacotes | Atualização de índices, instalação de pacotes e fundamentos do APT |
| Usuários | Criação, identificação e administração de contas |
| Grupos | Administração de grupos principais e suplementares |
| Permissões | Configuração e interpretação de permissões de arquivos e diretórios |
| Segurança | Bloqueio de senhas, expiração de contas e revogação de acessos |
| Troubleshooting | Investigação de erros de autenticação, permissões e configuração |
| Documentação | Registro de procedimentos, soluções e evidências técnicas |

### Dificuldades e aprendizados

Durante as atividades práticas, foram identificadas situações que contribuíram para o aprofundamento dos conhecimentos.

| Dificuldade encontrada | Aprendizado adquirido |
|---|---|
| Interpretação da memória RAM | Diferenciação entre memória livre e disponível |
| Configuração de acesso remoto | Compreensão da relação entre SSH, portas e rede NAT |
| Gerenciamento de serviços | Diferenciação entre serviços ativos e habilitados |
| Administração de grupos | Compreensão dos parâmetros -g, -G e -aG |
| Permissões Linux | Diferenciação entre permissões de arquivos e diretórios |
| Falhas de acesso | Validação de proprietários, grupos e permissões |
| Redirecionamento de conteúdo | Compreensão da relação entre privilégios e operações de escrita |
| Caminhos de arquivos | Diferenciação entre caminhos absolutos e relativos |
| Revogação de acessos | Diferenciação entre bloqueio de senha e expiração de conta |
| Preservação de dados | Importância da retenção de arquivos para auditoria |

O desenvolvimento dessas competências ocorre de maneira progressiva, por meio da prática, investigação de problemas e revisão dos conhecimentos.

As competências apresentadas representam conteúdos estudados e praticados em laboratório, não certificações profissionais.

## Estrutura do repositório

```text
administracao-de-sistemas-linux/
│
├── docs/
│   ├── aulas/
│   │   ├── aula-01-fundamentos-linux.md
│   │   ├── aula-02-usuarios-grupos-permissoes.md
│   │   └── planejamento-aulas-03-a-05.md
│   │
│   ├── chamados/
│   │   ├── chamado-001.md
│   │   ├── chamado-002.md
│   │   ├── chamado-003.md
│   │   ├── chamado-004.md
│   │   ├── chamado-005.md
│   │   ├── chamado-006.md
│   │   ├── chamado-007.md
│   │   └── README.md
│   │
│   ├── comandos/
│   │   └── catalogo-de-comandos.md
│   │
│   ├── troubleshooting/
│   │   └── README.md
│   │
│   └── index.md
│
├── mkdocs.yml
├── PADROES.md
├── README.md
└── requirements.txt
```

### Organização dos diretórios

| Caminho | Finalidade |
|---|---|
| `docs/aulas/` | Documentação dos conteúdos estudados |
| `docs/chamados/` | Registro dos cenários técnicos e atividades práticas |
| `docs/comandos/` | Catálogo de comandos Linux |
| `docs/troubleshooting/` | Base de conhecimento para diagnóstico e resolução de problemas |
| `docs/index.md` | Página inicial do portal MkDocs Material |
| `PADROES.md` | Padrões e templates oficiais da documentação |

## Projeto prático final — Servidor Linux do zero

O projeto final tem como objetivo consolidar os conhecimentos adquiridos ao longo da trilha de aprendizado por meio da configuração e administração de um servidor Linux.

O ambiente deverá contemplar:

- [ ] Instalação e configuração do sistema operacional.
- [ ] Configuração de rede e acesso remoto.
- [ ] Administração de usuários e grupos.
- [ ] Controle de acesso e permissões.
- [ ] Gerenciamento de processos e serviços.
- [ ] Monitoramento de recursos.
- [ ] Análise de logs.
- [ ] Automação de tarefas administrativas.
- [ ] Gerenciamento de armazenamento.
- [ ] Aplicação de boas práticas de segurança.
- [ ] Documentação da infraestrutura.
- [ ] Simulação e resolução de incidentes.

**Status:** Planejado.

## Integridade documental

Os chamados iniciais foram consolidados retrospectivamente com base nos conteúdos estudados e nas informações disponíveis sobre os laboratórios.

Os chamados 001, 002, 004 e 005 possuem status `Reconstruído`, servindo como referência técnica porque os enunciados originais não foram integralmente recuperados.

Os chamados 003, 006 e 007 possuem status `Parcialmente recuperado`: parte dos dados ou resultados resumidos foi recuperada (incluindo os resultados observados de 30/11/2026 no Chamado 007), porém sem as saídas brutas de terminal no material arquivado.

A partir do Chamado 008, a documentação será produzida imediatamente após a conclusão de cada atividade, preservando:

- Enunciados.
- Comandos executados.
- Evidências técnicas.
- Erros encontrados.
- Procedimentos de diagnóstico.
- Soluções aplicadas.
- Validação dos resultados.
- Conhecimentos adquiridos.

Todos os cenários apresentados neste repositório são realizados em ambiente de laboratório.

## Perspectivas de evolução

Este projeto representa uma etapa do meu desenvolvimento profissional em infraestrutura de TI.

Após a consolidação dos conhecimentos em administração Linux, pretendo expandir meus estudos para:

- Redes de computadores.
- Programação e automação com Python.
- Computação em nuvem.
- Docker e Kubernetes.
- Infraestrutura como código.
- CI/CD e GitOps.
- Monitoramento e observabilidade.
- Engenharia de confiabilidade de sistemas (SRE).

### Direcionamento profissional

```mermaid
flowchart TD
    A["Administração de Sistemas Linux"]
    B["Redes e Infraestrutura"]
    C["Programação e Automação"]
    D["Computação em Nuvem"]
    E["Containers e Orquestração"]
    F["Infraestrutura como Código"]
    G["CI/CD e GitOps"]
    H["Monitoramento e Observabilidade"]
    I["DevOps e SRE"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
```

A evolução será realizada de maneira progressiva, priorizando a consolidação dos fundamentos e a aplicação prática dos conhecimentos.

## Referências

- [Documentação oficial do Ubuntu Server](https://documentation.ubuntu.com/server/)
- [Documentação do VirtualBox](https://www.virtualbox.org/manual/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [Roadmap DevOps](https://roadmap.sh/devops)
- [Roadmap Linux](https://roadmap.sh/linux)

## Autor

**Alex Sandro Vieira de Melo**

Profissional de Tecnologia da Informação e estudante de Análise e Desenvolvimento de Sistemas, com experiência em suporte técnico, administração de sistemas, automação de processos e documentação técnica.

Atualmente, direciono meus estudos para infraestrutura, administração Linux, automação e computação em nuvem, construindo uma base técnica para futura atuação em DevOps e SRE.

[![GitHub](https://img.shields.io/badge/GitHub-alesvmcoding-181717?logo=github)](https://github.com/alesvmcoding)

---

Projeto de aprendizado contínuo, atualizado conforme a realização de novas atividades, laboratórios e documentação técnica.


## Portal de documentação

A documentação completa do projeto está disponível em um portal desenvolvido com MkDocs Material e hospedado no GitHub Pages.

[![Acessar documentação](https://img.shields.io/badge/Acessar-Documentação-2196F3?logo=materialformkdocs&logoColor=white)](https://alesvmcoding.github.io/administracao-de-sistemas-linux/)

