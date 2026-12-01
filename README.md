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
| Memória RAM | Aproximadamente 3,3 GiB |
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
7. Avaliação de desempenho.
8. Documentação dos conhecimentos adquiridos.

Os chamados simulados buscam desenvolver não apenas o conhecimento dos comandos, mas também a capacidade de interpretar sintomas, formular hipóteses, identificar causas e aplicar soluções adequadas.

## Trilha de aprendizado

- [x] Fundamentos do Linux e terminal
- [x] Comandos básicos do sistema operacional
- [x] Diagnóstico inicial de infraestrutura
- [x] Configuração de acesso remoto via SSH
- [x] Administração de usuários e grupos
- [x] Gerenciamento de proprietários e permissões
- [ ] Administração de processos e sinais
- [ ] Gerenciamento de serviços com systemd
- [ ] Análise de logs com journald
- [ ] Gerenciamento de pacotes
- [ ] Automação com Bash Script
- [ ] Agendamento de tarefas com Cron
- [ ] Administração de discos e sistemas de arquivos
- [ ] Gerenciamento de volumes com LVM
- [ ] Segurança e hardening de servidores
- [ ] Projeto final de administração Linux

A trilha será atualizada conforme a evolução dos estudos.

## Aulas

| Aula | Conteúdo | Status |
|---|---|---|
| 01 | [Fundamentos do Linux](aulas/aula-01-fundamentos-linux.md) | Concluída |
| 02 | [Usuários, grupos e permissões](aulas/aula-02-usuarios-grupos-permissoes.md) | Concluída |
| 03 a 05 | [Planejamento das próximas aulas](aulas/planejamento-aulas-03-a-05.md) | Planejadas |

## Laboratórios e chamados técnicos

Os chamados técnicos representam cenários simulados de atendimento e administração de infraestrutura Linux.

| Chamado | Descrição | Aula | Nota | Documentação |
|---|---|---|---|---|
| [001](chamados/chamado-001.md) | Identificação e diagnóstico Linux | 01 | N/D | Reconstruída |
| [002](chamados/chamado-002.md) | Conectividade e SSH | 01 | N/D | Reconstruída |
| [003](chamados/chamado-003.md) | Usuários e grupos | 02 | N/D | Parcial |
| [004](chamados/chamado-004.md) | Proprietários e permissões | 02 | N/D | Reconstruída |
| [005](chamados/chamado-005.md) | Revogação de acessos | 02 | N/D | Reconstruída |
| [006](chamados/chamado-006.md) | Provisionamento de ambiente de suporte | 02 | 8,50 | Parcial |
| [007](chamados/chamado-007.md) | Validação de permissões e revogação | 02 | 9,67 | Detalhada |

[Consultar documentação dos chamados](chamados/README.md)

## Base de conhecimento

Além das aulas e atividades práticas, o projeto mantém uma base de conhecimento para consulta e revisão dos conteúdos estudados.

| Material | Descrição |
|---|---|
| [Catálogo de comandos](comandos/catalogo-de-comandos.md) | Comandos Linux e suas aplicações |
| [Troubleshooting](troubleshooting/README.md) | Procedimentos de diagnóstico e resolução de problemas |
| [Histórico de desempenho](avaliacoes/historico-de-desempenho.md) | Registro das avaliações e evolução técnica |

## Estrutura do repositório

```text
administracao-de-sistemas-linux/
│
├── aulas/
│   ├── aula-01-fundamentos-linux.md
│   ├── aula-02-usuarios-grupos-permissoes.md
│   └── planejamento-aulas-03-a-05.md
│
├── avaliacoes/
│   └── historico-de-desempenho.md
│
├── chamados/
│   ├── chamado-001.md
│   ├── chamado-002.md
│   ├── chamado-003.md
│   ├── chamado-004.md
│   ├── chamado-005.md
│   ├── chamado-006.md
│   ├── chamado-007.md
│   └── README.md
│
├── comandos/
│   └── catalogo-de-comandos.md
│
├── troubleshooting/
│   └── README.md
│
└── README.md
```

## Projeto prático final — Servidor Linux do zero

O projeto final tem como objetivo consolidar os conhecimentos adquiridos ao longo da trilha de aprendizado por meio da configuração e administração de um servidor Linux.

O ambiente deverá contemplar:

- Instalação e configuração do sistema operacional.
- Configuração de rede e acesso remoto.
- Administração de usuários e grupos.
- Controle de acesso e permissões.
- Gerenciamento de processos e serviços.
- Monitoramento de recursos.
- Análise de logs.
- Automação de tarefas administrativas.
- Gerenciamento de armazenamento.
- Aplicação de boas práticas de segurança.
- Documentação da infraestrutura.
- Simulação e resolução de incidentes.

**Status:** Em desenvolvimento.

## Integridade documental

Os chamados 001 a 005 foram consolidados retrospectivamente com base nos conteúdos estudados.

Os títulos e a distribuição dos cenários são reconstruções documentais, pois os enunciados originais não foram integralmente recuperados.

As notas não recuperadas estão identificadas como N/D.

A partir do chamado 008, a documentação será produzida imediatamente após a conclusão de cada atividade, preservando enunciados, comandos, evidências, erros, correções e avaliações.

Todos os cenários apresentados neste repositório são realizados em ambiente de laboratório.

## Perspectivas de evolução

Este projeto representa uma etapa inicial do meu desenvolvimento profissional em infraestrutura de TI.

Após a consolidação dos conhecimentos em administração Linux, pretendo expandir meus estudos para:

- Redes de computadores.
- Programação e automação com Python.
- Computação em nuvem.
- Docker e Kubernetes.
- Infraestrutura como código.
- CI/CD e GitOps.
- Monitoramento e observabilidade.
- Engenharia de confiabilidade de sistemas (SRE).

A evolução será realizada de maneira progressiva, priorizando a consolidação dos fundamentos e a aplicação prática dos conhecimentos.

## Referências

- [Documentação oficial do Ubuntu Server](https://documentation.ubuntu.com/server/)
- [Documentação do VirtualBox](https://www.virtualbox.org/manual/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [Roadmap DevOps](https://roadmap.sh/devops)

## Autor

**Alex Sandro Vieira de Melo**

Profissional de Tecnologia da Informação e estudante de Análise e Desenvolvimento de Sistemas, com experiência em suporte técnico, administração de sistemas, automação de processos e documentação técnica.

[GitHub](https://github.com/alesvmcoding)

---

Projeto de aprendizado contínuo, atualizado conforme a realização de novas atividades, laboratórios e avaliações.
