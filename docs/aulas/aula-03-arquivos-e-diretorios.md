# Aula 03 — Arquivos e diretórios

> Trilha de aprendizado: Administração de Sistemas Linux  
> Ambiente: Ubuntu Server (LAB-LINUX-01)  
> Metodologia: teoria, laboratório e simulação de chamados  
> Status: Concluída

## Índice

- [1. Objetivo](#1-objetivo)
- [2. Módulo 01 — Navegação e manipulação de arquivos](#2-módulo-01--navegação-e-manipulação-de-arquivos)
- [3. Módulo 02 — Pesquisa de arquivos](#3-módulo-02--pesquisa-de-arquivos)
- [4. Módulo 03 — Visualização e manipulação de conteúdo](#4-módulo-03--visualização-e-manipulação-de-conteúdo)
- [5. Pipes, redirecionamentos e comparação de arquivos](#5-pipes-redirecionamentos-e-comparação-de-arquivos)
- [6. Laboratório prático — Análise de logs](#6-laboratório-prático--análise-de-logs)
- [7. Troubleshooting](#7-troubleshooting)
- [8. Atividades práticas](#8-atividades-práticas)
- [9. Competências desenvolvidas](#9-competências-desenvolvidas)
- [10. Evolução do aprendizado](#10-evolução-do-aprendizado)
- [11. Consolidação do aprendizado](#11-consolidação-do-aprendizado)
- [12. Observação documental](#12-observação-documental)
- [13. Próxima aula](#13-próxima-aula)
- [14. Navegação](#14-navegação)

---

## 1. Objetivo

Desenvolver competências fundamentais para gerenciar arquivos e diretórios, localizar recursos, pesquisar e filtrar conteúdo textual, utilizar pipes e redirecionamentos, validar integridade de arquivos e preservar evidências técnicas durante investigações de incidentes em servidores Linux.

Grande parte das atividades realizadas por administradores de sistemas e analistas de suporte envolve a localização de arquivos, análise de configurações, manipulação de logs, organização de informações e coleta de evidências técnicas.

### 1.1. Escopo da aula

- Compreender caminhos absolutos e relativos e navegar pela estrutura de diretórios.
- Criar, copiar, movimentar e excluir arquivos e diretórios com segurança.
- Localizar arquivos utilizando pesquisa direta (`find`) e indexada (`locate` / `plocate`).
- Visualizar, contabilizar e pesquisar conteúdo com `cat`, `less`, `head`, `tail`, `wc` e `grep` (incluindo expressões regulares estendidas).
- Utilizar pipes (`|`), redirecionamentos (`>`, `>>`, `2>`) e comparação de arquivos (`diff` e `$?`).
- Organizar evidências, classificar registros de eventos, elaborar diagnóstico preliminar e documentar atendimentos técnicos.

### 1.2. Ambiente utilizado

| Recurso | Configuração |
|---|---|
| Sistema operacional | Ubuntu Server |
| Virtualização | Oracle VirtualBox |
| Hostname | `LAB-LINUX-01` |
| Usuário administrativo | `lab_user` |
| Acesso remoto | OpenSSH |
| Diretório de trabalho | `/home/lab_user/lab_arquivos` |

!!! info "Continuidade do laboratório"
    Durante o desenvolvimento desta aula, o ambiente virtual foi reconstruído em outro computador.

    A estrutura funcional dos exercícios foi restabelecida, permitindo a continuidade das atividades. Os identificadores, timestamps e registros históricos da instalação anterior não foram integralmente recuperados.

---

## 2. Módulo 01 — Navegação e manipulação de arquivos

### 2.1. Caminhos absolutos e relativos

Um **caminho absoluto** identifica a localização de um recurso a partir do diretório raiz do sistema (`/`):

```text
/home/lab_user/lab_arquivos/relatorios/status.txt
```

Um **caminho relativo** identifica a localização de um recurso considerando o diretório de trabalho atual:

```text
relatorios/status.txt
```

| Referência | Significado |
|---|---|
| `/` | Diretório raiz |
| `~` | Diretório pessoal do usuário |
| `.` | Diretório atual |
| `..` | Diretório pai |
| `-` | Diretório anterior, quando utilizado com `cd` |

### 2.2. Navegação e listagem de arquivos

```bash
pwd
cd /etc
cd /var/log
cd ..
cd ~
cd -
```

| Comando | Finalidade |
|---|---|
| `pwd` | Exibir o diretório atual |
| `cd /etc` | Acessar um caminho absoluto |
| `cd ..` | Retornar ao diretório pai |
| `cd ~` | Acessar o diretório pessoal |
| `cd -` | Retornar ao diretório de trabalho anterior |

!!! warning "Atenção à sintaxe"
    O comando `cd -` exige um espaço entre o nome do comando e o argumento. A utilização de `cd-` resulta em erro de comando não encontrado.

Listagem de arquivos e diretórios:

```bash
ls
ls -l
ls -la
ls -lh
ls -R
ls -ld /opt
```

| Opção | Finalidade |
|---|---|
| `-l` | Exibir informações detalhadas |
| `-a` | Incluir arquivos ocultos |
| `-h` | Exibir tamanhos em formato legível |
| `-R` | Listar diretórios recursivamente |
| `-d` | Exibir informações do próprio diretório |
| `-t` | Ordenar por data de modificação |
| `-S` | Ordenar por tamanho |
| `-r` | Inverter a ordem da listagem |

Exemplo ilustrativo de saída do comando `ls -l`:

```text
drwxr-xr-x  diretorio
-rw-r--r--  arquivo.txt
lrwxrwxrwx  link
```

O primeiro caractere identifica o tipo do recurso:

| Identificador | Tipo |
|---|---|
| `d` | Diretório |
| `-` | Arquivo regular |
| `l` | Link simbólico |
| `b` | Dispositivo de bloco |
| `c` | Dispositivo de caractere |
| `s` | Socket |
| `p` | Pipe nomeado |

### 2.3. Criação, cópia, movimentação e exclusão

#### Criação de diretórios e arquivos

```bash
mkdir ~/lab_arquivos
cd ~/lab_arquivos
mkdir -p relatorios logs backups
touch relatorios/status.txt
echo "Servidor operacional" > relatorios/status.txt
cat relatorios/status.txt
```

A opção `-p` permite criar diretórios intermediários quando necessário e evita erro caso o diretório já exista. O comando `touch` cria um arquivo vazio quando ele não existe ou atualiza seus timestamps de acesso e modificação quando já existe.

Estrutura criada:

```text
lab_arquivos/
├── backups/
├── logs/
└── relatorios/
```

#### Cópia de arquivos e diretórios (`cp`)

```bash
cp relatorios/status.txt backups/
cp -p relatorios/status.txt backups/status.bak
cp -r relatorios backups/
```

| Opção | Finalidade |
|---|---|
| `-r` | Copiar diretórios recursivamente |
| `-p` | Preservar modo, propriedade e timestamps, quando permitido |
| `-i` | Solicitar confirmação antes de sobrescrever |
| `-v` | Exibir informações sobre a operação |

!!! note "Preservação de atributos"
    A opção `-p` solicita a preservação de determinados atributos do arquivo. A igualdade de conteúdo e dos metadados deve ser validada separadamente quando necessário.

#### Movimentação e renomeação (`mv`)

```bash
# Movimentação
mv relatorios/incidente.txt logs/

# Renomeação
mv backups/status.txt backups/status.bak

# Movimentação de múltiplos arquivos (o destino deve ser um diretório existente)
mv arquivo1.txt arquivo2.txt arquivo3.txt destino/
```

#### Exclusão segura (`rm` e `rmdir`)

```bash
rm arquivo.txt
rm -i arquivo.txt
rmdir diretorio
rm -r diretorio
```

| Comando | Comportamento |
|---|---|
| `rm` | Remove arquivos |
| `rm -i` | Solicita confirmação antes de excluir |
| `rm -r` | Remove diretórios e seus conteúdos |
| `rm -f` | Força a operação sem solicitar confirmação |
| `rmdir` | Remove somente diretórios vazios |

!!! danger "Operações destrutivas"
    A combinação `rm -rf` pode remover diretórios e arquivos sem confirmação. Antes de excluir qualquer recurso, confirme o caminho, o conteúdo e a necessidade da operação. Sempre que possível, utilize alternativas menos abrangentes, como `rm -i` e `rmdir`.

### 2.4. Validação após alterações

```bash
pwd
ls -la
ls -R ~/lab_arquivos
```

```mermaid
flowchart TD
    A["Identificar diretório atual"] --> B["Verificar arquivos de origem"]
    B --> C["Confirmar destino"]
    C --> D["Executar operação"]
    D --> E["Validar resultado"]
    E --> F{"Resultado correto?"}
    F -->|Sim| G["Documentar atividade"]
    F -->|Não| H["Investigar inconsistência"]
    H --> B
```

---

## 3. Módulo 02 — Pesquisa de arquivos

### 3.1. Comando `find`

O comando `find` pesquisa arquivos e diretórios diretamente na estrutura do sistema de arquivos.

```bash
find CAMINHO CRITERIOS
```

| Critério | Finalidade |
|---|---|
| `-name` | Pesquisar pelo nome, diferenciando maiúsculas e minúsculas |
| `-iname` | Pesquisar pelo nome, ignorando maiúsculas e minúsculas |
| `-type f` | Pesquisar arquivos regulares |
| `-type d` | Pesquisar diretórios |
| `-type l` | Pesquisar links simbólicos |
| `-user` | Pesquisar pelo proprietário |
| `-group` | Pesquisar pelo grupo |
| `-empty` | Pesquisar recursos vazios |
| `-size` | Pesquisar pelo tamanho |
| `-mtime` | Pesquisar pela data de modificação em períodos de 24 horas |
| `-mmin` | Pesquisar pela data de modificação em minutos |
| `-maxdepth` | Limitar a profundidade da pesquisa |

Exemplos práticos:

```bash
# Por nome e extensão (proteger padrões com aspas)
find ~/lab_arquivos -type f -name "status.txt"
find ~/lab_arquivos -type f -iname "STATUS.TXT"
find ~/lab_arquivos -type f -name "*.log"

# Por tipo e vazios
find ~/lab_arquivos -type d -empty

# Por proprietário, grupo e tamanho
find ~/lab_arquivos -type f -user lab_user
find /opt -group equipe_suporte
find ~/lab_arquivos -type f -size +10M
find ~/lab_arquivos -type f -size 0c

# Por data de modificação e profundidade
find ~/lab_arquivos -type f -mtime -1
find ~/lab_arquivos -type f -mmin -30
find ~/lab_arquivos -maxdepth 1 -type d
```

| Critério de tempo | Intervalo aproximado |
|---|---|
| `-mtime 0` | Menos de 24 horas |
| `-mtime -1` | Menos de 24 horas |
| `-mtime 1` | Entre 24 e menos de 48 horas |
| `-mtime +1` | 48 horas ou mais |
| `-mtime -7` | Menos de sete dias |
| `-mmin -30` | Menos de 30 minutos |

!!! tip "Utilização de aspas e interpretação do tempo"
    Proteja padrões como `"*.txt"` e `"*.log"` com aspas para evitar que o shell expanda o padrão antes da execução do `find`. O parâmetro `-mtime` considera períodos completos de 24 horas, e não necessariamente dias do calendário.

### 3.2. Comando `locate` e teste de indexação

O `locate` realiza pesquisas utilizando uma base de dados indexada de caminhos. No laboratório, foi utilizado o pacote `plocate`:

```bash
sudo apt install plocate
sudo updatedb
locate status.txt
command -v locate
```

Para demonstrar na prática a diferença entre pesquisa direta e pesquisa indexada, foi criado um arquivo novo no laboratório:

```bash
cd ~/lab_arquivos
touch logs/teste_indexacao.txt
locate teste_indexacao.txt        # Antes de updatedb: não localizado
find . -type f -name "teste_indexacao.txt"  # Localizado diretamente
sudo updatedb
locate teste_indexacao.txt        # Localizado após atualização do índice
```

### 3.3. Comparação entre `find` e `locate`

| Característica | `find` | `locate` |
|---|---|---|
| Fonte da pesquisa | Sistema de arquivos | Base indexada |
| Velocidade | Depende da estrutura pesquisada | Geralmente elevada |
| Arquivos recém-criados | Localiza diretamente | Depende da atualização da base |
| Pesquisa por proprietário, tamanho e data | Sim | Não diretamente |
| Atualização de índice | Não necessária | Necessária (`sudo updatedb`) |
| Restrições de acesso | Conforme permissões | Conforme configuração e permissões |

```mermaid
flowchart TD
    A["Necessidade de localizar arquivo"] --> B{"Qual tipo de pesquisa?"}
    B -->|"Nome ou caminho conhecido"| C["Utilizar locate"]
    B -->|"Critérios específicos"| D["Utilizar find"]
    C --> E{"Arquivo localizado?"}
    E -->|Sim| F["Validar existência e caminho"]
    E -->|Não| G["Verificar atualização do índice"]
    G --> D
    D --> F
```

---

## 4. Módulo 03 — Visualização e manipulação de conteúdo

### 4.1. Visualização e contagem (`cat`, `less`, `head`, `tail`, `wc`)

| Comando | Finalidade | Quando escolher na prática | Exemplo |
|---|---|---|---|
| `cat` | Exibir ou concatenar conteúdo de arquivos | Apenas para arquivos pequenos (configs curtas, relatórios); evitar em logs extensos para não inundar o terminal | `cat relatorios/status.txt` |
| `less` | Visualizar arquivos extensos de maneira paginada (`Espaço`, `b`, `/`, `n`, `N`, `g`, `G`, `q`) | Melhor opção para navegar e pesquisar dentro de logs médios ou grandes sem carregar tudo na tela de uma vez | `less logs/sistema.log` |
| `head` | Exibir as primeiras linhas (10 por padrão) | Conferir formato, cabeçalho e início cronológico de um arquivo rapidamente | `head -n 3 logs/sistema.log` |
| `tail` | Exibir as últimas linhas ou acompanhar em tempo real (`-f`, interromper com `Ctrl+C`) | Ver os eventos mais recentes de um incidente ou acompanhar novas linhas em tempo real durante testes | `tail -n 3 logs/sistema.log` |
| `wc` | Contabilizar linhas (`-l`), palavras (`-w`), bytes (`-c`) ou caracteres (`-m`) | Medir volume de registros antes de abrir um arquivo ou validar totais de relatórios gerados | `wc -l logs/sistema.log` |

!!! warning "Entrada padrão no `cat`"
    Quando executado sem informar um arquivo, o `cat` aguarda dados pela entrada padrão (`stdin`). Utilize `Ctrl+C` para interromper a execução ou `Ctrl+D` para indicar o fim da entrada, conforme o contexto.

### 4.2. Pesquisa textual com `grep` e expressões regulares

Sintaxe básica:

```bash
grep [OPCOES] "PADRAO" ARQUIVO
```

| Opção | Finalidade |
|---|---|
| `-i` | Ignorar diferenças entre maiúsculas e minúsculas |
| `-n` | Exibir o número da linha |
| `-v` | Inverter o resultado da pesquisa |
| `-c` | Contar linhas correspondentes |
| `-r` | Pesquisar recursivamente |
| `-w` | Pesquisar palavras completas |
| `-E` | Utilizar expressões regulares estendidas |
| `-e` | Informar múltiplos padrões alternativos |

| Expressão | Significado |
|---|---|
| `ERROR\|WARNING` | `ERROR` ou `WARNING` (em regex estendida) |
| `^ERROR` | Linha iniciada por `ERROR` |
| `ERROR$` | Linha terminada por `ERROR` |
| `[ABC]` | Um caractere `A`, `B` ou `C` |
| `[0-9]` | Um caractere numérico |
| `.` | Qualquer caractere, exceto quebra de linha |
| `*` | Zero ou mais ocorrências do elemento anterior |
| `+` | Uma ou mais ocorrências do elemento anterior (regex estendida) |
| `(ERROR\|WARNING)` | Agrupamento de alternativas (regex estendida) |

Exemplos práticos:

```bash
grep "ERROR" logs/sistema.log
grep -i "servidor" logs/sistema.log
grep -n "WARNING" logs/sistema.log
grep -v "INFO" logs/sistema.log
grep -c "ERROR" logs/sistema.log
grep -E "ERROR|WARNING" logs/sistema.log
grep -e "ERROR" -e "WARNING" logs/sistema.log
```

!!! warning "Expressões regulares e interpretação do shell"
    O operador `|` precisa permanecer protegido por aspas quando utilizado como parte de uma expressão regular. Fora das aspas, o shell o interpreta como um pipe entre comandos.

### 4.3. Consulta de documentação e ajuda

```bash
ls --help
grep --help
find --help
wc --help
man diff
```

Durante as atividades, a consulta ao `ls --help` auxiliou na identificação da opção `-R` para listagem recursiva.

---

## 5. Pipes, redirecionamentos e comparação de arquivos

### 5.1. Fluxos padrão, pipes e redirecionamentos

| Identificador | Fluxo | Finalidade |
|---|---|---|
| `0` | `stdin` | Entrada padrão |
| `1` | `stdout` | Saída padrão |
| `2` | `stderr` | Saída de erros |

| Operador | Finalidade |
|---|---|
| `\|` | Encaminhar a saída padrão (`stdout`) de um comando para a entrada padrão (`stdin`) de outro |
| `>` | Redirecionar e sobrescrever a saída padrão |
| `>>` | Adicionar a saída padrão ao final do arquivo |
| `2>` | Redirecionar e sobrescrever a saída de erros |
| `2>>` | Adicionar a saída de erros ao final do arquivo |

```mermaid
flowchart LR
    A["Arquivo de log"] --> B["grep ERROR"]
    B -->|"Saída padrão"| C["Pipe"]
    C -->|"Entrada padrão"| D["wc -l"]
    D --> E["Quantidade de erros"]
```

Exemplos práticos:

```bash
# Contar erros via pipe
grep "ERROR" logs/sistema.log | wc -l

# Testar antes de redirecionar e preservar ordem cronológica com pesquisa única
grep -E "ERROR|WARNING" logs/sistema.log
grep -E "ERROR|WARNING" logs/sistema.log > relatorios/eventos-criticos.txt

# Redirecionar erros de pesquisa
find /opt -type f 2> erros-pesquisa.txt
```

!!! tip "Validação antes do redirecionamento, risco de sobrescrita e prevenção de duplicação"
    O shell abre e **trunca** o arquivo de destino do operador `>` **antes mesmo** de o comando começar a ler os dados — por isso, **nunca** use o arquivo de origem como destino do próprio redirecionamento (`grep ... log > log` apaga o arquivo!). Teste sempre a pesquisa no terminal antes de redirecionar. Já o operador `>>` preserva o conteúdo existente, mas execuções repetidas duplicam linhas; quando quiser regenerar um relatório derivado do zero, confirme o destino e utilize `>`. Quando precisar apenas transformar ou contar a saída sem criar arquivo temporário, prefira o pipe (`|`).

### 5.2. Comparação de arquivos (`diff`) e códigos de saída (`$?`)

```bash
diff ~/lab_arquivos/logs/sistema.log ~/lab_arquivos/chamado-008/evidencias/sistema-original.log
echo $?
```

| Código de saída (`$?`) | Significado no `diff` |
|---|---|
| `0` | Nenhuma diferença encontrada |
| `1` | Diferenças encontradas |
| `2` | Erro durante a comparação |

A consulta de `$?` deve ser realizada **imediatamente** após o comando verificado. Na validação do laboratório, o código retornado foi `0`, confirmando que os conteúdos eram idênticos naquele momento.

!!! info "Conteúdo versus metadados"
    A igualdade de conteúdo confirmada pelo `diff` não comprova isoladamente a igualdade de todos os metadados (proprietário, grupo, permissões, timestamps e inode — consultáveis via `ls -l` e `stat`, referência complementar) nem a autenticidade histórica da evidência.

---

## 6. Laboratório prático — Análise de logs

### 6.1. Cenário e conteúdo do log simulado

Arquivo trabalhado no laboratório: `~/lab_arquivos/logs/sistema.log`.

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

### 6.2. Classificação e consolidação dos eventos

| Classificação | Descrição | Quantidade |
|---|---|---:|
| `INFO` | Informações sobre operações | 5 |
| `WARNING` | Condições que exigem atenção | 2 |
| `ERROR` | Falhas registradas | 3 |
| **Total** | **Todos os eventos** | **10** |

```bash
grep "INFO" logs/sistema.log
grep "WARNING" logs/sistema.log
grep "ERROR" logs/sistema.log
grep -i "backup" logs/sistema.log
grep -E "ERROR|WARNING" logs/sistema.log
```

### 6.3. Correlação preliminar (evidência vs. hipótese)

```mermaid
flowchart TD
    A["08:30 — Espaço reduzido em disco"] --> B["08:35 — Backup iniciado"]
    B --> C["08:40 — Falha na execução do backup"]
    C --> D["Hipótese de insuficiência de armazenamento"]
    D --> E{"Causa confirmada?"}
    E -->|Não| F["Investigar destino e capacidade disponível"]
    F --> G["Analisar logs específicos do backup"]
```

| Conceito | Definição | Aplicação no laboratório |
|---|---|---|
| Evidência | Informação registrada ou comprovada | Falha na execução do backup |
| Hipótese | Possível explicação para uma falha | Insuficiência de armazenamento |
| Causa raiz | Origem confirmada por investigação | Não identificada |
| Resolução | Correção realizada e validada | Não comprovada |

### 6.4. Como pensar uma investigação de arquivos e logs na Aula 03

Ao receber um incidente que exige vasculhar arquivos e logs em um servidor Linux, pense sempre em seis passos ordenados:

1. **Localize sem adivinhar:** use `find` quando precisar filtrar por extensão, pasta, tamanho, dono ou data recente (`-mtime`/`-mmin`), ou `locate` quando souber o nome e o índice estiver atualizado (`sudo updatedb`).
2. **Preserve antes de analisar:** nunca filtre, edite ou redirecione sobre o arquivo original; crie diretórios separados (`evidencias/` e `relatorios/`) e trabalhe sobre uma cópia (`cp -p`).
3. **Meça antes de abrir:** use `ls -lh`, `wc -l`, `head` e `tail` para entender o volume e o formato do log antes de rodar filtros.
4. **Teste no terminal antes de gravar:** valide a expressão regular (`grep -E "ERROR|WARNING"`) na tela primeiro, protegendo caracteres especiais com aspas, e só depois redirecione com `>`.
5. **Valide os resultados e a integridade:** confira quantidades com `wc -l`, estrutura com `ls -R` e igualdade de conteúdo da evidência com `diff` seguido imediatamente de `echo $?` (`0` = idêntico).
6. **Separe fato, hipótese e resolução:** proximidade de horário gera hipótese, não prova causa raiz; nunca encerre um chamado sem confirmação objetiva da normalização.

---

## 7. Troubleshooting

### 7.1. Criação de diretório no local incorreto

**Sintoma**

`Permission denied` ao tentar criar um diretório de trabalho.

**Causa**

Uso de caminho absoluto iniciado por `/` (`mkdir /lab_arquivos`) quando o objetivo era criar dentro da pasta pessoal.

**Solução**

Confirmar o diretório com `pwd` e criar no diretório pessoal com `mkdir ~/lab_arquivos`.

**Aprendizado**

Diferenciar caminhos absolutos de caminhos relativos à pasta pessoal (`~`) antes de criar estruturas.

### 7.2. Redirecionamento com permissões insuficientes (`sudo echo >`)

**Sintoma**

`Permission denied` ao executar `sudo echo "Conteudo" > /caminho/protegido/arquivo.txt`.

**Causa**

O redirecionamento `>` é executado pelo shell atual, sem os privilégios do `sudo`.

**Solução**

Quando a escrita administrativa for necessária e autorizada, utilizar `echo "Conteudo" | sudo tee /caminho/protegido/arquivo.txt` (ou `sudo tee -a` para acrescentar).

**Aprendizado**

Compreender a ordem de interpretação de redirecionamentos pelo shell evita erros de permissão em arquivos protegidos.

### 7.3. Diretório de trabalho removido

**Sintoma**

O usuário permanece em um diretório excluído durante a sessão.

**Solução**

Retornar a um diretório válido com `cd ~` e confirmar com `pwd`.

**Aprendizado**

Sair do diretório antes de removê-lo e validar o caminho de destino.

### 7.4. Pesquisa incorreta com `find` e índice desatualizado no `locate`

**Sintoma**

Erro ao executar `find . -type "*.bak"` ou arquivo recém-criado não encontrado pelo `locate`.

**Causa**

`-type` identifica o tipo do recurso (não a extensão), e o `locate` depende da base indexada.

**Solução**

```bash
find . -type f -name "*.bak"
sudo updatedb
locate nome-do-arquivo.txt
```

**Aprendizado**

Combinar `-type f` com `-name` no `find` e atualizar o índice com `sudo updatedb` quando necessário.

### 7.5. `grep` aguardando entrada ou regex interpretada pelo shell

**Sintoma**

Comando `grep` aparentemente travado ou erro `command not found` ao executar `grep -E {ERROR|WARNING} arquivo` ou `grep -E [ERROR | WARNING] arquivo`.

**Causa**

Ausência de arquivo/entrada no `grep`, uso de colchetes (classe de caracteres) ou `|` fora das aspas interpretado como pipe pelo shell.

**Solução**

```bash
grep -E "ERROR|WARNING" sistema-original.log
```

**Aprendizado**

Informar sempre o arquivo de origem e proteger expressões regulares com aspas.

### 7.6. Redirecionamento para diretório, relatório vazio, `wc -n` e nomes fora do padrão

**Sintoma**

Mensagem `Is a directory`, arquivo de relatório com `0` linhas, erro de opção inválida em `wc -n` ou divergência entre `eventos_criticos.txt` e `eventos-criticos.txt`.

**Diagnóstico**

```bash
ls -l relatorio.txt
wc -l relatorio.txt
cat relatorio.txt
wc --help
```

**Solução**

Informar sempre o nome completo do arquivo de destino (`> ../relatorios/eventos-criticos.txt`), testar a pesquisa antes de redirecionar, usar `wc -l` para contagem de linhas e padronizar nomes com `mv eventos_criticos.txt eventos-criticos.txt`.

**Aprendizado**

Validar a saída antes de gravar, conferir parâmetros com `--help` e respeitar a padronização de nomes evita relatórios vazios ou inconsistentes.

**Referência:** [Chamado 008](../chamados/chamado-008.md) e [Base de Troubleshooting](../troubleshooting/README.md).

---

## 8. Atividades práticas

| Chamado | Cenário técnico | Documentação |
|---|---|---|
| 008 | Coleta de evidências, análise de logs e diagnóstico preliminar de falhas recorrentes | [Consultar](../chamados/chamado-008.md) |

### 8.1. Chamado 008 — Falhas recorrentes em servidor de aplicação

Simulação de investigação de incidentes (Prioridade `P2 — Alta`) no `LAB-LINUX-01`. A atividade integrou localização de logs com `find`, criação de estrutura separada (`evidencias/` e `relatorios/`), cópia preservando atributos (`cp -p`), classificação dos 10 registros (`5 INFO`, `2 WARNING`, `3 ERROR`), geração de relatório consolidado preservando ordem cronológica (`grep -E "ERROR|WARNING"`), validação de igualdade de conteúdo (`diff` + `echo $?` = `0`) e elaboração de diagnóstico preliminar mantendo o incidente em investigação.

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

```mermaid
flowchart TD
    A["Receber incidente"] --> B["Identificar servidor"]
    B --> C["Localizar arquivo de log"]
    C --> D["Preservar cópia da evidência"]
    D --> E["Classificar eventos"]
    E --> F["Gerar relatórios"]
    F --> G["Validar conteúdo"]
    G --> H["Comparar origem e evidência"]
    H --> I["Analisar registros"]
    I --> J["Elaborar diagnóstico preliminar"]
    J --> K["Recomendar próximas ações"]
    K --> L["Documentar atendimento"]
```

---

## 9. Competências desenvolvidas

### Navegação e manipulação de arquivos

- [x] Utilizar caminhos absolutos e relativos com segurança.
- [x] Navegar e listar estruturas com `pwd`, `cd` e `ls` (incluindo `-la`, `-lh`, `-R` e `-ld`).
- [x] Criar, copiar, movimentar, renomear e excluir recursos com `mkdir`, `touch`, `cp`, `mv`, `rm` e `rmdir`.

### Pesquisa, filtragem e integridade

- [x] Pesquisar diretamente no sistema de arquivos com `find` e por índice com `locate`/`updatedb`.
- [x] Visualizar e contabilizar registros com `cat`, `less`, `head`, `tail` e `wc`.
- [x] Filtrar eventos com `grep` e expressões regulares estendidas (`-E`).
- [x] Combinar comandos com pipes (`|`) e redirecionamentos (`>`, `>>`, `2>`).
- [x] Validar igualdade de conteúdo com `diff` e interpretar códigos de saída (`$?`).

### Investigação e boas práticas

- [x] Separar evidências de relatórios produzidos e padronizar nomenclaturas.
- [x] Diferenciar evidências, hipóteses e causas confirmadas sem declarar resolução sem validação.

---

## 10. Evolução do aprendizado

### 10.1. Conhecimentos iniciais

A aula partiu da estrutura básica de diretórios e permissões estudada nas Aulas 01 e 02, avançando para manipulação segura de arquivos, pesquisa avançada, filtros textuais e organização de evidências em incidentes.

### 10.2. Dificuldades identificadas

- Diferenciar o uso de `-type` e `-name` no `find` e compreender o atraso de indexação do `locate`.
- Proteger o operador `|` com aspas em expressões regulares estendidas no `grep -E`.
- Evitar sobrescritas indevidas, direcionamentos para diretórios e duplicação de registros com `>>`.
- Manter a padronização rigorosa de nomes de relatórios e separar evidências de saídas de análise.

### 10.3. Ações de desenvolvimento

- Execução prática dos exercícios em `~/lab_arquivos` após reconstrução do laboratório.
- Consulta sistemática ao `--help` e `man` diante de dúvidas de parâmetros (como `ls -R` e `wc -l`).
- Aplicação integrada na simulação do Chamado 008, com validação de contagens (`wc -l`) e integridade (`diff` + `echo $?`).

### 10.4. Evolução observada

| Conhecimento | Evolução |
|---|---|
| Navegação e manipulação | Uso consciente de caminhos absolutos/relativos e validação após cada alteração |
| Pesquisa de arquivos | Escolha adequada entre `find` (critérios detalhados) e `locate` (velocidade indexada) |
| Pesquisa textual e regex | Filtragem combinada com `grep -E` preservando ordem cronológica dos registros |
| Pipes e redirecionamentos | Encadeamento de comandos com validação prévia antes de gravar relatórios |
| Integridade e investigação | Preservação de evidências, verificação com `diff`/`$?` e separação entre fato e hipótese |

---

## 11. Consolidação do aprendizado

Ao longo desta aula, foram consolidadas competências essenciais para o dia a dia de administração Linux: manipular a estrutura de arquivos com segurança, extrair rapidamente informações relevantes de logs usando `find`, `grep`, pipes e redirecionamentos, e conduzir uma investigação estruturada sem alterar a evidência original nem concluir hipóteses sem comprovação.

Resumo dos principais comandos estudados: `pwd`, `cd`, `ls`, `mkdir`, `touch`, `cp`, `mv`, `rm`, `rmdir`, `find`, `locate`, `updatedb`, `cat`, `less`, `head`, `tail`, `grep`, `wc`, `echo`, `tee` e `diff` (consultar [Catálogo de comandos](../comandos/catalogo-de-comandos.md)).

---

## 12. Observação documental

Este documento consolida os conteúdos estudados, as práticas de laboratório e a simulação do Chamado 008 no ambiente `LAB-LINUX-01`.

Durante a aula, o ambiente virtual foi reconstruído em outro computador para dar continuidade às atividades; a estrutura funcional e os registros simulados foram restabelecidos, sem recuperação integral de timestamps e identificadores históricos da instalação anterior. Os blocos de comandos representam procedimentos técnicos de referência alinhados às validações registradas.

---

## 13. Próxima aula

Com a conclusão do gerenciamento de arquivos, pesquisa e análise textual, a próxima etapa aborda administração de processos, sinais, controle de jobs, serviços com `systemd` e gerenciamento de pacotes com `apt`.

**Próxima aula:** [Aula 04 — Processos, serviços e pacotes](aula-04-processos-servicos-pacotes.md)

---

## 14. Navegação

- [Página inicial](../index.md)
- [Aula anterior — Usuários, grupos e permissões](aula-02-usuarios-grupos-permissoes.md)
- [Chamado 008 — Falhas recorrentes em servidor de aplicação](../chamados/chamado-008.md)
- [Próxima aula — Processos, serviços e pacotes](aula-04-processos-servicos-pacotes.md)
- [Catálogo de comandos](../comandos/catalogo-de-comandos.md)
- [Base de troubleshooting](../troubleshooting/README.md)
