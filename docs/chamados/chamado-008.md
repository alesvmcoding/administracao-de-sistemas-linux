# Chamado 008 — Falhas recorrentes em servidor de aplicação

## 1. Identificação do chamado

| Campo | Informação |
|---|---|
| Chamado | 008 |
| Classificação | Incidente |
| Prioridade | P2 — Alta |
| Solicitante | Equipe de Operações |
| Responsável | Analista de Suporte Técnico |
| Servidor | LAB-LINUX-01 |
| Sistema operacional | Ubuntu Server |
| Ambiente | Laboratório |
| Status | Em investigação |

## 2. Descrição do incidente

A equipe de Operações solicitou uma investigação sobre falhas recorrentes registradas em um servidor de aplicação.

Entre 08h00 e 08h45, foram registrados eventos relacionados à conexão com banco de dados, autenticação e execução de backup, além de alertas de utilização elevada de memória e espaço reduzido em disco.

O atendimento teve como objetivo localizar os registros, preservar as evidências, classificar os eventos e elaborar um diagnóstico preliminar.

!!! info "Cenário simulado"
    Este chamado representa uma situação simulada de suporte técnico em ambiente de laboratório.

    Os eventos foram produzidos para desenvolver competências relacionadas à administração Linux, análise de logs, organização de evidências e investigação de incidentes.

## 3. Objetivos técnicos

- Identificar o servidor e o ambiente de trabalho.
- Localizar arquivos de log.
- Preservar uma cópia da evidência.
- Organizar arquivos e diretórios.
- Classificar os eventos registrados.
- Gerar relatórios individuais e consolidados.
- Validar a integridade do conteúdo.
- Identificar possíveis relações entre eventos.
- Elaborar um diagnóstico preliminar.
- Documentar as próximas ações recomendadas.

## 4. Fluxo de atendimento

```mermaid
flowchart TD
    A[Recebimento do incidente] --> B[Identificação do ambiente]
    B --> C[Localização dos logs]
    C --> D[Coleta de evidências]
    D --> E[Classificação dos eventos]
    E --> F[Geração de relatórios]
    F --> G[Validação dos resultados]
    G --> H[Comparação de arquivos]
    H --> I[Análise dos eventos]
    I --> J[Diagnóstico preliminar]
    J --> K{Causa raiz confirmada?}
    K -->|Não| L[Recomendar investigação adicional]
    K -->|Sim| M[Planejar tratativa]
    L --> N[Registrar atendimento]
    M --> N
```

---

## 5. Etapa 01 — Identificação e coleta de evidências

### 5.1. Identificação do ambiente

Comandos utilizados:

```bash
hostname
whoami
```

Resultados:

```text
LAB-LINUX-01
lab_user
```

O ambiente identificado corresponde ao servidor virtual utilizado nas atividades práticas.

### 5.2. Localização do arquivo de log

A pesquisa foi realizada a partir do diretório de trabalho do laboratório.

```bash
cd ~/lab_arquivos
find . -type f -name "*.log"
```

Resultado obtido:

```text
./logs/sistema.log
```

O arquivo sistema.log foi identificado como a fonte dos registros utilizados na investigação.

### 5.3. Preparação do diretório do chamado

Foi criada uma estrutura específica para separar as evidências dos relatórios produzidos.

Procedimento consolidado:

```bash
mkdir -p chamado-008/evidencias chamado-008/relatorios
```

Estrutura:

```text
chamado-008/
├── evidencias/
└── relatorios/
```

| Diretório | Finalidade |
|---|---|
| evidencias | Armazenar a cópia do log utilizado na investigação |
| relatorios | Armazenar os resultados das análises |

### 5.4. Preservação da evidência

A partir do diretório do chamado, foi realizada a cópia do arquivo de log.

```bash
cd ~/lab_arquivos/chamado-008
cp -p ../logs/sistema.log evidencias/
```

Posteriormente, o arquivo foi renomeado:

```bash
mv evidencias/sistema.log evidencias/sistema-original.log
```

A opção -p solicita a preservação de atributos como permissões, propriedade e timestamps, quando permitido.

!!! note "Preservação de evidências"
    O arquivo de origem foi mantido separado dos relatórios.

    A análise foi realizada sobre uma cópia do log, evitando alterações desnecessárias na fonte dos registros.

### 5.5. Validação da estrutura

```bash
ls -R ~/lab_arquivos/chamado-008
```

Estrutura inicial:

```text
chamado-008/
├── evidencias/
│   └── sistema-original.log
└── relatorios/
```

---

## 6. Etapa 02 — Classificação dos eventos

### 6.1. Conteúdo da evidência

O arquivo de log simulado utilizado no atendimento contém os seguintes registros:

```text
08:00 INFO Servidor iniciado
08:05 INFO Servico SSH iniciado
08:10 WARNING Uso de memoria elevado
08:15 ERROR Falha na conexao com banco de dados
08:20 INFO Usuario autenticado
08:25 ERROR Falha na autenticacao
08:30 WARNING Espaco em disco reduzido
08:35 INFO Backup iniciado
08:40 ERROR Falha na execucao do backup
08:45 INFO Servidor operacional
```

### 6.2. Verificação da quantidade de registros

```bash
cd ~/lab_arquivos/chamado-008
wc -l evidencias/sistema-original.log
```

Quantidade identificada:

```text
10
```

### 6.3. Inspeção inicial do conteúdo

Foram utilizados os comandos head e tail para consultar os registros iniciais e finais.

```bash
head -n 5 evidencias/sistema-original.log
tail -n 5 evidencias/sistema-original.log
```

Esses comandos permitem realizar uma inspeção inicial sem a necessidade de visualizar integralmente arquivos extensos.

### 6.4. Geração dos relatórios

Os comandos abaixo representam o procedimento consolidado para geração dos relatórios nos diretórios apropriados.

#### Relatório de erros

```bash
grep "ERROR" evidencias/sistema-original.log > relatorios/erros.txt
```

Conteúdo:

```text
08:15 ERROR Falha na conexao com banco de dados
08:25 ERROR Falha na autenticacao
08:40 ERROR Falha na execucao do backup
```

#### Relatório de alertas

```bash
grep "WARNING" evidencias/sistema-original.log > relatorios/alertas.txt
```

Conteúdo:

```text
08:10 WARNING Uso de memoria elevado
08:30 WARNING Espaco em disco reduzido
```

#### Relatório de eventos informativos

```bash
grep "INFO" evidencias/sistema-original.log > relatorios/informativos.txt
```

Conteúdo:

```text
08:00 INFO Servidor iniciado
08:05 INFO Servico SSH iniciado
08:20 INFO Usuario autenticado
08:35 INFO Backup iniciado
08:45 INFO Servidor operacional
```

### 6.5. Organização dos relatórios

Durante a execução inicial, os relatórios foram gerados no diretório de evidências.

A organização foi ajustada mediante a movimentação dos três arquivos para o diretório destinado aos resultados da investigação.

Comando executado a partir de evidencias:

```bash
mv alertas.txt erros.txt informativos.txt ../relatorios/
```

Validação:

```bash
ls
ls ../relatorios/
```

O diretório de evidências passou a manter somente o log após a remoção dos arquivos de relatório incorretos.

### 6.6. Consolidação dos eventos críticos

Para reunir os eventos ERROR e WARNING em um único relatório, foi utilizada uma expressão regular estendida.

```bash
grep -E "ERROR|WARNING" sistema-original.log
```

Resultado obtido:

```text
08:10 WARNING Uso de memoria elevado
08:15 ERROR Falha na conexao com banco de dados
08:25 ERROR Falha na autenticacao
08:30 WARNING Espaco em disco reduzido
08:40 ERROR Falha na execucao do backup
```

Após validar a saída, o resultado foi redirecionado para o diretório de relatórios.

Procedimento padronizado:

```bash
grep -E "ERROR|WARNING" sistema-original.log > ../relatorios/eventos-criticos.txt
```

!!! tip "Preservação da ordem cronológica"
    A utilização de uma única pesquisa com múltiplos padrões permite preservar a ordem dos registros no arquivo de origem.

    Pesquisas separadas, adicionadas sucessivamente ao mesmo arquivo, podem agrupar os eventos por classificação e alterar sua sequência original.

### 6.7. Validação dos relatórios

| Relatório | Registros identificados |
|---|---:|
| informativos.txt | 5 |
| alertas.txt | 2 |
| erros.txt | 3 |
| eventos-criticos.txt | 5 |

O relatório consolidado reúne os dois alertas e os três erros.

Portanto, os cinco eventos críticos não representam registros adicionais ao total de dez eventos do log original.

### 6.8. Estrutura final de referência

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

!!! note "Padronização da nomenclatura"
    Na execução registrada, o relatório consolidado foi gerado com o nome eventos_criticos.txt.

    A nomenclatura definida para a documentação é eventos-criticos.txt.

    A renomeação foi orientada, mas sua execução não consta nas evidências disponíveis.

---

## 7. Etapa 03 — Validação da integridade

### 7.1. Objetivo

Confirmar se o conteúdo da cópia utilizada como evidência corresponde ao conteúdo do arquivo de origem.

### 7.2. Comparação dos arquivos

Comando executado:

```bash
diff ~/lab_arquivos/logs/sistema.log ~/lab_arquivos/chamado-008/evidencias/sistema-original.log
```

Nenhuma diferença foi apresentada.

### 7.3. Validação do código de saída

Imediatamente após a comparação, foi executado:

```bash
echo $?
```

Resultado:

```text
0
```

### 7.4. Interpretação

| Código de saída | Significado |
|---|---|
| 0 | Nenhuma diferença encontrada |
| 1 | Diferenças encontradas |
| 2 | Erro durante a comparação |

O resultado confirmou que os conteúdos dos arquivos comparados eram idênticos no momento da verificação.

```mermaid
flowchart LR
    A[Log de origem] --> C[diff]
    B[Cópia da evidência] --> C
    C --> D{Código de saída}
    D -->|0| E[Conteúdo idêntico]
    D -->|1| F[Diferenças identificadas]
    D -->|2| G[Erro na comparação]
```

!!! warning "Limites da validação"
    O comando diff permite confirmar a igualdade do conteúdo.

    Essa comparação não comprova, isoladamente, a igualdade de todos os metadados, a autenticidade histórica dos arquivos ou a ausência de alterações anteriores à coleta.

---

## 8. Etapa 04 — Análise dos eventos

### 8.1. Distribuição dos registros

| Classificação | Quantidade | Percentual |
|---|---:|---:|
| INFO | 5 | 50% |
| WARNING | 2 | 20% |
| ERROR | 3 | 30% |
| Total | 10 | 100% |

Os eventos classificados como WARNING e ERROR representam metade dos registros analisados.

### 8.2. Linha do tempo

| Horário | Classificação | Evento |
|---|---|---|
| 08:00 | INFO | Servidor iniciado |
| 08:05 | INFO | Serviço SSH iniciado |
| 08:10 | WARNING | Uso de memória elevado |
| 08:15 | ERROR | Falha na conexão com banco de dados |
| 08:20 | INFO | Usuário autenticado |
| 08:25 | ERROR | Falha na autenticação |
| 08:30 | WARNING | Espaço em disco reduzido |
| 08:35 | INFO | Backup iniciado |
| 08:40 | ERROR | Falha na execução do backup |
| 08:45 | INFO | Servidor operacional |

### 8.3. Linha do tempo dos eventos críticos

```mermaid
flowchart TD
    A["08:10 — WARNING<br>Uso elevado de memória"]
    B["08:15 — ERROR<br>Falha na conexão com banco de dados"]
    C["08:25 — ERROR<br>Falha na autenticação"]
    D["08:30 — WARNING<br>Espaço reduzido em disco"]
    E["08:40 — ERROR<br>Falha na execução do backup"]

    A --> B --> C --> D --> E

    classDef warning fill:#fff3cd,stroke:#d97706,color:#333
    classDef error fill:#f8d7da,stroke:#dc2626,color:#333

    class A,D warning
    class B,C,E error
```

### 8.4. Falhas identificadas

| Falha | Possível impacto | Impacto confirmado? |
|---|---|---|
| Conexão com banco de dados | Indisponibilidade de funcionalidades dependentes do banco | Não |
| Autenticação | Dificuldade de acesso a sistemas ou serviços | Não |
| Execução de backup | Comprometimento da rotina de proteção de dados | Não |

Os impactos apresentados são possibilidades técnicas. O log não contém informações suficientes para determinar a extensão dos impactos.

### 8.5. Alertas identificados

| Recurso | Condição registrada |
|---|---|
| Memória | Utilização elevada |
| Armazenamento | Espaço disponível reduzido |

Os registros não apresentam valores quantitativos de utilização de memória ou armazenamento.

Portanto, não foi possível determinar a gravidade exata dessas condições.

---

## 9. Diagnóstico preliminar

### 9.1. Correlação entre armazenamento e backup

Durante a análise, foi identificada uma sequência de eventos que pode indicar uma relação entre o espaço reduzido em disco e a falha na execução do backup.

```mermaid
flowchart TD
    A["08:30 — Espaço reduzido em disco"]
    B["08:35 — Backup iniciado"]
    C["08:40 — Falha na execução do backup"]
    D["Hipótese: armazenamento insuficiente"]
    E{Causa confirmada?}
    F[Verificar destino do backup]
    G[Verificar capacidade disponível]
    H[Analisar logs específicos]

    A --> B --> C --> D --> E
    E -->|Não| F
    F --> G --> H
```

A sequência cronológica demonstra que o alerta de armazenamento ocorreu antes do início e da falha do backup.

Entretanto, não foi confirmado:

- Se o backup utilizava o armazenamento afetado.
- Se o espaço disponível era insuficiente para concluir a operação.
- Se existiam problemas de permissões.
- Se o destino do backup estava disponível.
- Se a falha estava relacionada a outro componente.

!!! warning "Correlação não comprova causalidade"
    A proximidade temporal entre dois eventos permite levantar hipóteses, mas não é suficiente para confirmar a causa raiz de um incidente.

### 9.2. Matriz de investigação

| Evidência | Hipótese técnica | Verificação recomendada |
|---|---|---|
| Uso elevado de memória | Consumo excessivo por processos | Analisar utilização de memória e processos |
| Falha de conexão com banco | Indisponibilidade ou problema de conectividade | Validar serviço, rede e logs da aplicação |
| Falha de autenticação | Problema de credenciais, permissões ou serviço de autenticação | Analisar registros específicos de acesso |
| Espaço reduzido em disco | Capacidade de armazenamento comprometida | Verificar sistemas de arquivos e pontos de montagem |
| Falha na execução do backup | Problema de armazenamento, acesso ou execução | Analisar destino e logs específicos do backup |

As hipóteses apresentadas são possibilidades de investigação, não causas confirmadas.

### 9.3. Resultado do diagnóstico

| Item | Resultado |
|---|---|
| Falhas identificadas | Sim |
| Alertas identificados | Sim |
| Conteúdo da evidência validado | Sim |
| Hipóteses levantadas | Sim |
| Causa raiz confirmada | Não |
| Ações corretivas executadas | Não |
| Normalização dos serviços confirmada | Não |

---

## 10. Próximas ações recomendadas

### 10.1. Verificação de memória

Comandos recomendados:

```bash
free -h
top
```

Objetivos:

- Identificar a utilização atual de memória.
- Verificar a memória disponível.
- Identificar processos com consumo elevado.
- Consultar registros históricos, quando disponíveis.

### 10.2. Verificação de armazenamento

Comandos recomendados:

```bash
df -h
df -h /
```

Objetivos:

- Identificar sistemas de arquivos com utilização elevada.
- Verificar a capacidade disponível.
- Identificar o ponto de montagem utilizado pelo backup.
- Comparar a capacidade disponível com o volume necessário para a operação.

### 10.3. Investigação do backup

- Identificar a ferramenta responsável pelo backup.
- Consultar os logs específicos da execução.
- Verificar o diretório ou armazenamento de destino.
- Validar as permissões necessárias.
- Verificar a disponibilidade do destino.
- Identificar o motivo registrado para a falha.
- Avaliar a possibilidade de reprocessamento.

!!! danger "Reprocessamento em ambiente corporativo"
    A execução manual de um backup deve ser realizada somente após a validação da capacidade disponível, das condições operacionais, dos possíveis impactos e da autorização necessária.

### 10.4. Investigação do banco de dados

- Identificar o serviço de banco de dados utilizado.
- Validar a disponibilidade do serviço.
- Verificar a conectividade entre a aplicação e o banco.
- Consultar os registros específicos da aplicação e do banco.
- Investigar possíveis falhas de configuração ou autenticação.

### 10.5. Investigação da autenticação

- Identificar o serviço responsável pela autenticação.
- Consultar os registros de acesso.
- Verificar a disponibilidade do serviço.
- Investigar possíveis problemas de credenciais ou permissões.
- Validar se ocorreram novas falhas após o evento registrado.

!!! info "Escopo do atendimento"
    As verificações desta seção representam recomendações para continuidade da investigação.

    Não foram executadas como parte da análise do Chamado 008.

---

## 11. Registro técnico do atendimento

### Descrição do incidente

Entre 08h00 e 08h45, foram registrados eventos de falha no servidor LAB-LINUX-01, relacionados à conexão com banco de dados, autenticação e execução de backup, além de alertas de utilização elevada de memória e espaço reduzido em disco.

### Atividades realizadas

Realizada a localização e coleta do arquivo de log, preservando uma cópia para análise.

Os registros foram classificados em eventos informativos, alertas e erros, com a geração de relatórios individuais e um relatório consolidado de eventos críticos.

Foi realizada a comparação entre o arquivo de origem e a cópia da evidência, confirmando a igualdade de seus conteúdos no momento da verificação.

### Evidências encontradas

- Cinco eventos informativos.
- Dois alertas relacionados à memória e ao armazenamento.
- Três erros relacionados ao banco de dados, autenticação e backup.

### Diagnóstico preliminar

Identificada uma possível relação entre o alerta de espaço reduzido em disco e a falha na execução do backup.

Entretanto, são necessárias verificações adicionais para confirmar a causa raiz.

### Próximas ações recomendadas

- Verificar a utilização de memória e armazenamento.
- Identificar o destino do backup e sua capacidade disponível.
- Analisar os logs específicos do processo de backup.
- Validar a conectividade com o banco de dados.
- Investigar as falhas de autenticação.
- Avaliar a possibilidade de reprocessamento após as verificações necessárias e mediante autorização.

### Status do incidente

**Em investigação.**

O último registro informa que o servidor estava operacional às 08h45.

Entretanto, não foram identificadas evidências suficientes para confirmar a resolução das falhas registradas.

---

## 12. Troubleshooting durante o atendimento

### 12.1. Relatórios gerados no diretório incorreto

**Problema:** arquivos de análise armazenados junto à evidência.

**Tratativa executada:**

```bash
mv alertas.txt erros.txt informativos.txt ../relatorios/
```

**Resultado:** separação entre a evidência e os relatórios produzidos.

### 12.2. Expressão regular incorreta

**Problema:** interpretação do operador | pelo shell.

Comando incorreto:

```bash
grep -E {ERROR|WARNING} sistema-original.log
```

Comando correto:

```bash
grep -E "ERROR|WARNING" sistema-original.log
```

**Resultado:** identificação dos cinco eventos críticos.

### 12.3. Redirecionamento para diretório

**Problema:**

```text
Is a directory
```

O redirecionamento foi realizado inicialmente para um diretório, sem informar o nome do arquivo de destino.

Procedimento correto:

```bash
grep -E "ERROR|WARNING" sistema-original.log > ../relatorios/eventos-criticos.txt
```

### 12.4. Relatório vazio

**Problema:** criação de um arquivo sem conteúdo após uma pesquisa incorreta.

**Tratativa:**

- Identificação do arquivo vazio.
- Remoção do relatório incorreto.
- Validação da pesquisa sem redirecionamento.
- Geração do relatório com a expressão regular adequada.

### 12.5. Parâmetro incorreto na contagem de linhas

Comando incorreto:

```bash
wc -n eventos-criticos.txt
```

Comando correto:

```bash
wc -l eventos-criticos.txt
```

**Resultado:** identificação dos cinco registros esperados.

### 12.6. Listagem recursiva

A documentação do comando foi consultada para identificar o parâmetro adequado.

```bash
ls --help
```

Posteriormente, foi realizada a validação recursiva:

```bash
ls -R
```

**Resultado:** confirmação da organização dos arquivos e diretórios do chamado.

[Consultar base de troubleshooting](../troubleshooting/README.md)

---

## 13. Comandos utilizados

| Comando | Aplicação no atendimento |
|---|---|
| hostname | Identificação do servidor |
| whoami | Identificação do usuário |
| cd | Navegação entre diretórios |
| ls | Listagem e validação da estrutura |
| find | Localização do arquivo de log |
| mkdir | Criação dos diretórios |
| cp -p | Cópia da evidência com solicitação de preservação de atributos |
| mv | Movimentação e renomeação de arquivos |
| rm | Exclusão de relatórios incorretos |
| head | Inspeção dos registros iniciais |
| tail | Inspeção dos registros finais |
| cat | Visualização dos relatórios |
| grep | Classificação e pesquisa de eventos |
| grep -E | Pesquisa com múltiplos padrões |
| wc -l | Contagem de linhas |
| diff | Comparação do conteúdo dos arquivos |
| echo $? | Consulta do código de saída |
| ls --help | Consulta à documentação do comando |

[Consultar catálogo completo de comandos](../comandos/catalogo-de-comandos.md)

## 14. Boas práticas aplicadas

- Separação entre evidências e relatórios.
- Preservação do arquivo de origem.
- Utilização de privilégios mínimos.
- Validação de arquivos antes de operações de exclusão.
- Pesquisa textual antes do redirecionamento.
- Preservação da sequência original dos eventos.
- Padronização de nomes de arquivos.
- Validação da estrutura de diretórios.
- Comparação do conteúdo das evidências.
- Consulta à documentação dos comandos.
- Separação entre fatos e hipóteses.
- Registro das limitações da investigação.
- Não execução de ações corretivas sem diagnóstico e autorização.
- Não encerramento do incidente sem confirmação da resolução.

## 15. Considerações sobre as evidências

Durante o desenvolvimento do laboratório, o ambiente virtual foi reconstruído em outro computador.

A estrutura funcional, os arquivos e os registros simulados necessários para continuidade do atendimento foram restabelecidos.

Os timestamps, identificadores e demais registros históricos da instalação anterior não foram integralmente recuperados.

A documentação reúne procedimentos consolidados, resultados efetivamente registrados e recomendações técnicas para continuidade da investigação.

## 16. Resultado do atendimento

A etapa de coleta, organização, classificação e análise preliminar dos registros foi concluída.

Foram identificados três erros e dois alertas, com a geração de relatórios técnicos e a validação da igualdade de conteúdo entre o log de origem e a cópia da evidência.

Foi levantada uma hipótese relacionada ao armazenamento e à falha do backup, sem confirmação da causa raiz.

O atendimento demonstrou a aplicação de conhecimentos de administração Linux em um processo estruturado de investigação de incidentes.

!!! success "Resultado da investigação inicial"
    Coleta, classificação e documentação dos eventos concluídas.

!!! warning "Situação do incidente"
    Incidente em investigação, aguardando verificações complementares.

## 17. Vínculo com a aula

Este chamado integra a Aula 03 — Arquivos e diretórios.

Os conhecimentos aplicados envolvem manipulação de arquivos, pesquisa de conteúdo, expressões regulares, redirecionamentos, comparação de arquivos, preservação de evidências e diagnóstico preliminar.

[Consultar Aula 03 — Arquivos e diretórios](../aulas/aula-03-arquivos-e-diretorios.md)

---

## Navegação

- [Página inicial](../index.md)
- [Catálogo de chamados](README.md)
- [Chamado anterior — 007](chamado-007.md)
- [Aula 03 — Arquivos e diretórios](../aulas/aula-03-arquivos-e-diretorios.md)
- [Catálogo de comandos](../comandos/catalogo-de-comandos.md)
- [Base de troubleshooting](../troubleshooting/README.md)

---

**Administração de Sistemas Linux — Da teoria à prática.**
