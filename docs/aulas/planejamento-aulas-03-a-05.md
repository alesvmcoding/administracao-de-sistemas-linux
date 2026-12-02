# Planejamento das aulas 03 a 05

## 1. Apresentação

Este planejamento apresenta a continuidade dos estudos de administração de sistemas Linux, com foco no gerenciamento de arquivos, processos, serviços, pacotes e investigação de incidentes.

As atividades são desenvolvidas em ambiente de laboratório, combinando fundamentos teóricos, exercícios práticos, simulações de chamados e documentação técnica.

## 2. Progresso das aulas

| Aula | Conteúdo | Status |
|---|---|---|
| 01 | Fundamentos Linux | Concluída |
| 02 | Usuários, grupos e permissões | Concluída |
| 03 | Arquivos e diretórios | Concluída |
| 04 | Processos, serviços e pacotes | Próxima aula |
| 05 | Logs e diagnóstico de incidentes | Planejada |

**Progresso desta etapa: 3 de 5 aulas concluídas (60%).**

## 3. Metodologia de estudos

Cada aula é desenvolvida considerando as seguintes etapas:

1. Apresentação dos conceitos.
2. Demonstração dos comandos.
3. Exercícios práticos.
4. Validação dos resultados.
5. Simulação de chamados técnicos.
6. Revisão dos conhecimentos.
7. Atualização da documentação.

```{.mermaid #plan01}
flowchart TD
    A[Fundamentos teóricos] --> B[Demonstração prática]
    B --> C[Exercícios]
    C --> D[Validação]
    D --> E[Simulação de chamados]
    E --> F[Revisão]
    F --> G[Documentação técnica]
    G --> H[Próxima aula]
```

## 4. Aula 03 — Arquivos e diretórios

!!! success "Aula concluída"
    Os conteúdos previstos foram trabalhados em laboratório e aplicados na investigação técnica do Chamado 008.

### 4.1. Objetivos

- Administrar arquivos e diretórios.
- Localizar arquivos utilizando diferentes critérios.
- Pesquisar e interpretar conteúdo textual.
- Trabalhar com pipes e redirecionamentos.
- Organizar e preservar evidências técnicas.
- Elaborar relatórios de investigação.

### 4.2. Módulo 01 — Gerenciamento de arquivos e diretórios

- [x] Caminhos absolutos e relativos.
- [x] Navegação entre diretórios.
- [x] Listagem de arquivos.
- [x] Identificação de tipos de arquivos.
- [x] Criação de arquivos e diretórios.
- [x] Cópia de arquivos e diretórios.
- [x] Movimentação e renomeação.
- [x] Exclusão segura.
- [x] Validação da estrutura de diretórios.

**Comandos estudados:**

`pwd`, `cd`, `ls`, `mkdir`, `touch`, `cp`, `mv`, `rm` e `rmdir`.

### 4.3. Módulo 02 — Pesquisa de arquivos

- [x] Pesquisa por nome.
- [x] Pesquisa por extensão.
- [x] Pesquisa por tipo.
- [x] Pesquisa por proprietário.
- [x] Pesquisa por data de modificação.
- [x] Pesquisa de diretórios vazios.
- [x] Pesquisa utilizando base indexada.
- [x] Atualização da base de indexação.
- [x] Comparação entre find e locate.

**Comandos estudados:**

`find`, `locate` e `updatedb`.

### 4.4. Módulo 03 — Manipulação e análise de conteúdo

- [x] Visualização de arquivos.
- [x] Consulta de registros iniciais e finais.
- [x] Contagem de linhas.
- [x] Pesquisa textual.
- [x] Expressões regulares.
- [x] Pipes.
- [x] Redirecionamento de saída.
- [x] Geração de relatórios.
- [x] Comparação de arquivos.
- [x] Interpretação de códigos de saída.

**Comandos estudados:**

`cat`, `less`, `head`, `tail`, `wc`, `grep`, `echo` e `diff`.

### 4.5. Aplicação prática — Chamado 008

**Cenário:** investigação de falhas recorrentes em servidor de aplicação.

Atividades realizadas:

- [x] Identificação do ambiente.
- [x] Localização do arquivo de log.
- [x] Coleta de evidências.
- [x] Organização de arquivos.
- [x] Classificação de eventos.
- [x] Geração de relatórios.
- [x] Validação do conteúdo.
- [x] Análise dos eventos.
- [x] Elaboração do diagnóstico preliminar.
- [x] Registro das próximas ações recomendadas.

### 4.6. Resultados técnicos

| Indicador | Resultado |
|---|---|
| Registros analisados | 10 |
| Eventos informativos | 5 |
| Alertas | 2 |
| Erros | 3 |
| Relatórios produzidos | 4 |
| Igualdade de conteúdo da evidência | Confirmada |
| Diagnóstico preliminar | Elaborado |
| Causa raiz | Não confirmada |
| Status do incidente | Em investigação |

A conclusão da atividade prática não representa a resolução do incidente simulado.

### 4.7. Documentação relacionada

- [Aula 03 — Arquivos e diretórios](aula-03-arquivos-e-diretorios.md)
- [Chamado 008 — Falhas recorrentes em servidor de aplicação](../chamados/chamado-008.md)
- [Catálogo de comandos](../comandos/catalogo-de-comandos.md)
- [Base de troubleshooting](../troubleshooting/README.md)

---

## 5. Aula 04 — Processos, serviços e pacotes

!!! info "Próxima aula"
    Esta aula será direcionada à administração de processos, gerenciamento de serviços e manutenção de pacotes em sistemas Linux.

### 5.1. Objetivos

- Compreender o funcionamento dos processos.
- Identificar processos em execução.
- Analisar o consumo de recursos.
- Administrar serviços do sistema.
- Identificar falhas na inicialização de serviços.
- Gerenciar pacotes de software.
- Aplicar boas práticas de manutenção.

### 5.2. Módulo 01 — Administração de processos

Conteúdos previstos:

- [ ] Conceito de processo.
- [ ] PID e PPID.
- [ ] Identificação de processos.
- [ ] Monitoramento de CPU e memória.
- [ ] Pesquisa de processos.
- [ ] Processos em primeiro e segundo plano.
- [ ] Sinais e encerramento de processos.
- [ ] Validação após intervenções.

**Comandos previstos:**

| Comando | Aplicação |
|---|---|
| ps | Consultar processos |
| top | Monitorar processos e recursos |
| htop | Monitorar processos de forma interativa |
| pgrep | Localizar processos |
| kill | Enviar sinais a processos |
| pkill | Enviar sinais a processos selecionados por critérios |
| jobs | Consultar tarefas do shell |
| bg | Continuar tarefas em segundo plano |
| fg | Retornar tarefas ao primeiro plano |

### 5.3. Módulo 02 — Gerenciamento de serviços

Conteúdos previstos:

- [ ] Conceito de serviço.
- [ ] Introdução ao systemd.
- [ ] Identificação de serviços.
- [ ] Consulta de status.
- [ ] Inicialização de serviços.
- [ ] Interrupção de serviços.
- [ ] Reinicialização de serviços.
- [ ] Inicialização automática.
- [ ] Identificação de serviços com falha.
- [ ] Validação do funcionamento.

**Comandos previstos:**

| Comando | Aplicação |
|---|---|
| systemctl status | Consultar o estado de um serviço |
| systemctl start | Iniciar um serviço |
| systemctl stop | Interromper um serviço |
| systemctl restart | Reiniciar um serviço |
| systemctl enable | Habilitar a inicialização automática |
| systemctl disable | Desabilitar a inicialização automática |
| systemctl is-active | Verificar se o serviço está ativo |
| systemctl is-enabled | Verificar a configuração de inicialização |
| systemctl list-units | Listar unidades carregadas |
| systemctl --failed | Identificar unidades com falha |

### 5.4. Módulo 03 — Gerenciamento de pacotes

Conteúdos previstos:

- [ ] Conceito de pacote.
- [ ] Repositórios de software.
- [ ] Atualização da lista de pacotes.
- [ ] Pesquisa de pacotes.
- [ ] Instalação de software.
- [ ] Consulta de pacotes instalados.
- [ ] Atualização de software.
- [ ] Remoção de pacotes.
- [ ] Dependências.
- [ ] Validação após instalação.

**Comandos previstos:**

| Comando | Aplicação |
|---|---|
| apt update | Atualizar os índices dos repositórios |
| apt upgrade | Atualizar pacotes instalados |
| apt install | Instalar pacotes |
| apt remove | Remover pacotes |
| apt purge | Remover pacotes e arquivos de configuração gerenciados |
| apt search | Pesquisar pacotes |
| apt show | Consultar informações de pacotes |
| apt list --installed | Listar pacotes instalados |
| apt list --upgradable | Listar pacotes com atualizações disponíveis |
| dpkg -l | Consultar pacotes registrados pelo dpkg |

### 5.5. Aplicação prática prevista

Simulação de atendimento técnico envolvendo processos, serviços e pacotes.

Competências esperadas:

- Identificar processos em execução.
- Investigar consumo de recursos.
- Identificar serviços indisponíveis.
- Consultar informações de pacotes.
- Executar intervenções autorizadas.
- Validar o funcionamento após alterações.
- Documentar os resultados.

!!! warning "Boas práticas"
    A interrupção de processos, reinicialização de serviços e remoção de pacotes devem considerar os impactos operacionais.

    As atividades serão realizadas inicialmente em ambiente de laboratório.

### 5.6. Entregáveis previstos

- [ ] Exercícios práticos dos módulos.
- [ ] Simulação de chamado técnico.
- [ ] Validação dos procedimentos.
- [ ] Documentação da Aula 04.
- [ ] Atualização do catálogo de comandos.
- [ ] Atualização da base de troubleshooting.
- [ ] Atualização do portal.

---

## 6. Aula 05 — Logs e diagnóstico de incidentes

!!! note "Aula planejada"
    Esta aula será iniciada após a conclusão dos conteúdos da Aula 04.

### 6.1. Objetivos

- Compreender os registros gerados pelo sistema operacional.
- Localizar logs de serviços.
- Consultar eventos do sistema.
- Identificar falhas operacionais.
- Correlacionar informações de diferentes fontes.
- Investigar incidentes de maneira estruturada.
- Consolidar os conhecimentos das aulas anteriores.

### 6.2. Módulo 01 — Fundamentos de logs

Conteúdos previstos:

- [ ] Finalidade dos logs.
- [ ] Estrutura dos registros.
- [ ] Classificação de eventos.
- [ ] Diretório /var/log.
- [ ] Logs de autenticação.
- [ ] Logs de serviços.
- [ ] Registros do kernel.
- [ ] Identificação de eventos relevantes.

### 6.3. Módulo 02 — Consulta de eventos do sistema

Conteúdos previstos:

- [ ] Introdução ao journalctl.
- [ ] Consulta de registros do sistema.
- [ ] Pesquisa por serviço.
- [ ] Pesquisa por período.
- [ ] Pesquisa por prioridade.
- [ ] Consulta dos registros de inicialização.
- [ ] Acompanhamento de eventos em tempo real.
- [ ] Combinação de comandos de pesquisa.

**Comandos previstos:**

| Comando | Aplicação |
|---|---|
| journalctl | Consultar registros do journal |
| journalctl -u | Filtrar registros por unidade |
| journalctl -b | Consultar registros da inicialização atual |
| journalctl -p | Filtrar registros por prioridade |
| journalctl --since | Consultar registros a partir de um período |
| journalctl --until | Limitar o período consultado |
| journalctl -f | Acompanhar novos registros |
| dmesg | Consultar mensagens do kernel, conforme permissões |
| grep | Pesquisar padrões |
| tail | Consultar registros recentes |

### 6.4. Módulo 03 — Diagnóstico de incidentes

Conteúdos previstos:

- [ ] Identificação de sintomas.
- [ ] Levantamento de informações.
- [ ] Verificação de recursos computacionais.
- [ ] Verificação de processos.
- [ ] Verificação de serviços.
- [ ] Análise de conectividade.
- [ ] Análise de logs.
- [ ] Construção de linha do tempo.
- [ ] Correlação de eventos.
- [ ] Levantamento de hipóteses.
- [ ] Validação de possíveis causas.
- [ ] Registro técnico do atendimento.

### 6.5. Aplicação prática integrada

A atividade prática será direcionada à investigação de um incidente envolvendo conhecimentos das cinco primeiras aulas.

```{.mermaid #plan02}
flowchart TD
    A[Incidente identificado] --> B[Identificar ambiente]
    B --> C[Verificar recursos]
    C --> D[Verificar conectividade]
    D --> E[Verificar acessos e permissões]
    E --> F[Analisar arquivos]
    F --> G[Verificar processos e serviços]
    G --> H[Consultar logs]
    H --> I[Correlacionar evidências]
    I --> J[Elaborar diagnóstico]
    J --> K[Documentar resultados]
```

### 6.6. Entregáveis previstos

- [ ] Exercícios práticos dos módulos.
- [ ] Simulação integrada de incidente.
- [ ] Revisão dos conhecimentos.
- [ ] Documentação da Aula 05.
- [ ] Atualização do catálogo de chamados.
- [ ] Atualização do catálogo de comandos.
- [ ] Atualização da base de troubleshooting.
- [ ] Atualização do portal.

---

## 7. Matriz de competências

| Competência | Aula | Situação |
|---|---|---|
| Identificação do ambiente Linux | 01 | Desenvolvida em laboratório |
| Monitoramento básico de recursos | 01 | Desenvolvida em laboratório |
| Diagnóstico de conectividade | 01 | Desenvolvida em laboratório |
| Administração de SSH | 01 | Desenvolvida em laboratório |
| Administração de usuários | 02 | Desenvolvida em laboratório |
| Administração de grupos | 02 | Desenvolvida em laboratório |
| Gerenciamento de permissões | 02 | Desenvolvida em laboratório |
| Revogação de acessos | 02 | Desenvolvida em laboratório |
| Gerenciamento de arquivos | 03 | Desenvolvida em laboratório |
| Pesquisa de arquivos | 03 | Desenvolvida em laboratório |
| Expressões regulares | 03 | Desenvolvida em laboratório |
| Manipulação de conteúdo | 03 | Desenvolvida em laboratório |
| Preservação de evidências | 03 | Desenvolvida em laboratório |
| Diagnóstico preliminar de incidentes | 03 | Desenvolvida em laboratório |
| Administração de processos | 04 | Planejada |
| Administração de serviços | 04 | Aprofundamento planejado |
| Gerenciamento de pacotes | 04 | Aprofundamento planejado |
| Análise de logs do sistema | 05 | Planejada |
| Diagnóstico integrado | 05 | Planejada |

## 8. Evolução do projeto

```{.mermaid #plan03}
flowchart LR
    A[Aula 01] --> B[Aula 02]
    B --> C[Aula 03]
    C --> D[Aula 04]
    D --> E[Aula 05]

    classDef concluida fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef proxima fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef planejada fill:#f1f5f9,stroke:#64748b,color:#334155

    class A,B,C concluida
    class D proxima
    class E planejada
```

## 9. Continuidade dos estudos

Após a conclusão das cinco primeiras aulas, os conhecimentos desenvolvidos servirão como base para o aprofundamento em administração de sistemas, monitoramento, infraestrutura e automação.

A continuidade será definida conforme o planejamento de estudos vigente, respeitando a sequência de aprendizagem.

---

## Navegação

- [Página inicial](../index.md)
- [Aula 01 — Fundamentos Linux](aula-01-fundamentos-linux.md)
- [Aula 02 — Usuários, grupos e permissões](aula-02-usuarios-grupos-permissoes.md)
- [Aula 03 — Arquivos e diretórios](aula-03-arquivos-e-diretorios.md)
- [Catálogo de chamados](../chamados/README.md)
- [Catálogo de comandos](../comandos/catalogo-de-comandos.md)
- [Base de troubleshooting](../troubleshooting/README.md)

---

**Administração de Sistemas Linux — Da teoria à prática.**
