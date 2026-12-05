# Administração de Sistemas Linux

<div class="linux-hero" markdown="1">
<div class="linux-hero__bar">
<div class="linux-hero__dots"><span></span><span></span><span></span></div>
<div class="linux-hero__title">lab_user@LAB-LINUX-01:~/docs — bash</div>
<div class="linux-hero__badge">ACTIVE</div>
</div>
<div class="linux-hero__body" markdown="1">
<div class="linux-hero__main" markdown="1">
<div class="linux-hero__prompt"><span class="linux-prompt-user">lab_user@LAB-LINUX-01</span><span class="linux-prompt-sep">:</span><span class="linux-prompt-path">~/docs</span><span class="linux-prompt-sep">$</span><span class="linux-prompt-cmd">neofetch --lab</span></div>
<p class="linux-hero__tagline">Da linha de comando à operação em infraestrutura Linux.</p>
<p class="linux-hero__desc">Bem-vindo ao portal de documentação do projeto de Administração de Sistemas Linux. Este projeto tem como objetivo desenvolver conhecimentos em administração de servidores, infraestrutura de TI e suporte técnico, utilizando atividades práticas e simulações de situações encontradas em ambientes corporativos.</p>
<div class="linux-hero__actions" markdown="1">
[:material-console-line: Iniciar trilha de aulas](aulas/aula-01-fundamentos-linux.md){ .linux-btn .linux-btn--primary }
[:material-code-greater-than: Catálogo de comandos](comandos/catalogo-de-comandos.md){ .linux-btn .linux-btn--secondary }
</div>
</div>
<div class="linux-hero__specs">
<div class="linux-spec-row"><span class="linux-spec-key">HOST</span><span class="linux-spec-val">LAB-LINUX-01 (VirtualBox)</span></div>
<div class="linux-spec-row"><span class="linux-spec-key">OS</span><span class="linux-spec-val">Ubuntu Server</span></div>
<div class="linux-spec-row"><span class="linux-spec-key">ACCESS</span><span class="linux-spec-val">OpenSSH :22 / host :2222</span></div>
<div class="linux-spec-row"><span class="linux-spec-key">AULAS</span><span class="linux-spec-val">01–04 concluídas · 05 planejada</span></div>
<div class="linux-spec-row"><span class="linux-spec-key">CHAMADOS</span><span class="linux-spec-val">001–009 documentados</span></div>
<div class="linux-spec-row"><span class="linux-spec-key">STACK</span><span class="linux-spec-val">systemd · apt · bash · grep · ssh</span></div>
<div class="linux-ansi-palette" aria-hidden="true"><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span></div>
</div>
</div>
</div>

!!! info "Sobre o projeto"
    Todo o conteúdo apresentado neste portal foi desenvolvido em ambiente de laboratório, combinando fundamentos teóricos, execução de comandos, investigação de incidentes e documentação técnica.

## Objetivos do projeto

- Administração de servidores Linux.
- Gerenciamento de usuários, grupos e permissões.
- Gerenciamento de arquivos e diretórios.
- Administração de processos e serviços.
- Diagnóstico de problemas de infraestrutura.
- Análise de logs e eventos.
- Coleta e preservação de evidências.
- Desenvolvimento de procedimentos técnicos.
- Aplicação de boas práticas de segurança.

## Explore a documentação

<div class="grid cards" markdown>

- :material-linux: **Aulas práticas**

    ---

    Conteúdo teórico e prático sobre administração de sistemas Linux.

    [:octicons-arrow-right-24: Fundamentos Linux](aulas/aula-01-fundamentos-linux.md)

- :material-ticket-outline: **Chamados técnicos**

    ---

    Simulações de atendimentos, incidentes e atividades administrativas.

    [:octicons-arrow-right-24: Catálogo de chamados](chamados/README.md)

- :material-console: **Catálogo de comandos**

    ---

    Referência de comandos Linux, parâmetros e exemplos de utilização.

    [:octicons-arrow-right-24: Consultar comandos](comandos/catalogo-de-comandos.md)

- :material-tools: **Troubleshooting**

    ---

    Base de conhecimento com problemas, causas, diagnósticos e procedimentos técnicos.

    [:octicons-arrow-right-24: Consultar soluções](troubleshooting/README.md)

</div>

## Trilha de aprendizagem

| Aula | Conteúdo | Situação |
|---|---|---|
| 01 | [Fundamentos Linux](aulas/aula-01-fundamentos-linux.md) | Concluída |
| 02 | [Usuários, grupos e permissões](aulas/aula-02-usuarios-grupos-permissoes.md) | Concluída |
| 03 | [Arquivos e diretórios](aulas/aula-03-arquivos-e-diretorios.md) | Concluída |
| 04 | [Processos, serviços e pacotes](aulas/aula-04-processos-servicos-pacotes.md) | Concluída |
| 05 | Logs e diagnóstico | Planejada |

### Aula 01 — Fundamentos Linux

Identificação do sistema operacional, estrutura de diretórios, recursos computacionais, configuração de rede, conectividade e acesso remoto utilizando SSH.

[Consultar Aula 01 :material-arrow-right:](aulas/aula-01-fundamentos-linux.md)

### Aula 02 — Usuários, grupos e permissões

Administração de identidades, privilégios, permissões, proprietários, grupos, bloqueio de contas e revogação de acessos.

[Consultar Aula 02 :material-arrow-right:](aulas/aula-02-usuarios-grupos-permissoes.md)

### Aula 03 — Arquivos e diretórios

Manipulação de arquivos, pesquisa de conteúdo, expressões regulares, redirecionamentos, organização de evidências e análise preliminar de incidentes.

[Consultar Aula 03 :material-arrow-right:](aulas/aula-03-arquivos-e-diretorios.md)

### Aula 04 — Processos, serviços e pacotes

Monitoramento de processos, sinais e controle de jobs, gerenciamento de serviços com `systemd` e `journalctl`, e administração de pacotes com `apt`.

[Consultar Aula 04 :material-arrow-right:](aulas/aula-04-processos-servicos-pacotes.md)

## Ambiente de laboratório

| Recurso | Configuração |
|---|---|
| Sistema operacional | Ubuntu Server |
| Virtualização | Oracle VirtualBox |
| Servidor | LAB-LINUX-01 |
| Memória RAM reconhecida | Aproximadamente 3,3 GiB |
| Armazenamento | 40 GB |
| Rede | NAT |
| Acesso remoto | OpenSSH |
| Porta SSH interna | 22 |
| Porta redirecionada no host | 2222 |
| Documentação | MkDocs Material |
| Versionamento | Git e GitHub |

```mermaid
flowchart TD
    A["Computador Host"] --> B["Oracle VirtualBox"]
    B --> C["Ubuntu Server"]
    A -->|"SSH - Porta 2222"| C
    C --> D["Administração de sistemas"]
    C --> E["Simulações de incidentes"]
    D --> F["Documentação técnica"]
    E --> F
    F --> G["GitHub"]
    G --> H["Portal MkDocs"]
```

## Metodologia de aprendizagem

O projeto utiliza uma metodologia orientada à prática, na qual os conhecimentos adquiridos são aplicados em situações simuladas de atendimento técnico.

```mermaid
flowchart TD
    A["Fundamentos teóricos"] --> B["Comandos e conceitos"]
    B --> C["Atividades práticas"]
    C --> D["Simulação de chamados"]
    D --> E["Investigação e diagnóstico"]
    E --> F["Validação técnica"]
    F --> G["Documentação"]
    G --> H["Versionamento e publicação"]
```

## Chamados técnicos

Os chamados documentam situações práticas relacionadas à administração de servidores Linux.

| Chamado | Cenário |
|---|---|
| [001](chamados/chamado-001.md) | Identificação do servidor |
| [002](chamados/chamado-002.md) | Conectividade e acesso remoto |
| [003](chamados/chamado-003.md) | Administração de usuários e grupos |
| [004](chamados/chamado-004.md) | Proprietários e permissões |
| [005](chamados/chamado-005.md) | Bloqueio de contas e revogação de acessos |
| [006](chamados/chamado-006.md) | Provisionamento e revogação de acesso técnico |
| [007](chamados/chamado-007.md) | Investigação de permissões |
| [008](chamados/chamado-008.md) | Coleta de evidências e análise de incidentes |
| [009](chamados/chamado-009.md) | Diagnóstico de falha no serviço SSH após manutenção de configuração |

## Destaque — Chamado 008

!!! example "Falhas recorrentes em servidor de aplicação"

    Investigação de eventos registrados em um servidor Linux, envolvendo falhas de conexão com banco de dados, autenticação e execução de backup, além de alertas de memória e armazenamento.

### Atividades desenvolvidas

- Localização de arquivos de log.
- Coleta e preservação de evidências.
- Organização de arquivos e diretórios.
- Classificação de eventos utilizando grep.
- Utilização de expressões regulares estendidas.
- Geração de relatórios técnicos.
- Comparação de arquivos utilizando diff.
- Validação do conteúdo das evidências.
- Elaboração de diagnóstico preliminar.
- Documentação do atendimento.

### Eventos identificados

| Classificação | Quantidade |
|---|---:|
| INFO — Informativos | 5 |
| WARNING — Alertas | 2 |
| ERROR — Erros | 3 |
| **Total** | **10** |

### Linha do tempo dos eventos críticos

```mermaid
flowchart TD
    A["08:10 - WARNING<br>Uso elevado de memória"] --> B["08:15 - ERROR<br>Falha na conexão com banco de dados"]
    B --> C["08:25 - ERROR<br>Falha na autenticação"]
    C --> D["08:30 - WARNING<br>Espaço reduzido em disco"]
    D --> E["08:40 - ERROR<br>Falha na execução do backup"]
```

!!! warning "Diagnóstico preliminar"
    Foi identificada uma possível relação entre o espaço reduzido em disco e a falha na execução do backup.

    Entretanto, as evidências disponíveis não permitem confirmar a causa raiz. O incidente permanece em investigação, com recomendações de verificações adicionais.

[Consultar documentação completa do Chamado 008 :material-arrow-right:](chamados/chamado-008.md)

## Competências desenvolvidas

<div class="grid cards" markdown>

- :material-server: **Infraestrutura Linux**

    Identificação, configuração e administração de servidores.

- :material-shield-account: **Segurança e controle de acesso**

    Administração de usuários, grupos, privilégios e permissões.

- :material-folder-cog: **Gerenciamento de arquivos**

    Organização, manipulação, pesquisa e comparação de arquivos.

- :material-magnify: **Investigação de incidentes**

    Coleta de evidências, classificação de eventos e diagnóstico preliminar.

- :material-file-document-outline: **Documentação técnica**

    Desenvolvimento de procedimentos, registros de atendimento e bases de conhecimento.

- :material-source-branch: **Versionamento**

    Organização e manutenção da documentação utilizando Git e GitHub.

</div>

## Boas práticas

- Aplicação do princípio do menor privilégio.
- Utilização consciente de permissões administrativas.
- Validação de comandos antes da execução.
- Preservação de evidências.
- Organização de relatórios técnicos.
- Separação entre fatos, hipóteses e causas confirmadas.
- Validação dos resultados.
- Proteção de informações sensíveis.
- Documentação e versionamento de procedimentos.

## Continuidade dos estudos

Os conhecimentos desenvolvidos neste projeto servirão como base para o aprofundamento em:

- Administração de sistemas Linux.
- Redes de computadores.
- Monitoramento e observabilidade.
- Automação de infraestrutura.
- Cloud Computing.
- DevOps.
- Site Reliability Engineering (SRE).

## Sobre as evidências

Todas as atividades são realizadas em ambiente de laboratório, utilizando cenários e dados simulados.

Quando necessário, o ambiente é reconstruído para garantir a continuidade dos estudos. As reconstruções funcionais não representam a recuperação integral dos registros históricos originais.

---

**Administração de Sistemas Linux — Da teoria à prática.**

[Consultar repositório no GitHub :material-github:](https://github.com/alesvmcoding/administracao-de-sistemas-linux)
