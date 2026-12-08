# Planejamento das aulas 01 a 05

## 1. Apresentação

Este planejamento apresenta a trilha de estudos das aulas 01 a 05 de administração de sistemas Linux, abrangendo fundamentos, controle de acesso, gerenciamento de arquivos, processos, serviços, pacotes e investigação de incidentes.

As atividades são desenvolvidas em ambiente de laboratório, combinando fundamentos teóricos, exercícios práticos, simulações de chamados e documentação técnica.

## 2. Progresso das aulas

| Aula | Conteúdo | Status |
|---|---|---|
| 01 | Fundamentos Linux | Concluída |
| 02 | Usuários, grupos e permissões | Concluída |
| 03 | Arquivos e diretórios | Concluída |
| 04 | Processos, serviços e pacotes | Concluída |
| 05 | Logs e diagnóstico de incidentes | Concluída |

**Progresso desta etapa: 5 de 5 aulas concluídas (100%).**

## 3. Metodologia de estudos

Cada aula é desenvolvida considerando as seguintes etapas:

1. Apresentação dos conceitos.
2. Demonstração dos comandos.
3. Exercícios práticos.
4. Validação dos resultados.
5. Simulação de chamados técnicos.
6. Revisão dos conhecimentos.
7. Atualização da documentação.

```mermaid
flowchart TD
    A["Fundamentos teóricos"] --> B["Demonstração prática"]
    B --> C["Exercícios"]
    C --> D["Validação"]
    D --> E["Simulação de chamados"]
    E --> F["Revisão"]
    F --> G["Documentação técnica"]
    G --> H["Próxima aula"]
```

## 4. Aula 03 — Arquivos e diretórios

!!! success "Aula concluída"
    Os conteúdos previstos foram trabalhados em laboratório e aplicados na investigação técnica do Chamado 008.

### 4.1. Objetivos

- Administrar arquivos e diretórios.
- Localizar arquivos por diferentes critérios.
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
- [x] Pesquisa em base indexada.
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

!!! success "Aula concluída"
    Os três módulos previstos foram concluídos no laboratório `LAB-LINUX-01`, incluindo a simulação de incidente no `ssh.service` ([Chamado 009](../chamados/chamado-009.md)) e o teste prático do ciclo de vida do pacote `tree`.

**Documentação consolidada:** [Aula 04 — Processos, serviços e pacotes](aula-04-processos-servicos-pacotes.md) | [Chamado 009](../chamados/chamado-009.md)

### 5.1. Objetivos

- Compreender o funcionamento dos processos.
- Identificar processos em execução.
- Analisar o consumo de recursos.
- Administrar serviços do sistema.
- Identificar falhas na inicialização de serviços.
- Gerenciar pacotes de software.
- Aplicar boas práticas de manutenção.

### 5.2. Módulo 01 — Administração de processos

Conteúdos concluídos:

- [x] Conceito de processo.
- [x] PID e PPID.
- [x] Identificação de processos.
- [x] Monitoramento de CPU e memória.
- [x] Pesquisa de processos.
- [x] Processos em primeiro e segundo plano.
- [x] Sinais e encerramento de processos.
- [x] Validação após intervenções.

**Comandos estudados:**

| Comando | Aplicação |
|---|---|
| `ps` | Consultar processos |
| `top` | Monitorar processos e recursos |
| `htop` | Monitorar processos de forma interativa |
| `pgrep` | Localizar processos |
| `kill` | Enviar sinais a processos |
| `pkill` | Enviar sinais a processos selecionados por critérios |
| `jobs` | Consultar tarefas do shell |
| `bg` | Continuar tarefas em segundo plano |
| `fg` | Retornar tarefas ao primeiro plano |

### 5.3. Módulo 02 — Gerenciamento de serviços

Conteúdos concluídos:

- [x] Conceito de serviço (`daemon` vs. `unit`).
- [x] Introdução ao `systemd` (`PID 1`).
- [x] Identificação de serviços.
- [x] Consulta de status.
- [x] Inicialização de serviços.
- [x] Interrupção de serviços.
- [x] Recarga (`reload`) e reinicialização (`restart`) de serviços.
- [x] Inicialização automática (`enable` / `disable`).
- [x] Identificação de serviços com falha (`is-failed`) e leitura de logs (`journalctl`).
- [x] Validação do funcionamento.

**Comandos estudados:**

| Comando | Aplicação |
|---|---|
| `systemctl status` | Consultar o estado de um serviço |
| `systemctl start` | Iniciar um serviço |
| `systemctl stop` | Interromper um serviço |
| `systemctl reload` | Recarregar configurações de um serviço ativo |
| `systemctl restart` | Reiniciar um serviço |
| `systemctl enable` | Habilitar a inicialização automática |
| `systemctl disable` | Desabilitar a inicialização automática |
| `systemctl is-active` | Verificar se o serviço está ativo |
| `systemctl is-enabled` | Verificar a configuração de inicialização |
| `systemctl is-failed` | Identificar se a unidade está em estado de falha |
| `journalctl -u` / `journalctl -xeu` | Consultar logs detalhados por unidade |

### 5.4. Módulo 03 — Gerenciamento de pacotes

Conteúdos concluídos:

- [x] Conceito de pacote.
- [x] Repositórios de software.
- [x] Atualização da lista de pacotes (`apt update`).
- [x] Consulta de versões e origem (`apt policy`).
- [x] Instalação de software (`apt install`).
- [x] Atualização de software (`apt upgrade`).
- [x] Remoção de pacotes (`apt remove` vs. `apt purge`).
- [x] Dependências e limpeza explícita (`apt autoremove`).
- [x] Validação após instalação e remoção (teste prático com `tree`).

**Comandos estudados:**

| Comando | Aplicação |
|---|---|
| `apt update` | Atualizar os índices dos repositórios |
| `apt upgrade` | Atualizar pacotes instalados |
| `apt policy` | Consultar versão instalada, candidata e origem do pacote |
| `apt install` | Instalar pacotes |
| `apt remove` | Remover pacotes preservando arquivos de configuração |
| `apt purge` | Remover pacotes e arquivos de configuração gerenciados |
| `apt autoremove` | Remover explicitamente dependências órfãs após conferência |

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

- [x] Exercícios práticos dos módulos.
- [x] Simulação de chamado técnico ([Chamado 009](../chamados/chamado-009.md)).
- [x] Validação dos procedimentos.
- [x] Documentação da Aula 04 ([Aula 04](aula-04-processos-servicos-pacotes.md)).
- [x] Atualização do catálogo de comandos.
- [x] Atualização da base de troubleshooting.
- [x] Atualização do portal.

---

## 6. Aula 05 — Logs e diagnóstico de incidentes

!!! success "Aula concluída"
    Os três módulos previstos foram concluídos no laboratório `LAB-LINUX-01`, incluindo a inspeção real de `/var/log`, `dmesg`, filtros no `journalctl`, triagem de erros do kernel e a simulação integrada do [Chamado 010](../chamados/chamado-010.md).

**Documentação consolidada:** [Aula 05 — Logs e diagnóstico](aula-05-logs-e-diagnostico.md) | [Chamado 010](../chamados/chamado-010.md)

### 6.1. Objetivos

- Compreender os registros gerados pelo sistema operacional.
- Localizar logs de serviços.
- Consultar eventos do sistema.
- Identificar falhas operacionais.
- Correlacionar informações de diferentes fontes.
- Investigar incidentes de maneira estruturada.
- Consolidar os conhecimentos das aulas anteriores.

### 6.2. Módulo 01 — Fundamentos de logs

Conteúdos concluídos:

- [x] Finalidade dos logs.
- [x] Estrutura dos registros.
- [x] Classificação de eventos (RFC 5424).
- [x] Diretório `/var/log`.
- [x] Logs de autenticação (`/var/log/auth.log`).
- [x] Logs de serviços (`/var/log/syslog`, `systemd-journald`).
- [x] Registros do kernel (`dmesg`, `/var/log/kern.log`).
- [x] Identificação de eventos relevantes.

### 6.3. Módulo 02 — Consulta de eventos do sistema

Conteúdos concluídos:

- [x] Introdução ao `journalctl`.
- [x] Consulta de registros do sistema.
- [x] Pesquisa por unidade (`-u`) e identificador (`-t`).
- [x] Pesquisa por período (`--since`, `--until` e fuso UTC).
- [x] Pesquisa por prioridade (`-p`).
- [x] Consulta dos registros de inicialização (`--list-boots`, `-b`, `-b -1`).
- [x] Acompanhamento de eventos em tempo real (`-f`).
- [x] Combinação de comandos de pesquisa.

**Comandos estudados:**

| Comando | Aplicação |
|---|---|
| `journalctl` | Consultar registros do journal |
| `journalctl -u` | Filtrar registros por unidade |
| `journalctl -t` | Filtrar registros por identificador (`SYSLOG_IDENTIFIER`) |
| `journalctl -b` / `--list-boots` | Consultar registros da inicialização atual ou anterior |
| `journalctl -p` | Filtrar registros por prioridade |
| `journalctl --since` | Consultar registros a partir de um período |
| `journalctl --until` | Limitar o período consultado |
| `journalctl -f` | Acompanhar novos registros em tempo real |
| `dmesg -T` | Consultar mensagens do kernel com data/hora legível |
| `logger` | Enviar mensagens controladas ao syslog/journal |
| `grep` | Pesquisar padrões |
| `tail` | Consultar registros recentes |

### 6.4. Módulo 03 — Diagnóstico de incidentes

Conteúdos concluídos:

- [x] Identificação de sintomas.
- [x] Levantamento de informações.
- [x] Verificação de recursos computacionais (`free -h`, `df -h`, `df -i`).
- [x] Verificação de processos.
- [x] Verificação de serviços e sockets (`systemctl`, `ss -tlnp`).
- [x] Análise de conectividade.
- [x] Análise de logs.
- [x] Construção de linha do tempo (com conversão UTC).
- [x] Correlação de eventos.
- [x] Levantamento de hipóteses.
- [x] Validação de possíveis causas.
- [x] Registro técnico do atendimento.

### 6.5. Aplicação prática integrada

A atividade prática será direcionada à investigação de um incidente envolvendo conhecimentos das cinco primeiras aulas.

```mermaid
flowchart TD
    A["Incidente identificado"] --> B["Identificar ambiente"]
    B --> C["Verificar recursos"]
    C --> D["Verificar conectividade"]
    D --> E["Verificar acessos e permissões"]
    E --> F["Analisar arquivos"]
    F --> G["Verificar processos e serviços"]
    G --> H["Consultar logs"]
    H --> I["Correlacionar evidências"]
    I --> J["Elaborar diagnóstico"]
    J --> K["Documentar resultados"]
```

### 6.6. Entregáveis previstos

- [x] Exercícios práticos dos módulos.
- [x] Simulação integrada de incidente ([Chamado 010](../chamados/chamado-010.md)).
- [x] Revisão dos conhecimentos.
- [x] Documentação da Aula 05 ([Aula 05](aula-05-logs-e-diagnostico.md)).
- [x] Atualização do catálogo de chamados.
- [x] Atualização do catálogo de comandos.
- [x] Atualização da base de troubleshooting.
- [x] Atualização do portal.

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
| Administração de processos | 04 | Desenvolvida em laboratório |
| Administração de serviços | 04 | Desenvolvida em laboratório |
| Gerenciamento de pacotes | 04 | Desenvolvida em laboratório |
| Análise de logs do sistema | 05 | Desenvolvida em laboratório |
| Diagnóstico integrado | 05 | Desenvolvida em laboratório |

## 8. Evolução do projeto

```mermaid
flowchart LR
    A["Aula 01<br>Concluída"] --> B["Aula 02<br>Concluída"]
    B --> C["Aula 03<br>Concluída"]
    C --> D["Aula 04<br>Concluída"]
    D --> E["Aula 05<br>Concluída"]
```

## 9. Continuidade dos estudos

Após a conclusão das cinco primeiras aulas, os conhecimentos desenvolvidos servirão como base para o aprofundamento em administração de sistemas, monitoramento, infraestrutura e automação.

A continuidade será definida conforme o planejamento de estudos vigente, respeitando a sequência de aprendizagem.

---

## 10. Navegação

- [Página inicial](../index.md)
- [Aula 01 — Fundamentos Linux](aula-01-fundamentos-linux.md)
- [Aula 02 — Usuários, grupos e permissões](aula-02-usuarios-grupos-permissoes.md)
- [Aula 03 — Arquivos e diretórios](aula-03-arquivos-e-diretorios.md)
- [Aula 04 — Processos, serviços e pacotes](aula-04-processos-servicos-pacotes.md)
- [Aula 05 — Logs e diagnóstico](aula-05-logs-e-diagnostico.md)
- [Catálogo de chamados](../chamados/README.md)
- [Catálogo de comandos](../comandos/catalogo-de-comandos.md)
- [Base de troubleshooting](../troubleshooting/README.md)
