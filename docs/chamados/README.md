# Catálogo de chamados técnicos

## 1. Apresentação

Os chamados apresentados neste catálogo documentam cenários práticos de administração de sistemas Linux, desenvolvidos em ambiente de laboratório.

Os registros foram organizados com base nas atividades realizadas, nos conhecimentos adquiridos e nas evidências técnicas disponíveis.

Quando o registro original não está integralmente disponível, o cenário é identificado como reconstruído, preservando a integridade da documentação.

## 2. Objetivos

- Simular situações encontradas em ambientes corporativos.
- Aplicar conhecimentos de administração de sistemas Linux.
- Desenvolver habilidades de investigação e troubleshooting.
- Trabalhar a capacidade de diagnóstico técnico.
- Aplicar boas práticas de segurança e controle de acesso.
- Coletar, organizar e preservar evidências.
- Documentar procedimentos e resultados.
- Construir uma base de conhecimento técnico.

## 3. Indicadores do catálogo

<div class="grid cards" markdown>

- :material-ticket-outline: **10 chamados técnicos**

    Cenários práticos documentados.

- :material-book-open-variant: **5 aulas**

    Conteúdos aplicados em laboratório.

- :material-server: **1 ambiente Linux**

    Servidor LAB-LINUX-01.

- :material-folder-multiple-outline: **5 áreas de conhecimento**

    Fundamentos, controle de acesso, arquivos, processos/serviços e logs/diagnóstico.

</div>

## 4. Catálogo geral

| Chamado | Cenário técnico | Aula |
|---|---|---|
| [001](chamado-001.md) | Identificação e levantamento de informações do servidor | 01 |
| [002](chamado-002.md) | Diagnóstico de conectividade e acesso remoto | 01 |
| [003](chamado-003.md) | Administração de usuários e grupos | 02 |
| [004](chamado-004.md) | Configuração de proprietários e permissões | 02 |
| [005](chamado-005.md) | Bloqueio de contas e revogação de acessos | 02 |
| [006](chamado-006.md) | Provisionamento e revogação de acesso técnico | 02 |
| [007](chamado-007.md) | Investigação de permissões em arquivos e diretórios | 02 |
| [008](chamado-008.md) | Coleta de evidências, análise de logs e diagnóstico de incidentes | 03 |
| [009](chamado-009.md) | Diagnóstico de falha no serviço SSH após manutenção de configuração | 04 |
| [010](chamado-010.md) | Diagnóstico integrado de incidentes e análise de logs | 05 |

---

## 5. Chamados por área de conhecimento

### 5.1. Fundamentos Linux e conectividade

Chamados relacionados à identificação do ambiente, levantamento de informações, recursos computacionais, conectividade e acesso remoto.

<div class="grid cards" markdown>

- :material-server: **Chamado 001**

    ---

    Identificação e levantamento de informações do servidor Linux.

    **Competências aplicadas:**

    - Identificação do sistema.
    - Recursos computacionais.
    - Informações de rede.
    - Estrutura do ambiente.

    [:octicons-arrow-right-24: Consultar chamado](chamado-001.md)

- :material-lan-connect: **Chamado 002**

    ---

    Diagnóstico de conectividade e acesso remoto.

    **Competências aplicadas:**

    - Testes de conectividade.
    - Diagnóstico de DNS.
    - Configuração de SSH.
    - Validação de serviços.

    [:octicons-arrow-right-24: Consultar chamado](chamado-002.md)

</div>

[Consultar Aula 01 — Fundamentos Linux](../aulas/aula-01-fundamentos-linux.md)

### 5.2. Usuários, grupos e permissões

Chamados relacionados à administração de identidades, controle de acesso, segurança e permissões em sistemas Linux.

<div class="grid cards" markdown>

- :material-account-group: **Chamado 003**

    ---

    Administração de usuários e grupos.

    **Competências aplicadas:**

    - Criação de usuários.
    - Administração de grupos.
    - Identificação de UID e GID.
    - Validação de acessos.

    [:octicons-arrow-right-24: Consultar chamado](chamado-003.md)

- :material-folder-lock: **Chamado 004**

    ---

    Configuração de proprietários e permissões.

    **Competências aplicadas:**

    - Alteração de proprietários.
    - Configuração de grupos.
    - Permissões de arquivos.
    - Controle de acesso.

    [:octicons-arrow-right-24: Consultar chamado](chamado-004.md)

- :material-account-lock: **Chamado 005**

    ---

    Bloqueio de contas e revogação de acessos.

    **Competências aplicadas:**

    - Bloqueio de senhas.
    - Expiração de contas.
    - Remoção de grupos.
    - Preservação de informações.

    [:octicons-arrow-right-24: Consultar chamado](chamado-005.md)

- :material-account-cog: **Chamado 006**

    ---

    Provisionamento e revogação de acesso técnico.

    **Competências aplicadas:**

    - Provisionamento de usuários.
    - Configuração de diretórios.
    - Aplicação de permissões.
    - Revogação de acessos.

    [:octicons-arrow-right-24: Consultar chamado](chamado-006.md)

- :material-shield-search: **Chamado 007**

    ---

    Investigação do comportamento das permissões em arquivos e diretórios.

    **Competências aplicadas:**

    - Permissões de leitura e escrita.
    - Permissões de diretórios.
    - Criação e exclusão de arquivos.
    - Validação de restrições.
    - Revogação de acessos.

    [:octicons-arrow-right-24: Consultar chamado](chamado-007.md)

</div>

[Consultar Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)

### 5.3. Arquivos, diretórios e investigação de incidentes

Chamados relacionados à localização de arquivos, manipulação de conteúdo, análise de registros e preservação de evidências técnicas.

<div class="grid cards" markdown>

- :material-file-search-outline: **Chamado 008**

    ---

    Investigação de falhas recorrentes em servidor de aplicação.

    **Competências aplicadas:**

    - Localização de arquivos de log.
    - Coleta e preservação de evidências.
    - Organização de arquivos e diretórios.
    - Pesquisa com expressões regulares.
    - Classificação de eventos.
    - Geração de relatórios.
    - Comparação de arquivos.
    - Diagnóstico preliminar.
    - Documentação técnica.

    [:octicons-arrow-right-24: Consultar chamado](chamado-008.md)

</div>

[Consultar Aula 03 — Arquivos e diretórios](../aulas/aula-03-arquivos-e-diretorios.md)

### 5.4. Processos, serviços e pacotes

Chamados relacionados ao gerenciamento de serviços no `systemd`, análise de logs por unidade com `journalctl` e diagnóstico seguro de falhas após manutenção de configuração.

<div class="grid cards" markdown>

- :material-cog-refresh-outline: **Chamado 009**

    ---

    Diagnóstico de falha no serviço `ssh.service` após manutenção de configuração.

    **Competências aplicadas:**

    - Inspeção de serviços com `systemctl`.
    - Leitura prévia de logs com `journalctl -xeu`.
    - Decisão técnica entre `reload` e `restart`.
    - Validação de estado ativo (`is-active`) e boot (`is-enabled`).
    - Prevenção de reinicialização às cegas.

    [:octicons-arrow-right-24: Consultar chamado](chamado-009.md)

</div>

[Consultar Aula 04 — Processos, serviços e pacotes](../aulas/aula-04-processos-servicos-pacotes.md)

### 5.5. Logs e diagnóstico integrado de incidentes

Chamados relacionados à inspeção de `/var/log`, consultas combinadas no `journalctl`, leitura do kernel, verificação de inodes e portas TCP, e elaboração de parecer técnico estruturado.

<div class="grid cards" markdown>

- :material-file-chart-outline: **Chamado 010**

    ---

    Diagnóstico integrado de incidentes e análise de logs (`app-saipher`).

    **Competências aplicadas:**

    - Linha de base (`free -h`, `df -h`, `df -i`, `ss -tlnp`).
    - Consulta com `journalctl -b -t` e `/var/log/syslog`.
    - Correção de permissão (`740` para `750`) e preservação de evidência.
    - Encerramento gracioso e validação de processo (`SIGTERM`).
    - Parecer técnico estruturado com timestamps em UTC.

    [:octicons-arrow-right-24: Consultar chamado](chamado-010.md)

</div>

[Consultar Aula 05 — Logs e diagnóstico](../aulas/aula-05-logs-e-diagnostico.md)

---

## 6. Distribuição dos chamados

| Área de conhecimento | Quantidade |
|---|---:|
| Fundamentos Linux e conectividade | 2 |
| Usuários, grupos e permissões | 5 |
| Arquivos, diretórios e investigação | 1 |
| Processos, serviços e pacotes | 1 |
| Logs e diagnóstico integrado | 1 |
| **Total** | **10** |

```mermaid
pie showData
    title Distribuição dos chamados por área
    "Fundamentos Linux e conectividade" : 2
    "Usuários, grupos e permissões" : 5
    "Arquivos e investigação de incidentes" : 1
    "Processos, serviços e pacotes" : 1
    "Logs e diagnóstico integrado" : 1
```

## 7. Destaque técnico — Chamado 008

!!! example "Investigação de falhas recorrentes em servidor de aplicação"

    O Chamado 008 apresenta uma investigação estruturada de eventos registrados em um servidor Linux, envolvendo falhas de conexão com banco de dados, autenticação e execução de backup.

    Também foram identificados alertas relacionados ao uso de memória e ao armazenamento.

### Resultados da investigação

| Indicador | Resultado |
|---|---|
| Registros analisados | 10 |
| Eventos informativos | 5 |
| Alertas | 2 |
| Erros | 3 |
| Relatórios produzidos | 4 |
| Igualdade de conteúdo da evidência | Confirmada |
| Causa raiz | Não confirmada |
| Status do incidente | Em investigação |

### Organização das evidências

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

A estrutura acima representa o padrão de organização e nomenclatura definido para o atendimento.

### Fluxo de investigação

```mermaid
flowchart TD
    A["Localização dos logs"] --> B["Coleta de evidências"]
    B --> C["Classificação dos eventos"]
    C --> D["Geração de relatórios"]
    D --> E["Validação do conteúdo"]
    E --> F["Análise dos eventos"]
    F --> G["Diagnóstico preliminar"]
    G --> H["Recomendações técnicas"]
    H --> I["Documentação do atendimento"]
```

!!! warning "Situação do incidente"
    A investigação identificou uma possível relação entre o espaço reduzido em disco e a falha na execução do backup.

    Entretanto, a causa raiz não foi confirmada e não existem evidências suficientes para declarar a resolução das falhas.

[Consultar documentação completa do Chamado 008](chamado-008.md)

---

## 8. Metodologia de atendimento

Os chamados seguem uma sequência estruturada de atendimento técnico, adaptada ao contexto de cada atividade.

```mermaid
flowchart TD
    A["Recebimento da solicitação"] --> B["Identificação do ambiente"]
    B --> C["Levantamento de informações"]
    C --> D["Investigação técnica"]
    D --> E{"Tratativa necessária e autorizada?"}
    E -->|Sim| F["Execução do procedimento"]
    E -->|Não| G["Registro do diagnóstico"]
    F --> H["Validação dos resultados"]
    H --> I{"Resultado esperado confirmado?"}
    I -->|Sim| J["Documentação e encerramento"]
    I -->|Não| K["Continuidade da investigação"]
    G --> K
    K --> L["Registro e encaminhamento"]
```

A conclusão de uma etapa de investigação não implica necessariamente a resolução do incidente.

O encerramento de um incidente depende da confirmação da normalização ou dos critérios de encerramento definidos para o atendimento.

## 9. Estrutura dos registros técnicos

Todos os chamados seguem o modelo canônico definido em `PADROES.md`, estruturado nas seguintes seções:

| Seção | Finalidade |
|---|---|
| 1. Identificação | Servidor, categoria, tipo e `Status documental` |
| 2. Vínculo com a aula | Aula e módulos relacionados ao atendimento |
| 3. Cenário | Contextualização da solicitação ou incidente |
| 4. Requisitos | Definição do resultado técnico esperado |
| 5. Procedimento técnico de referência | Comandos, finalidade e fluxo do atendimento |
| 6. Validação | Comandos e resultados esperados para confirmar a entrega |
| 7. Informações recuperadas / Evidências | Registros e resultados reais observados no laboratório |
| 8. Troubleshooting | Problemas encontrados, diagnóstico, solução e aprendizado |
| 9. Critérios de validação técnica | Matriz requisito × resultado esperado |
| 10. Conhecimentos relacionados | Competências e conceitos aplicados |
| 11. Aprendizados técnicos | Evolução, aplicação corporativa e boas práticas |
| 12. Observação documental | Origem dos dados e integridade documental |
| 13. Navegação | Links internos do portal |

## 10. Boas práticas de atendimento

- Identificar corretamente o ambiente antes de realizar alterações.
- Confirmar o escopo da solicitação.
- Usar privilégios administrativos somente quando necessário.
- Aplicar o princípio do menor privilégio.
- Preservar informações e evidências.
- Validar os resultados após cada procedimento.
- Evitar alterações desnecessárias.
- Consultar a documentação dos comandos.
- Diferenciar evidências, hipóteses e causas confirmadas.
- Não executar ações corretivas sem avaliar seus impactos.
- Não declarar a resolução de incidentes sem validação.
- Registrar as atividades e os resultados técnicos.

## 11. Competências desenvolvidas

| Competência | Chamados relacionados |
|---|---|
| Identificação de servidores | 001, 002, 008, 009, 010 |
| Diagnóstico de conectividade | 002 |
| Administração de serviços (`systemd`) | 002, 009 |
| Administração de usuários | 003, 005, 006, 007 |
| Administração de grupos | 003, 004, 005, 006, 007 |
| Gerenciamento de permissões | 004, 006, 007, 010 |
| Revogação de acessos | 005, 006, 007 |
| Manipulação de arquivos | 004, 006, 007, 008, 010 |
| Pesquisa de arquivos | 008 |
| Pesquisa textual e expressões regulares | 008 |
| Preservação de evidências | 008, 010 |
| Análise de logs e `journalctl` | 008, 009, 010 |
| Diagnóstico integrado e troubleshooting | 008, 009, 010 |
| Documentação técnica | 001 a 010 |

## 12. Considerações sobre os registros

Todos os chamados representam atividades realizadas em ambiente de laboratório, com finalidade educacional e de desenvolvimento profissional.

Os procedimentos apresentados podem incluir versões consolidadas dos comandos utilizados, organizadas para facilitar a consulta e a reprodução dos cenários.

Quando aplicável, são identificadas as diferenças entre resultados efetivamente registrados, estruturas de referência, reconstruções de ambiente e recomendações técnicas.

Nenhuma informação sensível de ambientes corporativos reais é utilizada nos cenários simulados.

## 13. Continuidade do catálogo

Novos chamados serão incorporados conforme o desenvolvimento das próximas aulas.

Os próximos cenários serão direcionados aos seguintes conhecimentos:

- Análise aprofundada de logs do sistema (`/var/log` e `journalctl`).
- Correlação de eventos e construção de linha do tempo.
- Diagnóstico integrado de incidentes em infraestrutura Linux.
- Monitoramento contínuo de recursos e serviços.

---

## 14. Navegação

- [Página inicial](../index.md)
- [Aula 01 — Fundamentos Linux](../aulas/aula-01-fundamentos-linux.md)
- [Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)
- [Aula 03 — Arquivos e diretórios](../aulas/aula-03-arquivos-e-diretorios.md)
- [Aula 04 — Processos, serviços e pacotes](../aulas/aula-04-processos-servicos-pacotes.md)
- [Aula 05 — Logs e diagnóstico](../aulas/aula-05-logs-e-diagnostico.md)
- [Catálogo de comandos](../comandos/catalogo-de-comandos.md)
- [Base de troubleshooting](../troubleshooting/README.md)
