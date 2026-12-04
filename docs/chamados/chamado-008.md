# Chamado 008 — Falhas recorrentes em servidor de aplicação

## 1. Identificação

- Servidor: `LAB-LINUX-01` (Ubuntu Server — ambiente de laboratório).
- Categoria: Administração Linux — Arquivos, logs e investigação de incidentes.
- Tipo: Incidente simulado (Prioridade `P2 — Alta`, Solicitante: Equipe de Operações).
- Status do incidente: Em investigação.
- Status documental: Parcialmente recuperado.

## 2. Vínculo com a aula

[Aula 03 — Arquivos e diretórios](../aulas/aula-03-arquivos-e-diretorios.md)

**Módulos relacionados:**

- Módulo 01 — Navegação e manipulação de arquivos.
- Módulo 02 — Pesquisa de arquivos.
- Módulo 03 — Visualização e manipulação de conteúdo.

## 3. Cenário

A Equipe de Operações solicitou uma investigação sobre falhas recorrentes registradas em um servidor de aplicação (`LAB-LINUX-01`). Entre 08h00 e 08h45, foram registrados eventos relacionados à conexão com banco de dados, autenticação e execução de backup, além de alertas de utilização elevada de memória e espaço reduzido em disco.

O atendimento teve como objetivo localizar os registros, preservar uma cópia íntegra da evidência, classificar os eventos em relatórios padronizados, elaborar um diagnóstico preliminar separando fatos de hipóteses e documentar as próximas ações recomendadas sem encerrar o incidente sem comprovação da normalização.

!!! info "Cenário simulado"
    Este chamado representa uma situação simulada de suporte técnico em ambiente de laboratório para desenvolver competências em análise de logs, organização de evidências e investigação estruturada de incidentes.

## 4. Requisitos

- Identificar o servidor e o usuário conectados (`hostname`, `whoami`).
- Localizar arquivos de log em `~/lab_arquivos` com `find`.
- Criar estrutura separada para evidências e relatórios (`evidencias/` e `relatorios/`).
- Preservar cópia do log original (`sistema-original.log`) sem alterar a origem.
- Classificar todos os eventos (`INFO`, `WARNING`, `ERROR`) e gerar relatório consolidado de eventos críticos preservando a ordem cronológica.
- Validar a quantidade de registros (`wc -l`) e a igualdade de conteúdo da evidência (`diff` e `echo $?`).
- Elaborar linha do tempo, diagnóstico preliminar e recomendações técnicas para continuidade da investigação.

## 5. Procedimento técnico de referência

### 5.1. Etapa 01 — Identificação e coleta de evidências

```bash
hostname
whoami
cd ~/lab_arquivos
find . -type f -name "*.log"
mkdir -p chamado-008/evidencias chamado-008/relatorios
cd ~/lab_arquivos/chamado-008
cp -p ../logs/sistema.log evidencias/
mv evidencias/sistema.log evidencias/sistema-original.log
ls -R ~/lab_arquivos/chamado-008
```

Estrutura de organização definida para o atendimento:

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

!!! note "Preservação de evidências"
    A opção `-p` do `cp` solicita a preservação de permissões, propriedade e timestamps, quando permitido. Toda a análise foi realizada sobre a cópia em `evidencias/`, mantendo o arquivo original intacto.

### 5.2. Etapa 02 — Inspeção e classificação dos eventos

Conteúdo do log simulado analisado (`evidencias/sistema-original.log`):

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

Procedimento consolidado de contagem, inspeção inicial e geração dos relatórios:

```bash
cd ~/lab_arquivos/chamado-008
wc -l evidencias/sistema-original.log
head -n 5 evidencias/sistema-original.log
tail -n 5 evidencias/sistema-original.log

grep "ERROR" evidencias/sistema-original.log > relatorios/erros.txt
grep "WARNING" evidencias/sistema-original.log > relatorios/alertas.txt
grep "INFO" evidencias/sistema-original.log > relatorios/informativos.txt
grep -E "ERROR|WARNING" evidencias/sistema-original.log > relatorios/eventos-criticos.txt
```

!!! tip "Preservação da ordem cronológica"
    Utilizar uma única pesquisa com múltiplos padrões (`grep -E "ERROR|WARNING"`) preserva a ordem original dos registros do arquivo de origem, evitando agrupamentos artificiais por tipo de evento.

### 5.3. Etapa 03 — Análise dos eventos e diagnóstico preliminar

| Classificação | Quantidade | Percentual |
|---|---:|---:|
| `INFO` | 5 | 50% |
| `WARNING` | 2 | 20% |
| `ERROR` | 3 | 30% |
| **Total** | **10** | **100%** |

Linha do tempo dos eventos críticos:

```mermaid
flowchart TD
    A["08:10 — WARNING<br>Uso elevado de memória"] --> B["08:15 — ERROR<br>Falha na conexão com banco de dados"]
    B --> C["08:25 — ERROR<br>Falha na autenticação"]
    C --> D["08:30 — WARNING<br>Espaço reduzido em disco"]
    D --> E["08:40 — ERROR<br>Falha na execução do backup"]
```

Correlação identificada e matriz de investigação:

| Evidência | Hipótese técnica | Verificação recomendada (próximas ações) |
|---|---|---|
| Uso elevado de memória (`08:10`) | Consumo excessivo por processos | Analisar utilização de memória e processos (`free -h`, `top`) |
| Falha de conexão com banco (`08:15`) | Indisponibilidade ou problema de conectividade | Validar serviço, rede e logs específicos da aplicação e do banco |
| Falha de autenticação (`08:25`) | Problema de credenciais, permissões ou serviço | Analisar registros específicos de autenticação e acesso |
| Espaço reduzido em disco (`08:30`) | Capacidade de armazenamento comprometida | Verificar sistemas de arquivos e pontos de montagem (`df -h`) |
| Falha na execução do backup (`08:40`) | Armazenamento insuficiente, permissão ou destino indisponível | Identificar destino do backup, capacidade disponível e logs específicos |

!!! warning "Correlação não comprova causalidade"
    A proximidade temporal entre o alerta de espaço reduzido (`08:30`), o início (`08:35`) e a falha do backup (`08:40`) permite levantar uma hipótese técnica, mas não comprova causa raiz. O registro final (`08:45 INFO Servidor operacional`) tampouco comprova a normalização de banco, autenticação e backup; portanto, o incidente permanece **Em investigação**.

### 5.4. Finalidade dos comandos

| Comando | Finalidade |
|---|---|
| `hostname` / `whoami` | Identificar o servidor (`LAB-LINUX-01`) e o usuário (`lab_user`) |
| `find . -type f -name "*.log"` | Localizar o arquivo de log na estrutura do laboratório |
| `mkdir -p` | Criar os diretórios `evidencias/` e `relatorios/` |
| `cp -p` | Copiar a evidência solicitando preservação de atributos |
| `mv` | Renomear a evidência e organizar relatórios no diretório correto |
| `head` / `tail` | Inspecionar rapidamente registros iniciais e finais |
| `grep` / `grep -E` | Classificar eventos e consolidar alertas e erros mantendo a ordem cronológica |
| `wc -l` | Validar a quantidade de registros nos relatórios gerados |
| `diff` / `echo $?` | Confirmar igualdade de conteúdo entre o log de origem e a cópia da evidência |
| `ls -R` / `ls --help` | Validar recursivamente a estrutura final e consultar opções do comando |

### 5.5. Fluxo do atendimento

```mermaid
flowchart TD
    A["Recebimento do incidente"] --> B["Identificação do ambiente"]
    B --> C["Localização dos logs"]
    C --> D["Coleta de evidências"]
    D --> E["Classificação dos eventos"]
    E --> F["Geração de relatórios"]
    F --> G["Validação dos resultados"]
    G --> H["Comparação de arquivos"]
    H --> I["Análise dos eventos"]
    I --> J["Diagnóstico preliminar"]
    J --> K{"Causa raiz confirmada?"}
    K -->|Não| L["Recomendar investigação adicional"]
    K -->|Sim| M["Planejar tratativa"]
    L --> N["Registrar atendimento"]
    M --> N
```

## 6. Validação

Contagem dos relatórios gerados:

```bash
wc -l relatorios/*.txt
```

| Relatório | Registros identificados |
|---|---:|
| `informativos.txt` | 5 |
| `alertas.txt` | 2 |
| `erros.txt` | 3 |
| `eventos-criticos.txt` | 5 |

*(O total somado de 15 linhas inclui os 5 registros críticos consolidados em `eventos-criticos.txt`, já presentes em `alertas.txt` e `erros.txt`.)*

Validação da igualdade de conteúdo entre origem e evidência:

```bash
diff ~/lab_arquivos/logs/sistema.log ~/lab_arquivos/chamado-008/evidencias/sistema-original.log
echo $?
```

```mermaid
flowchart LR
    A["Log de origem"] --> C["diff"]
    B["Cópia da evidência"] --> C
    C --> D{"Código de saída"}
    D -->|0| E["Conteúdo idêntico"]
    D -->|1| F["Diferenças identificadas"]
    D -->|2| G["Erro na comparação"]
```

Resultado registrado no laboratório: código de saída `0` (nenhuma diferença de conteúdo no momento da verificação).

!!! warning "Limites da validação"
    O `diff` confirma igualdade de conteúdo entre os arquivos comparados, mas não comprova isoladamente a preservação de todos os metadados nem a autenticidade histórica anterior à coleta.

## 7. Informações recuperadas

| Informação | Registro |
|---|---|
| Servidor e usuário | `LAB-LINUX-01` / `lab_user` |
| Origem do log | `./logs/sistema.log` (10 registros: `5 INFO`, `2 WARNING`, `3 ERROR`) |
| Relatórios produzidos | 4 (`informativos.txt`, `alertas.txt`, `erros.txt`, `eventos-criticos.txt`) |
| Padronização de nome | Na execução inicial, o consolidado foi salvo como `eventos_criticos.txt`, sendo orientada padronização para `eventos-criticos.txt` |
| Igualdade de conteúdo (`diff` / `$?`) | Confirmada (`0`) |
| Causa raiz | Não confirmada (hipótese principal: relação entre espaço reduzido em disco e falha do backup) |
| Ações corretivas executadas | Nenhuma (apenas recomendações técnicas de investigação complementar) |
| Status final do incidente | **Em investigação** |

## 8. Troubleshooting

### 8.1. Relatórios gerados no diretório incorreto

**Sintoma**

Arquivos de análise gravados dentro de `evidencias/` junto ao log original.

**Diagnóstico**

```bash
ls -R ~/lab_arquivos/chamado-008
```

**Solução / Orientação técnica**

```bash
cd ~/lab_arquivos/chamado-008/evidencias
mv alertas.txt erros.txt informativos.txt ../relatorios/
```

**Aprendizado**

Confirmar o diretório atual (`pwd`) e manter evidências estritamente separadas de relatórios derivados.

### 8.2. Expressão regular interpretada pelo shell (`grep -E {ERROR|WARNING}`)

**Sintoma**

Erro `command not found` porque o operador `|` fora de aspas foi interpretado como pipe pelo shell.

**Solução / Orientação técnica**

```bash
grep -E "ERROR|WARNING" sistema-original.log
```

**Aprendizado**

Proteger sempre expressões regulares com aspas ao combinar alternativas com `|`.

### 8.3. Redirecionamento para diretório (`Is a directory`) e relatório vazio

**Sintoma**

Erro `Is a directory` ao redirecionar para `../relatorios/` sem nome de arquivo, ou arquivo vazio após padrão incorreto.

**Diagnóstico**

```bash
ls -l ../relatorios/
wc -l ../relatorios/eventos-criticos.txt
```

**Solução / Orientação técnica**

Remover eventual relatório vazio incorreto, testar o `grep` sem redirecionamento e gravar informando o caminho completo do arquivo:

```bash
grep -E "ERROR|WARNING" sistema-original.log > ../relatorios/eventos-criticos.txt
```

**Aprendizado**

Testar sempre o filtro no terminal antes de redirecionar para arquivo.

### 8.4. Parâmetro incorreto na contagem de linhas (`wc -n`) e consulta de ajuda (`ls --help`)

**Sintoma**

Opção inválida ao executar `wc -n eventos-criticos.txt` e dúvida sobre a opção de listagem recursiva no `ls`.

**Solução / Orientação técnica**

```bash
wc -l eventos-criticos.txt
ls --help
ls -R
```

**Aprendizado**

Consultar `--help` ou `man` sempre que houver dúvida sobre parâmetros evita erros de sintaxe e acelera o atendimento.

## 9. Critérios de validação técnica

| Requisito | Resultado esperado |
|---|---|
| Identificação do ambiente | `LAB-LINUX-01` e `lab_user` confirmados |
| Preservação de evidência | Cópia `evidencias/sistema-original.log` separada dos relatórios |
| Classificação completa | 5 `INFO`, 2 `WARNING`, 3 `ERROR` e 5 eventos críticos em ordem cronológica |
| Igualdade de conteúdo | `diff` sem diferenças e `echo $?` retornando `0` |
| Diagnóstico rigoroso | Separação clara entre evidências, hipóteses e causa raiz não confirmada |
| Status adequado | Incidente mantido como `Em investigação` com próximas ações documentadas |

## 10. Conhecimentos relacionados

- Navegação e organização de arquivos e diretórios.
- Pesquisa de arquivos com `find`.
- Visualização, contagem e pesquisa textual com `head`, `tail`, `cat`, `wc` e `grep`.
- Expressões regulares estendidas (`grep -E`).
- Pipes, redirecionamentos e prevenção de sobrescrita/duplicação.
- Comparação de arquivos (`diff`) e interpretação de códigos de saída (`$?`).
- Preservação de evidências e elaboração de diagnóstico preliminar.

## 11. Aprendizados técnicos

### 11.1. Evolução do conhecimento

| Conhecimento | Aprendizado |
|---|---|
| Organização de evidências | Separação rígida entre fonte original, cópia de evidência e relatórios |
| Expressões regulares | Uso de `grep -E "ERROR\|WARNING"` para preservar ordem cronológica |
| Validação de integridade | Uso imediato de `diff` seguido de `echo $?` e compreensão dos limites de metadados |
| Investigação técnica | Não confundir correlação temporal com causa raiz nem encerrar incidente sem validação |

### 11.2. Aplicação em ambientes corporativos

- Triagem inicial de incidentes críticos (`P1`/`P2`) em servidores de aplicação.
- Coleta organizada de evidências para escalonamento a equipes N2/N3, banco de dados ou segurança.
- Elaboração de registros técnicos objetivos diferenciando fatos comprovados de hipóteses.

### 11.3. Boas práticas

- Preservar sempre o arquivo de origem e trabalhar sobre uma cópia em diretório dedicado.
- Testar comandos de filtro antes de redirecionar para arquivos de relatório.
- Não executar reprocessamento manual de backup ou ações corretivas sem diagnóstico, verificação de capacidade e autorização.
- Manter padronização rigorosa de nomes (`kebab-case`).

## 12. Observação documental

Durante o desenvolvimento do laboratório da Aula 03, o ambiente virtual foi reconstruído em outro computador. A estrutura funcional, os arquivos e os registros simulados necessários para continuidade do atendimento foram restabelecidos, porém timestamps e identificadores históricos da instalação anterior não foram integralmente recuperados.

A documentação reúne procedimentos consolidados, resultados efetivamente registrados (contagens e retorno `0` no `diff`) e recomendações técnicas para continuidade da investigação (não executadas como correções neste chamado).

---

## 13. Navegação

- [Página inicial](../index.md)
- [Aula 03 — Arquivos e diretórios](../aulas/aula-03-arquivos-e-diretorios.md)
- [Catálogo de chamados](README.md)
- [Chamado anterior — 007](chamado-007.md)
- [Próximo chamado — 009](chamado-009.md)
- [Catálogo de comandos](../comandos/catalogo-de-comandos.md)
- [Base de troubleshooting](../troubleshooting/README.md)
