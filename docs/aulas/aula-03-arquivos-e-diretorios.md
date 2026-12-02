# Aula 03 — Arquivos e diretórios

## 1. Introdução

O gerenciamento de arquivos e diretórios é uma das competências fundamentais na administração de sistemas Linux.

Grande parte das atividades realizadas por administradores de sistemas e analistas de suporte envolve a localização de arquivos, análise de configurações, manipulação de logs, organização de informações e coleta de evidências técnicas.

Nesta aula, os conhecimentos foram aplicados em um ambiente virtualizado, utilizando situações práticas de administração de servidores e investigação de incidentes.

## 2. Objetivos

- Compreender caminhos absolutos e relativos.
- Navegar pela estrutura de diretórios.
- Criar, copiar, movimentar e excluir arquivos.
- Localizar arquivos utilizando diferentes ferramentas.
- Visualizar e pesquisar conteúdo.
- Utilizar expressões regulares.
- Trabalhar com pipes e redirecionamentos.
- Comparar arquivos e interpretar códigos de saída.
- Organizar e preservar evidências técnicas.
- Analisar registros de eventos.
- Elaborar diagnósticos preliminares.
- Documentar atendimentos técnicos.

## 3. Ambiente utilizado

| Recurso | Configuração |
|---|---|
| Sistema operacional | Ubuntu Server |
| Virtualização | Oracle VirtualBox |
| Hostname | LAB-LINUX-01 |
| Usuário | lab_user |
| Acesso remoto | OpenSSH |
| Diretório de trabalho | /home/lab_user/lab_arquivos |

!!! info "Continuidade do laboratório"
    Durante o desenvolvimento desta aula, o ambiente virtual foi reconstruído em outro computador.

    A estrutura funcional dos exercícios foi restabelecida, permitindo a continuidade das atividades. Os identificadores, timestamps e registros históricos da instalação anterior não foram integralmente recuperados.

---

## 4. Módulo 01 — Navegação e manipulação de arquivos

### 4.1. Caminhos absolutos e relativos

Um caminho absoluto identifica a localização de um recurso a partir do diretório raiz do sistema.

Exemplo:

```bash
/home/lab_user/lab_arquivos/relatorios/status.txt
```

Um caminho relativo identifica a localização de um recurso considerando o diretório de trabalho atual.

Exemplo:

```bash
relatorios/status.txt
```

### 4.2. Referências especiais

| Referência | Significado |
|---|---|
| / | Diretório raiz |
| ~ | Diretório pessoal do usuário |
| . | Diretório atual |
| .. | Diretório pai |
| - | Diretório anterior, quando utilizado com cd |

### 4.3. Navegação entre diretórios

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
| pwd | Exibir o diretório atual |
| cd /etc | Acessar um caminho absoluto |
| cd .. | Retornar ao diretório pai |
| cd ~ | Acessar o diretório pessoal |
| cd - | Retornar ao diretório de trabalho anterior |

!!! warning "Atenção à sintaxe"
    O comando cd - exige um espaço entre o nome do comando e o argumento.

    A utilização de cd- resulta em erro de comando não encontrado.

### 4.4. Listagem de arquivos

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
| -l | Exibir informações detalhadas |
| -a | Incluir arquivos ocultos |
| -h | Exibir tamanhos em formato legível |
| -R | Listar diretórios recursivamente |
| -d | Exibir informações do próprio diretório |
| -t | Ordenar por data de modificação |
| -S | Ordenar por tamanho |
| -r | Inverter a ordem da listagem |

### 4.5. Identificação dos tipos de arquivos

Exemplo de saída do comando ls -l:

```text
drwxr-xr-x  diretorio
-rw-r--r--  arquivo.txt
lrwxrwxrwx  link
```

O primeiro caractere identifica o tipo do recurso.

| Identificador | Tipo |
|---|---|
| d | Diretório |
| - | Arquivo regular |
| l | Link simbólico |
| b | Dispositivo de bloco |
| c | Dispositivo de caractere |
| s | Socket |
| p | Pipe nomeado |

### 4.6. Criação de diretórios

```bash
mkdir ~/lab_arquivos
cd ~/lab_arquivos
mkdir -p relatorios logs backups
```

A opção -p permite criar diretórios intermediários quando necessário e evita erro caso o diretório já exista.

Estrutura criada:

```text
lab_arquivos/
├── backups/
├── logs/
└── relatorios/
```

### 4.7. Criação de arquivos

```bash
touch relatorios/status.txt
```

O comando touch cria um arquivo vazio quando ele não existe.

Caso o arquivo já exista, o comando atualiza seus timestamps de acesso e modificação por padrão.

Para inserir conteúdo:

```bash
echo "Servidor operacional" > relatorios/status.txt
```

Validação:

```bash
cat relatorios/status.txt
```

Resultado:

```text
Servidor operacional
```

### 4.8. Cópia de arquivos

```bash
cp relatorios/status.txt backups/
```

Cópia com preservação de atributos:

```bash
cp -p relatorios/status.txt backups/status.bak
```

Cópia recursiva de diretórios:

```bash
cp -r relatorios backups/
```

| Opção | Finalidade |
|---|---|
| -r | Copiar diretórios recursivamente |
| -p | Preservar modo, propriedade e timestamps, quando permitido |
| -i | Solicitar confirmação antes de sobrescrever |
| -v | Exibir informações sobre a operação |

!!! note "Preservação de atributos"
    A opção -p solicita a preservação de determinados atributos do arquivo.

    A igualdade de conteúdo e dos metadados deve ser validada separadamente quando necessário.

### 4.9. Movimentação e renomeação

O comando mv pode ser utilizado tanto para movimentar quanto para renomear arquivos.

Movimentação:

```bash
mv relatorios/incidente.txt logs/
```

Renomeação:

```bash
mv backups/status.txt backups/status.bak
```

Movimentação de múltiplos arquivos:

```bash
mv arquivo1.txt arquivo2.txt arquivo3.txt destino/
```

Quando múltiplos arquivos são informados, o destino deve ser um diretório existente.

### 4.10. Exclusão de arquivos e diretórios

Exclusão de arquivo:

```bash
rm arquivo.txt
```

Exclusão com confirmação:

```bash
rm -i arquivo.txt
```

Exclusão de diretório vazio:

```bash
rmdir diretorio
```

Exclusão recursiva:

```bash
rm -r diretorio
```

| Comando | Comportamento |
|---|---|
| rm | Remove arquivos |
| rm -i | Solicita confirmação |
| rm -r | Remove diretórios e seus conteúdos |
| rm -f | Força a operação sem solicitar confirmação |
| rmdir | Remove somente diretórios vazios |

!!! danger "Operações destrutivas"
    A combinação rm -rf pode remover diretórios e arquivos sem confirmação.

    Antes de excluir qualquer recurso, confirme o caminho, o conteúdo e a necessidade da operação.

    Sempre que possível, utilize alternativas menos abrangentes, como rm -i e rmdir.

### 4.11. Validação após alterações

Após realizar operações em arquivos, é importante verificar se o resultado corresponde ao esperado.

```bash
pwd
ls -la
ls -R ~/lab_arquivos
```

Fluxo recomendado:

```mermaid
flowchart TD
    A[Identificar diretório atual] --> B[Verificar arquivos de origem]
    B --> C[Confirmar destino]
    C --> D[Executar operação]
    D --> E[Validar resultado]
    E --> F{Resultado correto?}
    F -->|Sim| G[Documentar atividade]
    F -->|Não| H[Investigar inconsistência]
    H --> B
```

---

## 5. Módulo 02 — Pesquisa de arquivos

### 5.1. Comando find

O comando find permite pesquisar arquivos e diretórios diretamente na estrutura do sistema de arquivos.

Sintaxe:

```bash
find CAMINHO CRITERIOS
```

Exemplo:

```bash
find ~/lab_arquivos -type f -name "status.txt"
```

### 5.2. Principais critérios

| Critério | Finalidade |
|---|---|
| -name | Pesquisar pelo nome, diferenciando maiúsculas e minúsculas |
| -iname | Pesquisar pelo nome, ignorando maiúsculas e minúsculas |
| -type f | Pesquisar arquivos regulares |
| -type d | Pesquisar diretórios |
| -type l | Pesquisar links simbólicos |
| -user | Pesquisar pelo proprietário |
| -group | Pesquisar pelo grupo |
| -empty | Pesquisar recursos vazios |
| -size | Pesquisar pelo tamanho |
| -mtime | Pesquisar pela data de modificação em períodos de 24 horas |
| -mmin | Pesquisar pela data de modificação em minutos |
| -maxdepth | Limitar a profundidade da pesquisa |

### 5.3. Pesquisa por nome

```bash
find ~/lab_arquivos -type f -name "status.txt"
```

Pesquisa ignorando diferenças entre maiúsculas e minúsculas:

```bash
find ~/lab_arquivos -type f -iname "STATUS.TXT"
```

### 5.4. Pesquisa por extensão

```bash
find ~/lab_arquivos -type f -name "*.txt"
find ~/lab_arquivos -type f -name "*.bak"
find ~/lab_arquivos -type f -name "*.log"
```

!!! tip "Utilização de aspas"
    Os padrões que utilizam caracteres especiais, como *.txt, devem ser protegidos por aspas para evitar que o shell expanda o padrão antes da execução do find.

### 5.5. Pesquisa por tipo

Pesquisar diretórios:

```bash
find ~/lab_arquivos -type d
```

Pesquisar arquivos:

```bash
find ~/lab_arquivos -type f
```

Pesquisar diretórios vazios:

```bash
find ~/lab_arquivos -type d -empty
```

### 5.6. Pesquisa por proprietário e grupo

```bash
find ~/lab_arquivos -type f -user lab_user
```

Exemplo de pesquisa por grupo:

```bash
find /opt -group equipe_suporte
```

A pesquisa está sujeita às permissões de acesso do usuário.

### 5.7. Pesquisa por tamanho

Exemplos de aplicação:

```bash
find ~/lab_arquivos -type f -size +10M
find ~/lab_arquivos -type f -size 0c
```

O primeiro comando pesquisa arquivos com tamanho superior a 10 MiB.

O segundo pesquisa arquivos com tamanho igual a zero bytes.

### 5.8. Pesquisa por data de modificação

```bash
find ~/lab_arquivos -type f -mtime -1
```

| Critério | Intervalo aproximado |
|---|---|
| -mtime 0 | Menos de 24 horas |
| -mtime -1 | Menos de 24 horas |
| -mtime 1 | Entre 24 e menos de 48 horas |
| -mtime +1 | 48 horas ou mais |
| -mtime -7 | Menos de sete dias |
| -mmin -30 | Menos de 30 minutos |

!!! note "Interpretação do tempo"
    O find considera períodos completos de 24 horas para o parâmetro -mtime, e não necessariamente dias do calendário.

### 5.9. Limitação da profundidade

```bash
find ~/lab_arquivos -maxdepth 1 -type d
```

Esse comando limita a pesquisa ao diretório informado e aos seus filhos imediatos.

### 5.10. Comando locate

O locate realiza pesquisas utilizando uma base de dados indexada de caminhos.

No laboratório, foi utilizado o pacote plocate.

Instalação:

```bash
sudo apt install plocate
```

Atualização da base:

```bash
sudo updatedb
```

Pesquisa:

```bash
locate status.txt
```

Validação da disponibilidade:

```bash
command -v locate
```

### 5.11. Teste de indexação

Foi criado um novo arquivo para demonstrar a diferença entre pesquisa direta e pesquisa indexada.

```bash
cd ~/lab_arquivos
touch logs/teste_indexacao.txt
```

Pesquisa utilizando locate:

```bash
locate teste_indexacao.txt
```

Antes da atualização da base, o arquivo recém-criado não foi localizado.

Pesquisa direta:

```bash
find . -type f -name "teste_indexacao.txt"
```

O arquivo foi encontrado pelo find.

Após atualizar a base:

```bash
sudo updatedb
locate teste_indexacao.txt
```

O arquivo passou a ser localizado pela pesquisa indexada.

### 5.12. Comparação entre find e locate

| Característica | find | locate |
|---|---|---|
| Fonte da pesquisa | Sistema de arquivos | Base indexada |
| Velocidade | Depende da estrutura pesquisada | Geralmente elevada |
| Arquivos recém-criados | Localiza diretamente | Depende da atualização da base |
| Pesquisa por proprietário | Sim | Não diretamente |
| Pesquisa por tamanho | Sim | Não diretamente |
| Pesquisa por data | Sim | Não diretamente |
| Atualização de índice | Não necessária | Necessária |
| Restrições de acesso | Conforme permissões | Conforme configuração e permissões |

```mermaid
flowchart TD
    A[Necessidade de localizar arquivo] --> B{Qual tipo de pesquisa?}
    B -->|Nome ou caminho conhecido| C[Utilizar locate]
    B -->|Critérios específicos| D[Utilizar find]
    C --> E{Arquivo localizado?}
    E -->|Sim| F[Validar existência e caminho]
    E -->|Não| G[Verificar atualização do índice]
    G --> D
    D --> F
```

---

## 6. Módulo 03 — Visualização e manipulação de conteúdo

### 6.1. Comando cat

Exibe o conteúdo de arquivos.

```bash
cat relatorios/status.txt
```

Também permite visualizar múltiplos arquivos:

```bash
cat arquivo1.txt arquivo2.txt
```

!!! warning "Entrada padrão"
    Quando executado sem informar um arquivo, o cat pode aguardar dados pela entrada padrão.

    Utilize Ctrl+C para interromper a execução ou Ctrl+D para indicar o fim da entrada, conforme o contexto.

### 6.2. Comando less

Permite visualizar arquivos de maneira paginada.

```bash
less logs/sistema.log
```

| Tecla | Finalidade |
|---|---|
| Espaço | Avançar uma página |
| b | Retornar uma página |
| / | Pesquisar conteúdo |
| n | Avançar para a próxima ocorrência |
| N | Retornar à ocorrência anterior |
| g | Ir ao início |
| G | Ir ao final |
| q | Sair |

### 6.3. Comando head

Exibe as primeiras linhas de um arquivo.

```bash
head logs/sistema.log
head -n 3 logs/sistema.log
```

Por padrão, são exibidas as primeiras dez linhas.

### 6.4. Comando tail

Exibe as últimas linhas de um arquivo.

```bash
tail logs/sistema.log
tail -n 3 logs/sistema.log
```

Acompanhamento contínuo:

```bash
tail -f logs/sistema.log
```

A opção -f permite acompanhar novos registros adicionados ao arquivo.

Para interromper o acompanhamento, utilize Ctrl+C.

### 6.5. Comando wc

Permite contabilizar linhas, palavras e bytes.

```bash
wc -l logs/sistema.log
```

| Opção | Finalidade |
|---|---|
| -l | Contar caracteres de nova linha |
| -w | Contar palavras |
| -c | Contar bytes |
| -m | Contar caracteres |

Em arquivos de log com todas as linhas terminadas por uma quebra de linha, wc -l corresponde à quantidade de registros.

### 6.6. Comando grep

O grep permite localizar linhas que correspondam a determinado padrão.

Sintaxe:

```bash
grep [OPCOES] "PADRAO" ARQUIVO
```

Pesquisa por erros:

```bash
grep "ERROR" logs/sistema.log
```

Pesquisa por alertas:

```bash
grep "WARNING" logs/sistema.log
```

### 6.7. Principais opções do grep

| Opção | Finalidade |
|---|---|
| -i | Ignorar diferenças entre maiúsculas e minúsculas |
| -n | Exibir o número da linha |
| -v | Inverter o resultado da pesquisa |
| -c | Contar linhas correspondentes |
| -r | Pesquisar recursivamente |
| -w | Pesquisar palavras completas |
| -E | Utilizar expressões regulares estendidas |

Exemplos:

```bash
grep -i "servidor" logs/sistema.log
grep -n "WARNING" logs/sistema.log
grep -v "INFO" logs/sistema.log
grep -c "ERROR" logs/sistema.log
grep -w "ERROR" logs/sistema.log
```

### 6.8. Expressões regulares estendidas

A opção -E permite utilizar expressões regulares estendidas.

Pesquisa por múltiplos padrões:

```bash
grep -E "ERROR|WARNING" logs/sistema.log
```

Nesse contexto, o operador | representa uma alternativa lógica.

A pesquisa retorna linhas que contenham ERROR ou WARNING.

Também é possível combinar mais padrões:

```bash
grep -E "ERROR|WARNING|INFO" logs/sistema.log
```

### 6.9. Caracteres especiais em expressões regulares

| Expressão | Significado |
|---|---|
| ERROR\|WARNING | ERROR ou WARNING |
| ^ERROR | Linha iniciada por ERROR |
| ERROR$ | Linha terminada por ERROR |
| [ABC] | Um caractere A, B ou C |
| [0-9] | Um caractere numérico |
| . | Qualquer caractere, exceto quebra de linha |
| * | Zero ou mais ocorrências do elemento anterior |
| + | Uma ou mais ocorrências do elemento anterior, em regex estendida |
| (ERROR\|WARNING) | Agrupamento de alternativas, em regex estendida |

!!! warning "Expressões regulares e interpretação do shell"
    O operador | precisa estar protegido por aspas quando utilizado como parte do padrão de pesquisa.

    Sem as aspas, o shell interpreta o operador como um pipe entre comandos.

### 6.10. Alternativa com múltiplos padrões

O grep também permite informar mais de um padrão utilizando a opção -e.

```bash
grep -e "ERROR" -e "WARNING" logs/sistema.log
```

Essa é uma alternativa ao uso de expressões regulares estendidas para pesquisas simples com múltiplos padrões.

---

## 7. Pipes e redirecionamentos

### 7.1. Pipe

O operador | encaminha a saída padrão de um comando para a entrada padrão de outro.

Exemplo:

```bash
grep "ERROR" logs/sistema.log | wc -l
```

```mermaid
flowchart LR
    A[Arquivo de log] --> B[grep ERROR]
    B -->|Saída padrão| C[Pipe]
    C -->|Entrada padrão| D[wc -l]
    D --> E[Quantidade de erros]
```

### 7.2. Fluxos de entrada e saída

| Identificador | Fluxo | Finalidade |
|---|---|---|
| 0 | stdin | Entrada padrão |
| 1 | stdout | Saída padrão |
| 2 | stderr | Saída de erros |

### 7.3. Redirecionamento de saída

```bash
grep "ERROR" logs/sistema.log > relatorios/erros.txt
```

O operador > cria o arquivo de destino quando ele não existe ou sobrescreve seu conteúdo quando ele já existe.

### 7.4. Adição de conteúdo

```bash
grep "WARNING" logs/sistema.log >> relatorios/erros.txt
```

O operador >> adiciona conteúdo ao final do arquivo, preservando o conteúdo anterior.

### 7.5. Redirecionamento de erros

Exemplos de aplicação:

```bash
find /opt -type f 2> erros-pesquisa.txt
```

```bash
find /opt -type f 2>> erros-pesquisa.txt
```

| Operador | Finalidade |
|---|---|
| > | Redirecionar e sobrescrever a saída padrão |
| >> | Adicionar a saída padrão ao final do arquivo |
| 2> | Redirecionar e sobrescrever a saída de erros |
| 2>> | Adicionar a saída de erros ao final do arquivo |
| \| | Encaminhar a saída padrão para outro comando |

!!! warning "Duplicação de registros"
    A utilização repetida do operador >> pode duplicar registros em relatórios.

    Quando o objetivo for gerar novamente um relatório completo, utilize > após confirmar o destino.

### 7.6. Preservação da ordem dos registros

A execução separada de pesquisas por ERROR e WARNING, adicionando os resultados ao mesmo arquivo, agrupa os eventos por classificação.

Para preservar a ordem original dos registros, utilize uma única pesquisa:

```bash
grep -E "ERROR|WARNING" logs/sistema.log > relatorios/eventos-criticos.txt
```

O grep mantém a ordem em que as linhas aparecem no arquivo de origem.

Caso o arquivo de origem esteja organizado cronologicamente, o relatório também manterá essa ordem.

### 7.7. Validação antes do redirecionamento

Procedimento recomendado:

```bash
grep -E "ERROR|WARNING" logs/sistema.log
```

Após validar a saída:

```bash
grep -E "ERROR|WARNING" logs/sistema.log > relatorios/eventos-criticos.txt
```

Validar o relatório:

```bash
wc -l relatorios/eventos-criticos.txt
cat relatorios/eventos-criticos.txt
```

!!! tip "Boa prática"
    Sempre que possível, teste a pesquisa antes de redirecionar a saída.

    Isso reduz a possibilidade de gerar arquivos vazios, incorretos ou incompletos.

---

## 8. Comparação de arquivos e integridade

### 8.1. Comando diff

O diff permite comparar arquivos e identificar diferenças em seus conteúdos.

Sintaxe:

```bash
diff arquivo1 arquivo2
```

Exemplo utilizado no laboratório:

```bash
diff ~/lab_arquivos/logs/sistema.log ~/lab_arquivos/chamado-008/evidencias/sistema-original.log
```

### 8.2. Códigos de saída

Após executar o comando, é possível consultar seu código de saída:

```bash
echo $?
```

| Código | Significado no diff |
|---|---|
| 0 | Nenhuma diferença encontrada |
| 1 | Diferenças encontradas |
| 2 | Erro durante a comparação |

!!! note "Código de saída"
    A variável especial $? contém o código de saída do último comando executado.

    A consulta deve ser realizada imediatamente após o comando que se deseja verificar.

### 8.3. Resultado obtido

A comparação realizada entre o log de origem e a cópia da evidência não apresentou diferenças.

O código de saída retornado foi:

```text
0
```

Esse resultado confirmou que os conteúdos dos arquivos comparados eram idênticos naquele momento.

### 8.4. Conteúdo e metadados

A igualdade do conteúdo não significa necessariamente que todos os atributos dos arquivos sejam idênticos.

Também podem existir diferenças em:

- Proprietário.
- Grupo.
- Permissões.
- Timestamps.
- Inode.

A consulta de metadados pode ser realizada com:

```bash
ls -l arquivo.txt
stat arquivo.txt
```

O comando stat é apresentado aqui como referência complementar.

!!! info "Limites da validação"
    A comparação realizada confirmou a igualdade do conteúdo entre os dois arquivos.

    Essa verificação não comprova, isoladamente, a autenticidade histórica da evidência nem a preservação de todos os metadados.

---

## 9. Laboratório prático — Análise de logs

### 9.1. Cenário

Foi utilizado um arquivo de log simulado contendo eventos relacionados ao funcionamento de um servidor de aplicação.

O objetivo foi praticar a leitura, pesquisa, classificação e interpretação de registros.

### 9.2. Conteúdo do log

Arquivo:

```text
~/lab_arquivos/logs/sistema.log
```

Conteúdo:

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

### 9.3. Classificação dos eventos

| Classificação | Descrição | Quantidade |
|---|---|---:|
| INFO | Informações sobre operações | 5 |
| WARNING | Condições que exigem atenção | 2 |
| ERROR | Falhas registradas | 3 |
| Total | Todos os eventos | 10 |

### 9.4. Pesquisa de eventos

```bash
grep "INFO" logs/sistema.log
grep "WARNING" logs/sistema.log
grep "ERROR" logs/sistema.log
```

Contagem de erros:

```bash
grep "ERROR" logs/sistema.log | wc -l
```

Pesquisa de eventos relacionados ao backup:

```bash
grep -i "backup" logs/sistema.log
```

Resultado:

```text
08:35 INFO Backup iniciado
08:40 ERROR Falha na execucao do backup
```

### 9.5. Consolidação dos eventos críticos

```bash
grep -E "ERROR|WARNING" logs/sistema.log
```

Resultado:

```text
08:10 WARNING Uso de memoria elevado
08:15 ERROR Falha na conexao com banco de dados
08:25 ERROR Falha na autenticacao
08:30 WARNING Espaco em disco reduzido
08:40 ERROR Falha na execucao do backup
```

---

## 10. Simulação de atendimento — Chamado 008

### 10.1. Identificação

| Campo | Informação |
|---|---|
| Chamado | 008 |
| Assunto | Falhas recorrentes em servidor de aplicação |
| Prioridade | P2 — Alta |
| Solicitante | Equipe de Operações |
| Servidor | LAB-LINUX-01 |
| Responsável | Analista de Suporte Técnico |
| Ambiente | Laboratório |

### 10.2. Objetivo do atendimento

Localizar os registros de eventos, preservar uma cópia da evidência, classificar as informações e elaborar um diagnóstico preliminar sobre as falhas apresentadas.

### 10.3. Localização da evidência

```bash
cd ~/lab_arquivos
find . -type f -name "*.log"
```

### 10.4. Preparação da estrutura

```bash
mkdir -p chamado-008/evidencias chamado-008/relatorios
```

### 10.5. Preservação do log

Procedimento consolidado:

```bash
cp -p logs/sistema.log chamado-008/evidencias/sistema-original.log
```

A cópia foi mantida separada dos relatórios produzidos durante a investigação.

### 10.6. Geração dos relatórios

A partir do diretório do chamado:

```bash
cd ~/lab_arquivos/chamado-008
```

Relatório de erros:

```bash
grep "ERROR" evidencias/sistema-original.log > relatorios/erros.txt
```

Relatório de alertas:

```bash
grep "WARNING" evidencias/sistema-original.log > relatorios/alertas.txt
```

Relatório de eventos informativos:

```bash
grep "INFO" evidencias/sistema-original.log > relatorios/informativos.txt
```

Relatório consolidado:

```bash
grep -E "ERROR|WARNING" evidencias/sistema-original.log > relatorios/eventos-criticos.txt
```

### 10.7. Validação dos relatórios

```bash
wc -l relatorios/*.txt
```

Resultado esperado:

```text
2 relatorios/alertas.txt
3 relatorios/erros.txt
5 relatorios/eventos-criticos.txt
5 relatorios/informativos.txt
15 total
```

O total de linhas dos relatórios é superior à quantidade de eventos do log original porque o relatório consolidado reúne registros já presentes nos relatórios individuais.

Não representa a existência de novos eventos.

### 10.8. Estrutura final de referência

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

A estrutura apresenta o padrão de nomenclatura definido para o atendimento.

Durante a execução, o relatório consolidado também foi registrado com o nome eventos_criticos.txt, sendo orientada sua padronização para eventos-criticos.txt.

### 10.9. Fluxo de atendimento

```mermaid
flowchart TD
    A[Receber incidente] --> B[Identificar servidor]
    B --> C[Localizar arquivo de log]
    C --> D[Preservar cópia da evidência]
    D --> E[Classificar eventos]
    E --> F[Gerar relatórios]
    F --> G[Validar conteúdo]
    G --> H[Comparar origem e evidência]
    H --> I[Analisar registros]
    I --> J[Elaborar diagnóstico preliminar]
    J --> K[Recomendar próximas ações]
    K --> L[Documentar atendimento]
```

[Consultar registro completo do Chamado 008](../chamados/chamado-008.md)

---

## 11. Análise e diagnóstico técnico

### 11.1. Linha do tempo dos eventos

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

### 11.2. Falhas identificadas

- Falha na conexão com banco de dados.
- Falha na autenticação.
- Falha na execução do backup.

### 11.3. Alertas identificados

- Utilização elevada de memória.
- Espaço reduzido em disco.

### 11.4. Correlação entre eventos

Foi identificada uma possível relação entre o alerta de espaço reduzido em disco e a falha na execução do backup.

```mermaid
flowchart TD
    A[08:30 - Espaço reduzido em disco] --> B[08:35 - Backup iniciado]
    B --> C[08:40 - Falha na execução do backup]
    C --> D[Hipótese de insuficiência de armazenamento]
    D --> E{Causa confirmada?}
    E -->|Não| F[Investigar destino e capacidade disponível]
    F --> G[Analisar logs específicos do backup]
```

A sequência cronológica permite levantar uma hipótese, mas não comprova uma relação causal.

Não foi confirmado se o backup utilizava o armazenamento afetado ou se a capacidade disponível era insuficiente.

### 11.5. Evidência, hipótese e causa raiz

| Conceito | Definição | Aplicação no chamado |
|---|---|---|
| Evidência | Informação registrada ou comprovada | Falha na execução do backup |
| Hipótese | Possível explicação para uma falha | Insuficiência de armazenamento |
| Causa raiz | Origem do problema confirmada por investigação | Não identificada |
| Resolução | Correção realizada e validada | Não comprovada |

### 11.6. Próximas ações recomendadas

| Recurso | Verificação recomendada |
|---|---|
| Memória | Verificar consumo e processos responsáveis |
| Armazenamento | Verificar utilização e capacidade disponível |
| Backup | Identificar destino e analisar logs específicos |
| Banco de dados | Validar conectividade e disponibilidade |
| Autenticação | Investigar registros e mecanismos de acesso |

Comandos que podem auxiliar em verificações posteriores:

```bash
free -h
df -h
top
```

Essas verificações representam recomendações de continuidade da investigação, e não ações corretivas executadas neste chamado.

!!! warning "Reprocessamento de backup"
    Antes de realizar um backup manual, é necessário verificar a capacidade disponível, o impacto operacional, o destino do backup e a autorização para execução.

### 11.7. Status do incidente

O último registro do arquivo informa que o servidor estava operacional às 08h45.

Entretanto, não foram identificadas evidências suficientes para confirmar a resolução das falhas de banco de dados, autenticação e backup.

O incidente permanece em investigação.

---

## 12. Troubleshooting

### 12.1. Criação de diretório no local incorreto

**Sintoma:**

```text
Permission denied
```

**Possível causa:**

Utilização de um caminho absoluto iniciado por / quando o objetivo era criar um diretório dentro da pasta pessoal.

Exemplo incorreto:

```bash
mkdir /lab_arquivos
```

Exemplo adequado ao laboratório:

```bash
mkdir ~/lab_arquivos
```

**Prevenção:**

Confirmar o diretório de trabalho e o caminho antes da execução.

```bash
pwd
ls -la
```

### 12.2. Redirecionamento com permissões insuficientes

**Sintoma:**

```text
Permission denied
```

O comando abaixo pode falhar quando o arquivo de destino exige privilégios administrativos:

```bash
sudo echo "Conteudo" > /caminho/protegido/arquivo.txt
```

Isso acontece porque o redirecionamento é realizado pelo shell atual, e não pelo comando executado com sudo.

Alternativa, quando autorizada:

```bash
echo "Conteudo" | sudo tee /caminho/protegido/arquivo.txt
```

Para adicionar conteúdo:

```bash
echo "Conteudo adicional" | sudo tee -a /caminho/protegido/arquivo.txt
```

### 12.3. Diretório de trabalho removido

**Sintoma:**

O usuário permanece em um diretório que foi excluído durante uma operação.

**Procedimento:**

```bash
cd ~
pwd
```

**Prevenção:**

Sair do diretório antes de removê-lo e validar o caminho de destino.

### 12.4. Pesquisa incorreta com find

Exemplo incorreto:

```bash
find . -type "*.bak"
```

A opção -type identifica o tipo de recurso, não sua extensão.

Exemplo correto:

```bash
find . -type f -name "*.bak"
```

### 12.5. Arquivo não localizado pelo locate

**Possível causa:**

Base de indexação desatualizada.

**Procedimento:**

```bash
sudo updatedb
locate nome-do-arquivo.txt
```

Alternativa:

```bash
find . -type f -name "nome-do-arquivo.txt"
```

### 12.6. grep aguardando entrada

**Sintoma:**

O comando permanece aguardando informações.

Exemplo:

```bash
grep -E "ERROR|WARNING"
```

**Causa:**

Nenhum arquivo ou fluxo de entrada foi informado.

**Correção:**

```bash
grep -E "ERROR|WARNING" sistema-original.log
```

### 12.7. Expressão regular interpretada pelo shell

**Sintoma:**

```text
command not found
```

Exemplo incorreto:

```bash
grep -E {ERROR|WARNING} sistema-original.log
```

**Causa:**

O operador | foi interpretado pelo shell como um pipe.

**Correção:**

```bash
grep -E "ERROR|WARNING" sistema-original.log
```

### 12.8. Utilização incorreta de colchetes

Exemplo incorreto:

```bash
grep -E [ERROR | WARNING] sistema-original.log
```

Os colchetes representam conjuntos de caracteres em expressões regulares, e não alternativas entre palavras completas.

**Correção:**

```bash
grep -E "ERROR|WARNING" sistema-original.log
```

### 12.9. Redirecionamento para diretório

**Sintoma:**

```text
Is a directory
```

Exemplo incorreto:

```bash
grep -E "ERROR|WARNING" sistema-original.log > ../relatorios/
```

**Correção:**

```bash
grep -E "ERROR|WARNING" sistema-original.log > ../relatorios/eventos-criticos.txt
```

O destino do redirecionamento deve ser um arquivo ou outro recurso apropriado para receber a saída.

### 12.10. Relatório vazio

**Possíveis causas:**

- Padrão de pesquisa incorreto.
- Ausência de registros correspondentes.
- Arquivo de origem incorreto.
- Erro durante a execução do comando.

**Diagnóstico:**

```bash
ls -l relatorio.txt
wc -l relatorio.txt
cat relatorio.txt
```

Antes de gerar novamente o relatório, executar a pesquisa sem redirecionamento e validar o resultado.

### 12.11. Parâmetro incorreto no wc

Exemplo incorreto:

```bash
wc -n arquivo.txt
```

Exemplo correto:

```bash
wc -l arquivo.txt
```

Consultar as opções disponíveis:

```bash
wc --help
```

### 12.12. Padronização de nomes

Pequenas diferenças na nomenclatura podem dificultar a localização de arquivos ou comprometer scripts que dependam de nomes específicos.

Exemplos:

```text
eventos-criticos.xt
eventos_criticos.txt
eventos-criticos.txt
```

O padrão definido para o chamado foi:

```text
eventos-criticos.txt
```

Procedimento de renomeação, quando necessário:

```bash
mv eventos_criticos.txt eventos-criticos.txt
```

[Consultar base completa de troubleshooting](../troubleshooting/README.md)

---

## 13. Consulta de documentação e ajuda

A consulta à documentação dos comandos é uma prática importante para a administração de sistemas.

Exemplos:

```bash
ls --help
grep --help
find --help
wc --help
```

Consulta aos manuais, quando disponíveis:

```bash
man ls
man grep
man find
man diff
```

Durante as atividades, a consulta ao ls --help auxiliou na identificação da opção -R para listagem recursiva.

---

## 14. Resumo dos comandos estudados

| Comando | Finalidade |
|---|---|
| pwd | Identificar diretório atual |
| cd | Navegar entre diretórios |
| ls | Listar arquivos e diretórios |
| mkdir | Criar diretórios |
| touch | Criar arquivos ou atualizar timestamps |
| cp | Copiar arquivos e diretórios |
| mv | Movimentar ou renomear recursos |
| rm | Remover arquivos e diretórios |
| rmdir | Remover diretórios vazios |
| find | Pesquisar diretamente no sistema de arquivos |
| locate | Pesquisar utilizando base indexada |
| updatedb | Atualizar a base de indexação |
| cat | Exibir conteúdo |
| less | Visualizar conteúdo de maneira paginada |
| head | Exibir primeiras linhas |
| tail | Exibir últimas linhas |
| grep | Pesquisar padrões de texto |
| wc | Contabilizar linhas, palavras e bytes |
| echo | Exibir texto e valores |
| tee | Exibir e gravar dados |
| diff | Comparar arquivos |

[Consultar catálogo completo de comandos](../comandos/catalogo-de-comandos.md)

---

## 15. Boas práticas aplicadas

- Confirmar o diretório atual antes de realizar alterações.
- Utilizar caminhos absolutos e relativos conscientemente.
- Evitar privilégios administrativos desnecessários.
- Validar arquivos antes de operações destrutivas.
- Preservar os arquivos de origem durante investigações.
- Separar evidências de relatórios produzidos.
- Padronizar nomes de arquivos e diretórios.
- Testar pesquisas antes de redirecionar resultados.
- Evitar duplicação de registros.
- Preservar a ordem original dos eventos.
- Comparar conteúdos quando necessário.
- Consultar a documentação dos comandos.
- Diferenciar evidências de hipóteses.
- Não declarar incidentes resolvidos sem validação.
- Registrar procedimentos e resultados técnicos.

## 16. Conhecimentos desenvolvidos

Ao longo desta aula, foram desenvolvidas competências relacionadas à administração do sistema de arquivos Linux, pesquisa de informações, manipulação de conteúdo, organização de evidências e investigação de incidentes.

As atividades permitiram aplicar comandos Linux em situações que representam demandas de suporte técnico e administração de infraestrutura.

A simulação do Chamado 008 consolidou esses conhecimentos por meio de um processo estruturado de coleta, classificação, validação e interpretação de registros.

## 17. Próxima etapa

Aula 04 — Processos, serviços e pacotes.

Os próximos estudos serão direcionados à administração de processos, gerenciamento de serviços e instalação e manutenção de pacotes em sistemas Linux.

[Consultar planejamento das próximas aulas](planejamento-aulas-03-a-05.md)

---

## Navegação

- [Página inicial](../index.md)
- [Aula anterior — Usuários, grupos e permissões](aula-02-usuarios-grupos-permissoes.md)
- [Chamado 008 — Análise de incidentes](../chamados/chamado-008.md)
- [Catálogo de comandos](../comandos/catalogo-de-comandos.md)
- [Base de troubleshooting](../troubleshooting/README.md)

---

**Administração de Sistemas Linux — Da teoria à prática.**
