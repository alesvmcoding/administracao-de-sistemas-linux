# Catálogo de comandos

Lista consolidada dos comandos estudados e referenciados nas Aulas 01 a 05 e nos Chamados 001 a 010. A presença no catálogo indica que o comando foi estudado ou usado como referência técnica, não necessariamente que cada execução possui saída de terminal arquivada.

## 1. Identificação e recursos do sistema

| Comando | Finalidade registrada |
|---|---|
| `hostname` | Identificar o nome do servidor |
| `whoami` | Identificar o usuário conectado |
| `id [usuario]` | Consultar UID, GID e grupos do usuário |
| `cat /etc/os-release` | Identificar a distribuição Linux |
| `uptime` | Consultar tempo de atividade e carga média |
| `free -h` | Consultar utilização de memória RAM e swap |
| `df -h /` | Consultar utilização de blocos do sistema de arquivos raiz |
| `df -i /` | Consultar utilização de inodes do sistema de arquivos raiz |
| `date` / `timedatectl` | Consultar data, hora e fuso horário ativo do servidor |
| `top` | Monitorar processos e consumo de recursos em tempo real |
| `pwd` | Consultar o diretório de trabalho atual |

## 2. Redes e conectividade

| Comando | Finalidade registrada |
|---|---|
| `ip addr` / `ip -br addr` | Consultar interfaces e endereços IP |
| `ip route` | Consultar tabela de roteamento e gateway padrão |
| `ping -c 4 destino` | Testar conectividade local, gateway, IP externo ou DNS |
| `cat /etc/resolv.conf` | Consultar o arquivo de resolução DNS configurado no sistema *(referência complementar)* |
| `resolvectl status` | Consultar servidores DNS ativos por interface no Ubuntu Server (`systemd-resolved`) *(referência complementar)* |
| `resolvectl query dominio` | Testar resolução de nomes diretamente pelo resolvedor DNS sem depender de ICMP *(referência complementar)* |
| `getent hosts dominio` | Testar resolução de nomes pelo sistema (`/etc/hosts` e DNS) sem depender de ICMP *(referência complementar)* |
| `sudo ss -tlnp` | Consultar portas TCP em escuta e processos associados |
| `ssh -p 2222 usuario@127.0.0.1` | Conectar ao servidor Linux via porta redirecionada no host |

## 3. Processos, serviços e pacotes

| Comando | Finalidade registrada |
|---|---|
| `ps aux` / `ps -ef` | Listar processos ativos, usuários, estados (`R`, `S`, `T`), consumo e relação `PID`/`PPID` |
| `top` | Monitorar processos, carga média e consumo de CPU/memória em tempo real |
| `htop` | Monitorar e gerenciar processos em interface interativa com visualização em árvore |
| `jobs` | Listar tarefas suspensas ou em segundo plano controladas pela sessão atual do shell |
| `bg [%n]` | Retomar uma tarefa suspensa em segundo plano |
| `fg [%n]` | Retornar uma tarefa em segundo plano ou suspensa para o primeiro plano |
| `kill [-15\|-9] PID` | Enviar sinais a um processo pelo `PID` (priorizando `SIGTERM`/15 antes de `SIGKILL`/9) |
| `pkill [-sinal] padrao` | Enviar sinais a processos selecionados por nome ou critério |
| `sudo apt update` | Atualizar índices dos repositórios sem instalar ou atualizar pacotes |
| `apt list --upgradable` | Listar pacotes com atualizações disponíveis |
| `apt policy pacote` | Consultar versão instalada, versão candidata e repositórios de origem do pacote |
| `sudo apt upgrade [--simulate]` | Atualizar pacotes instalados (ou simular atualização) |
| `sudo apt install pacote` | Instalar um pacote e suas dependências após conferência |
| `sudo apt remove pacote` | Remover arquivos do pacote preservando arquivos de configuração |
| `sudo apt purge pacote` | Remover o pacote e os arquivos de configuração gerenciados |
| `sudo apt autoremove` | Remover explicitamente dependências órfãs não mais necessárias |
| `systemctl status servico` | Consultar estado detalhado da unidade, `Main PID` e logs recentes |
| `systemctl --failed --no-pager` | Listar unidades do `systemd` em estado de falha |
| `systemctl is-active servico` | Verificar se o serviço está ativo na execução atual |
| `systemctl is-enabled servico` | Verificar se a inicialização automática no boot está habilitada |
| `systemctl is-failed servico` | Verificar se a unidade encontra-se em estado de falha |
| `sudo systemctl start\|stop\|reload\|restart servico` | Iniciar, parar, recarregar configuração ou reiniciar um serviço |
| `sudo systemctl enable [--now] servico` | Habilitar inicialização automática no boot (e opcionalmente iniciar) |
| `sudo systemctl disable servico` | Desabilitar inicialização automática no boot |
| `journalctl -u servico -n 15 --no-pager` | Consultar os últimos registros de log de uma unidade específica sem paginador |
| `journalctl -xeu servico --no-pager` | Consultar logs detalhados com mensagens explicativas para diagnóstico de falhas |
| `journalctl --list-boots` | Listar inicializações registradas no journal com índice relativo, Boot ID e janela temporal |
| `journalctl -b [-1]` | Filtrar registros do boot atual (`0`) ou anterior (`-1`) |
| `journalctl -t identificador` | Filtrar registros pelo campo `SYSLOG_IDENTIFIER` (como tags do `logger -t`) |
| `journalctl -p nivel` | Filtrar pela severidade RFC 5424 indicada e todas as mais graves (`0` a `7`) |
| `journalctl --since ... --until ...` | Recortar eventos por período absoluto ou relativo (`systemd.time(7)`) |
| `journalctl -f` | Acompanhar novos registros em tempo real |
| `journalctl -k` | Exibir somente mensagens do kernel no journal |
| `journalctl --disk-usage` | Consultar espaço em disco ocupado pelos arquivos do journal |
| `sudo dmesg -T` | Ler o *kernel ring buffer* com data e hora legíveis |
| `logger -t tag -p nivel msg` | Enviar mensagem controlada ao syslog/journal para testes e auditoria |
| `logrotate` | Gerenciar rotação, compressão e descarte automático de arquivos de log em `/etc/logrotate.d/` |
| `sudo sshd -t` | Validar a sintaxe da configuração do OpenSSH (`/etc/ssh/sshd_config`) antes de `reload`/`restart` *(referência complementar)* |

## 4. Identidade, usuários, grupos e revogação

| Comando | Finalidade registrada |
|---|---|
| `groups usuario` | Consultar grupos do usuário |
| `getent passwd usuario` | Consultar informações cadastrais da conta |
| `getent group grupo` | Consultar informações de um grupo |
| `sudo adduser usuario` | Criar conta de usuário |
| `sudo groupadd grupo` | Criar grupo no sistema |
| `sudo usermod -aG grupo usuario` | Acrescentar grupo suplementar preservando associações existentes |
| `sudo usermod -G grupo usuario` | Substituir lista de grupos suplementares (conferir antes de usar) |
| `sudo usermod -g grupo usuario` | Alterar grupo principal |
| `sudo usermod --expiredate 1 usuario` | Definir expiração da conta |
| `sudo gpasswd -d usuario grupo` | Remover usuário de um grupo suplementar |
| `su - usuario` | Iniciar sessão como outro usuário |
| `sudo passwd -l usuario` | Bloquear a senha da conta do usuário |
| `sudo passwd -S usuario` | Consultar estado da senha (`P`, `L`, `NP`) |
| `sudo chage -l usuario` | Consultar informações de expiração da conta |
| `who` / `who \| grep -w usuario` | Consultar sessões registradas |
| `pgrep -a -u usuario` | Consultar processos ativos associados ao usuário |
| `ps -u usuario -o pid,user,stat,cmd` | Listar processos do usuário com estado e comando |
| `sudo userdel [-r] usuario` | Remover conta (e, com `-r`, o diretório pessoal e spool) |

## 5. Arquivos, diretórios e permissões

| Comando | Finalidade registrada |
|---|---|
| `mkdir [-p]` | Criar diretório (e pais necessários com `-p`) |
| `touch` | Criar arquivo vazio ou atualizar timestamps |
| `echo` | Exibir texto ou redirecionar conteúdo (`>`, `>>`) |
| `tee [-a]` | Escrever em arquivo (com `sudo`) e na saída padrão |
| `chmod` | Alterar permissões numéricas ou simbólicas |
| `chown` | Alterar proprietário e/ou grupo proprietário |
| `chgrp` | Alterar grupo proprietário |
| `ls -l` / `ls -la` / `ls -ld` | Listar detalhes, arquivos ocultos e propriedades do diretório |
| `cat` | Exibir conteúdo de arquivos |
| `nano [arquivo]` / `sudo nano arquivo` | Editar arquivos de texto e configuração no terminal (`Ctrl+O` salvar, `Ctrl+X` sair) *(referência complementar)* |
| `mv` | Mover ou renomear arquivos e diretórios |
| `rm` | Excluir arquivos (conferir o alvo antes da execução) |

## 6. Privilégios administrativos (`sudo`)

| Comando | Finalidade registrada |
|---|---|
| `sudo -l [-U usuario]` | Consultar privilégios `sudo` disponíveis |
| `sudo -k` | Invalidar autenticação `sudo` armazenada |
| `sudo -v` | Validar autenticação `sudo` |

---

## 7. Gerenciamento de arquivos e diretórios

### Navegação

| Comando | Finalidade |
|---|---|
| `pwd` | Exibir o diretório de trabalho atual |
| `cd /etc` | Acessar um caminho absoluto |
| `cd logs` | Acessar um caminho relativo |
| `cd ..` | Retornar ao diretório pai |
| `cd ~` | Acessar o diretório pessoal |
| `cd -` | Retornar ao diretório anterior |
| `cd /` | Acessar o diretório raiz |

### Referências de caminhos

| Referência | Significado |
|---|---|
| `/` | Diretório raiz |
| `~` | Diretório pessoal do usuário |
| `.` | Diretório atual |
| `..` | Diretório pai |

### Listagem de arquivos

| Comando | Finalidade |
|---|---|
| `ls` | Listar arquivos e diretórios |
| `ls -l` | Exibir informações detalhadas |
| `ls -a` | Incluir arquivos ocultos |
| `ls -la` | Exibir informações detalhadas, incluindo arquivos ocultos |
| `ls -lh` | Exibir tamanhos em formato legível |
| `ls -R` | Listar diretórios recursivamente |
| `ls -ld diretorio` | Exibir informações do próprio diretório |
| `ls -lt` | Ordenar pela data de modificação |
| `ls -lS` | Ordenar pelo tamanho |
| `ls -ltr` | Ordenar pela data de modificação em ordem inversa |

Exemplos:

```bash
ls -la /etc
ls -lh /var/log
ls -R ~/lab_arquivos
ls -ld /opt
```

### Criação de arquivos e diretórios

| Comando | Finalidade |
|---|---|
| `mkdir diretorio` | Criar um diretório |
| `mkdir -p caminho/diretorio` | Criar diretórios intermediários quando necessário |
| `mkdir dir1 dir2 dir3` | Criar múltiplos diretórios |
| `touch arquivo.txt` | Criar um arquivo vazio ou atualizar timestamps |
| `touch arquivo1.txt arquivo2.txt` | Criar ou atualizar múltiplos arquivos |

Exemplo:

```bash
mkdir -p ~/lab_arquivos/relatorios
touch ~/lab_arquivos/relatorios/status.txt
```

### Cópia de arquivos

| Comando | Finalidade |
|---|---|
| `cp origem destino` | Copiar um arquivo |
| `cp -r origem destino` | Copiar diretórios recursivamente |
| `cp -p origem destino` | Solicitar preservação de atributos |
| `cp -i origem destino` | Solicitar confirmação antes de sobrescrever |
| `cp -v origem destino` | Exibir informações da operação |

Exemplos:

```bash
cp status.txt status.bak
cp -p sistema.log sistema-original.log
cp -r relatorios backups/
```

!!! note "Preservação de atributos"
    A opção -p solicita a preservação do modo, propriedade e timestamps, quando permitido.

    A igualdade de conteúdo e de metadados deve ser validada separadamente quando necessário.

### Movimentação e renomeação

| Comando | Finalidade |
|---|---|
| `mv origem destino` | Movimentar ou renomear um recurso |
| `mv -i origem destino` | Solicitar confirmação antes de sobrescrever |
| `mv -v origem destino` | Exibir informações da operação |
| `mv arquivo1 arquivo2 destino/` | Movimentar múltiplos arquivos |

Exemplos:

```bash
mv status.txt status.bak
mv status.bak backups/
mv alertas.txt erros.txt informativos.txt relatorios/
```

### Exclusão de arquivos e diretórios

| Comando | Finalidade |
|---|---|
| `rm arquivo.txt` | Excluir um arquivo |
| `rm -i arquivo.txt` | Solicitar confirmação antes da exclusão |
| `rm -r diretorio` | Excluir um diretório e seu conteúdo |
| `rm -f arquivo.txt` | Remover sem solicitar confirmação |
| `rmdir diretorio` | Excluir um diretório vazio |

!!! danger "Operações destrutivas"
    Antes de executar comandos de exclusão, confirme o caminho, o conteúdo e a necessidade da operação.

    Sempre que possível, use rm -i ou rmdir.

---

## 8. Pesquisa de arquivos e diretórios

### find

Realiza pesquisas diretamente na estrutura do sistema de arquivos.

Sintaxe:

```bash
find CAMINHO CRITERIOS
```

### Pesquisa por nome e tipo

| Comando | Finalidade |
|---|---|
| `find . -name "arquivo.txt"` | Pesquisar pelo nome exato |
| `find . -iname "ARQUIVO.TXT"` | Pesquisar ignorando maiúsculas e minúsculas |
| `find . -type f` | Pesquisar arquivos regulares |
| `find . -type d` | Pesquisar diretórios |
| `find . -type l` | Pesquisar links simbólicos |
| `find . -type f -name "*.log"` | Pesquisar arquivos com extensão .log |
| `find . -type d -empty` | Pesquisar diretórios vazios |
| `find . -type f -empty` | Pesquisar arquivos vazios |

### Tipos de recursos

| Parâmetro | Tipo |
|---|---|
| `-type f` | Arquivo regular |
| `-type d` | Diretório |
| `-type l` | Link simbólico |
| `-type b` | Dispositivo de bloco |
| `-type c` | Dispositivo de caractere |
| `-type s` | Socket |
| `-type p` | Pipe nomeado |

### Pesquisa por proprietário e grupo

```bash
find ~/lab_arquivos -type f -user lab_user
find /opt -group equipe_suporte
```

### Pesquisa por tamanho

| Comando | Finalidade |
|---|---|
| `find . -type f -size +10M` | Pesquisar arquivos maiores que 10 MiB |
| `find . -type f -size 0c` | Pesquisar arquivos com zero bytes |

### Pesquisa por data de modificação

| Comando | Intervalo |
|---|---|
| `find . -type f -mtime 0` | Menos de 24 horas |
| `find . -type f -mtime -1` | Menos de 24 horas |
| `find . -type f -mtime 1` | Entre 24 e menos de 48 horas |
| `find . -type f -mtime +1` | 48 horas ou mais |
| `find . -type f -mtime -7` | Menos de sete dias |
| `find . -type f -mmin -30` | Menos de 30 minutos |

### Limitação da profundidade

```bash
find . -maxdepth 1 -type f
find . -maxdepth 2 -type d
```

A opção -maxdepth limita a profundidade da pesquisa a partir do caminho informado.

!!! tip "Pesquisa por extensão"
    Use -name ou -iname para pesquisar extensões.

    O parâmetro -type identifica o tipo do recurso.

    Proteja padrões como "*.txt" e "*.log" com aspas.

---

### locate

Realiza pesquisas utilizando uma base de dados indexada de caminhos.

| Comando | Finalidade |
|---|---|
| `sudo apt install plocate` | Instalar o pacote plocate |
| `sudo updatedb` | Atualizar a base de indexação |
| `locate arquivo.txt` | Pesquisar caminhos correspondentes |
| `locate -i arquivo.txt` | Pesquisar ignorando maiúsculas e minúsculas |
| `command -v locate` | Verificar a disponibilidade do comando |

Exemplo:

```bash
sudo updatedb
locate status.txt
```

### Comparação entre find e locate

| Característica | find | locate |
|---|---|---|
| Pesquisa direta | Sim | Não |
| Utiliza base indexada | Não | Sim |
| Arquivos recém-criados | Localiza diretamente | Depende da atualização do índice |
| Pesquisa por tamanho | Sim | Não diretamente |
| Pesquisa por proprietário | Sim | Não diretamente |
| Pesquisa por data | Sim | Não diretamente |
| Velocidade | Variável | Geralmente elevada |

!!! note "Limitações da pesquisa indexada"
    Um arquivo pode existir no sistema e ainda não estar presente na base de indexação.

    Também podem existir caminhos indexados que já não correspondem a arquivos existentes.

    As pesquisas estão sujeitas às permissões e configurações do ambiente.

---

## 9. Visualização de conteúdo

### cat

Exibe ou concatena o conteúdo de arquivos.

```bash
cat arquivo.txt
cat arquivo1.txt arquivo2.txt
```

| Comando | Finalidade |
|---|---|
| `cat arquivo.txt` | Exibir conteúdo |
| `cat -n arquivo.txt` | Exibir conteúdo com numeração de linhas |
| `cat arquivo1.txt arquivo2.txt` | Exibir o conteúdo de múltiplos arquivos |

### less

Permite visualizar arquivos de maneira paginada.

```bash
less /var/log/syslog
```

O arquivo informado precisa existir no ambiente.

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

### head

Exibe as primeiras linhas de um arquivo.

| Comando | Finalidade |
|---|---|
| `head arquivo.txt` | Exibir as primeiras dez linhas |
| `head -n 3 arquivo.txt` | Exibir as primeiras três linhas |
| `head -n 20 arquivo.txt` | Exibir as primeiras vinte linhas |

### tail

Exibe as últimas linhas de um arquivo.

| Comando | Finalidade |
|---|---|
| `tail arquivo.txt` | Exibir as últimas dez linhas |
| `tail -n 5 arquivo.txt` | Exibir as últimas cinco linhas |
| `tail -n 20 arquivo.txt` | Exibir as últimas vinte linhas |
| `tail -f arquivo.log` | Acompanhar novos registros adicionados ao arquivo |

Para interromper o acompanhamento contínuo, use Ctrl+C.

### wc

Contabiliza informações relacionadas ao conteúdo de arquivos.

| Comando | Finalidade |
|---|---|
| `wc arquivo.txt` | Exibir quantidade de linhas, palavras e bytes |
| `wc -l arquivo.txt` | Contar caracteres de nova linha |
| `wc -w arquivo.txt` | Contar palavras |
| `wc -c arquivo.txt` | Contar bytes |
| `wc -m arquivo.txt` | Contar caracteres |
| `wc -l *.txt` | Contabilizar linhas de múltiplos arquivos |

Exemplo:

```bash
wc -l sistema.log
```

!!! note "Contagem de registros"
    O wc -l contabiliza caracteres de nova linha.

    Em logs nos quais todos os registros terminam com uma quebra de linha, o resultado corresponde à quantidade de registros.

---

## 10. Pesquisa textual

### grep

Localiza linhas que correspondam a determinado padrão.

Sintaxe:

```bash
grep [OPCOES] "PADRAO" ARQUIVO
```

### Principais parâmetros

| Comando | Finalidade |
|---|---|
| `grep "ERROR" sistema.log` | Pesquisar linhas contendo ERROR |
| `grep -i "backup" sistema.log` | Ignorar maiúsculas e minúsculas |
| `grep -n "WARNING" sistema.log` | Exibir números das linhas |
| `grep -v "INFO" sistema.log` | Exibir linhas que não correspondem ao padrão |
| `grep -c "ERROR" sistema.log` | Contar linhas correspondentes |
| `grep -w "ERROR" sistema.log` | Pesquisar palavras completas |
| `grep -r "ERROR" logs/` | Pesquisar recursivamente |
| `grep -E "ERROR\|WARNING" sistema.log` | Utilizar expressões regulares estendidas |
| `grep -F "texto" arquivo.txt` | Pesquisar texto literal |
| `grep -e "ERROR" -e "WARNING" sistema.log` | Pesquisar múltiplos padrões |

### Expressões regulares

| Expressão | Significado |
|---|---|
| `ERROR\|WARNING` | ERROR ou WARNING, em regex estendida |
| `^ERROR` | Linha iniciada por ERROR |
| `ERROR$` | Linha terminada por ERROR |
| `[ABC]` | Um caractere A, B ou C |
| `[0-9]` | Um caractere numérico |
| `.` | Qualquer caractere, exceto quebra de linha |
| `*` | Zero ou mais ocorrências do elemento anterior |
| `+` | Uma ou mais ocorrências do elemento anterior, em regex estendida |
| `(ERROR\|WARNING)` | Agrupamento de alternativas, em regex estendida |

### Pesquisa por múltiplos eventos

```bash
grep -E "ERROR|WARNING" sistema.log
```

Alternativa:

```bash
grep -e "ERROR" -e "WARNING" sistema.log
```

### Pesquisa por classificação do evento

Para o formato de log usado no laboratório, também é possível usar um padrão mais específico:

```bash
grep -E "^[0-9]{2}:[0-9]{2} (ERROR|WARNING) " sistema.log
```

Esse exemplo complementar considera registros iniciados pelo horário, seguido da classificação.

### Códigos de saída do grep

| Código | Significado |
|---|---|
| 0 | Uma ou mais linhas correspondentes |
| 1 | Nenhuma linha correspondente |
| 2 | Erro durante a execução |

!!! warning "Interpretação do shell"
    O operador | deve permanecer dentro das aspas quando usado como parte de uma expressão regular.

    Fora das aspas, ele é interpretado pelo shell como um pipe.

---

## 11. Pipes e redirecionamentos

### Fluxos padrão

| Identificador | Fluxo | Finalidade |
|---|---|---|
| 0 | stdin | Entrada padrão |
| 1 | stdout | Saída padrão |
| 2 | stderr | Saída de erros |

### Operadores

| Operador | Finalidade |
|---|---|
| `>` | Redirecionar e sobrescrever a saída padrão |
| `>>` | Adicionar a saída padrão ao final de um arquivo |
| `<` | Redirecionar a entrada padrão |
| `2>` | Redirecionar e sobrescrever a saída de erros |
| `2>>` | Adicionar a saída de erros ao final de um arquivo |
| `2>&1` | Direcionar a saída de erros para o destino atual da saída padrão |
| `\|` | Encaminhar a saída padrão para outro comando |

### Exemplos de aplicação

Criar ou sobrescrever um arquivo:

```bash
echo "Servidor operacional" > status.txt
```

Adicionar conteúdo:

```bash
echo "Novo registro" >> status.txt
```

Contabilizar eventos de erro:

```bash
grep "ERROR" sistema.log | wc -l
```

Gerar relatório de eventos críticos:

```bash
grep -E "ERROR|WARNING" sistema.log > eventos-criticos.txt
```

Armazenar erros de uma pesquisa:

```bash
find /opt -type f 2> erros-pesquisa.txt
```

Armazenar saída padrão e saída de erros no mesmo arquivo:

```bash
find /opt -type f > resultado.txt 2>&1
```

!!! warning "Sobrescrita de arquivos"
    O operador > pode truncar o conteúdo do arquivo de destino antes mesmo da execução do comando.

    Confirme o caminho e teste a pesquisa antes de realizar o redirecionamento.

    Nunca use o próprio arquivo de origem como destino de um redirecionamento que possa sobrescrevê-lo.

---

## 12. Escrita e manipulação de conteúdo

### echo

Exibe textos e valores.

```bash
echo "Servidor operacional"
echo "Servidor operacional" > status.txt
echo "Novo registro" >> status.txt
```

### tee

Recebe informações pela entrada padrão, grava em arquivos e também exibe o conteúdo na saída padrão.

| Comando | Finalidade |
|---|---|
| `tee arquivo.txt` | Gravar dados recebidos pela entrada padrão |
| `tee -a arquivo.txt` | Adicionar dados ao final do arquivo |
| `sudo tee arquivo.txt` | Gravar com privilégios administrativos |
| `sudo tee -a arquivo.txt` | Adicionar conteúdo com privilégios administrativos |

Exemplos:

```bash
echo "Servidor operacional" | tee status.txt
```

```bash
echo "Novo registro" | tee -a status.txt
```

Exemplo para um caminho protegido, quando autorizado:

```bash
echo "Conteudo" | sudo tee /caminho/protegido/arquivo.txt
```

!!! note "sudo e redirecionamentos"
    Colocar sudo antes do echo não eleva automaticamente os privilégios do redirecionamento realizado pelo shell.

    O sudo tee pode ser usado quando a escrita administrativa for necessária e autorizada.

---

## 13. Comparação de arquivos e validação

### diff

Compara o conteúdo de arquivos e apresenta diferenças.

| Comando | Finalidade |
|---|---|
| `diff arquivo1 arquivo2` | Comparar o conteúdo |
| `diff -q arquivo1 arquivo2` | Informar se existem diferenças |
| `diff -u arquivo1 arquivo2` | Exibir diferenças em formato unificado |
| `diff -r diretorio1 diretorio2` | Comparar diretórios recursivamente |

Exemplo aplicado no Chamado 008:

```bash
diff ~/lab_arquivos/logs/sistema.log ~/lab_arquivos/chamado-008/evidencias/sistema-original.log
```

### Código de saída

```bash
echo $?
```

A variável especial $? contém o código de saída do último comando executado.

| Código do diff | Significado |
|---|---|
| 0 | Nenhuma diferença encontrada |
| 1 | Diferenças encontradas |
| 2 | Erro durante a comparação |

!!! tip "Validação imediata"
    Execute echo $? imediatamente após o comando que deseja verificar.

    Caso outro comando seja executado antes, o código de saída anterior será substituído.

### Consulta de metadados

Comandos complementares:

```bash
ls -l arquivo.txt
stat arquivo.txt
```

O stat permite consultar informações detalhadas sobre um arquivo, incluindo tamanho, inode, permissões, proprietário e timestamps disponíveis.

!!! note "Integridade do conteúdo"
    A igualdade de conteúdo identificada pelo diff não comprova a igualdade de todos os metadados nem a autenticidade histórica da evidência.

---

## 14. Receitas práticas de administração Linux

### Localizar arquivos de log

```bash
find ~/lab_arquivos -type f -name "*.log"
```

### Localizar arquivos vazios

```bash
find ~/lab_arquivos -type f -empty
```

### Localizar diretórios vazios

```bash
find ~/lab_arquivos -type d -empty
```

### Localizar arquivos modificados nas últimas 24 horas

```bash
find ~/lab_arquivos -type f -mtime -1
```

### Localizar arquivos modificados nos últimos 30 minutos

```bash
find ~/lab_arquivos -type f -mmin -30
```

### Localizar arquivos de um proprietário

```bash
find ~/lab_arquivos -type f -user lab_user
```

### Consultar os últimos registros de um log

```bash
tail -n 20 sistema.log
```

### Acompanhar novos registros

```bash
tail -f sistema.log
```

### Contabilizar eventos de erro

```bash
grep -c "ERROR" sistema.log
```

Alternativa:

```bash
grep "ERROR" sistema.log | wc -l
```

### Pesquisar eventos relacionados ao backup

```bash
grep -i "backup" sistema.log
```

### Identificar alertas e erros

```bash
grep -E "ERROR|WARNING" sistema.log
```

### Gerar relatórios de eventos

A partir do diretório do chamado:

```bash
cd ~/lab_arquivos/chamado-008

grep "INFO" evidencias/sistema-original.log > relatorios/informativos.txt

grep "WARNING" evidencias/sistema-original.log > relatorios/alertas.txt

grep "ERROR" evidencias/sistema-original.log > relatorios/erros.txt

grep -E "ERROR|WARNING" evidencias/sistema-original.log > relatorios/eventos-criticos.txt
```

### Validar a quantidade de registros

```bash
wc -l relatorios/*.txt
```

Resultado esperado no Chamado 008:

```text
2 relatorios/alertas.txt
3 relatorios/erros.txt
5 relatorios/eventos-criticos.txt
5 relatorios/informativos.txt
15 total
```

O relatório consolidado contém registros já presentes nos relatórios individuais.

### Validar a organização das evidências

```bash
ls -R ~/lab_arquivos/chamado-008
```

### Comparar a evidência com o arquivo de origem

```bash
diff ~/lab_arquivos/logs/sistema.log ~/lab_arquivos/chamado-008/evidencias/sistema-original.log
echo $?
```

Resultado registrado no laboratório:

```text
0
```

---

## 15. Processos, serviços e pacotes (Aula 04)

### Monitoramento de processos (`ps`, `top`, `htop`)

| Comando | Finalidade |
|---|---|
| `ps aux` | Exibir fotografia instantânea de todos os processos com usuário, CPU, memória e estado (`STAT`) |
| `ps -ef` | Exibir todos os processos destacando `PID`, `PPID` e relação pai/filho |
| `ps -eo pid,ppid,user,stat,%cpu,%mem,cmd --sort=-%cpu` | Consultar colunas específicas ordenadas por consumo de CPU |
| `top` | Monitorar carga, CPU, memória e processos em tempo real |
| `htop` | Monitorar processos interativamente com barras de recursos, filtro e visão em árvore |

Exemplos:

```bash
ps aux
ps -ef | grep -i sshd
top
htop
```

### Sinais e controle de jobs (`kill`, `pkill`, `jobs`, `bg`, `fg`)

| Comando | Finalidade |
|---|---|
| `kill PID` / `kill -15 PID` | Solicitar encerramento gracioso (`SIGTERM`) permitindo limpeza segura pelo processo |
| `kill -9 PID` | Forçar encerramento imediato (`SIGKILL`) apenas como último recurso quando `SIGTERM` não responde |
| `pkill padrao` | Enviar sinal (`SIGTERM` por padrão) a processos correspondentes ao nome/critério (conferir antes com `pgrep -a`) |
| `jobs` | Listar tarefas suspensas ou em segundo plano na sessão atual do terminal |
| `bg %1` | Retomar em segundo plano uma tarefa suspensa com `Ctrl+Z` (estado `T`) |
| `fg %1` | Trazer uma tarefa de volta ao primeiro plano no terminal |

!!! warning "Encerramento seguro de processos"
    Priorize sempre `kill PID` (`SIGTERM`, sinal `15`) antes de recorrer a `kill -9 PID` (`SIGKILL`, sinal `9`). Antes de utilizar `pkill`, confirme os alvos com `pgrep -a`.

### Serviços e logs no `systemd` (`systemctl`, `journalctl`)

| Comando | Finalidade |
|---|---|
| `systemctl status ssh` | Consultar estado detalhado da unit `ssh.service`, `Main PID`, habilitação e resumo de logs |
| `systemctl is-active ssh` | Confirmar se o serviço está ativo no momento (`active`, `inactive` ou `failed`) |
| `systemctl is-enabled ssh` | Confirmar se o serviço inicia automaticamente no boot (`enabled` ou `disabled`) |
| `systemctl is-failed ssh` | Verificar se a unidade encontra-se marcada em falha (`failed`) |
| `sudo systemctl reload ssh` | Recarregar configuração em serviço ativo sem derrubar o processo principal |
| `sudo systemctl restart ssh` | Parar e iniciar novamente o serviço após correção de falha ou mudança estrutural |
| `journalctl -u ssh -n 15 --no-pager` | Consultar os 15 últimos registros da unidade `ssh` sem paginação |
| `journalctl -xeu ssh --no-pager` | Investigar detalhes completos de falhas da unidade com explicações adicionais |
| `sudo sshd -t` | Validar a sintaxe do OpenSSH antes de aplicar `reload` ou `restart` *(referência complementar)* |

!!! danger "Diagnóstico antes de reiniciar"
    Após falha de um serviço por alteração de configuração, leia `systemctl status` e `journalctl -xeu <unidade> --no-pager` antes de executar `sudo systemctl restart`. Em serviços ativos que suportam recarga, prefira `reload`.

### Gerenciamento de pacotes (`apt`, `apt policy`)

| Comando | Finalidade |
|---|---|
| `sudo apt update` | Atualizar somente o índice de pacotes dos repositórios |
| `apt policy pacote` | Verificar versão instalada, versão candidata e origem nos repositórios |
| `sudo apt install pacote` | Instalar pacote e dependências após revisar o resumo exibido |
| `sudo apt upgrade` | Atualizar pacotes instalados conforme índices atualizados |
| `sudo apt remove pacote` | Remover o pacote mantendo arquivos de configuração (não executa `autoremove` automaticamente) |
| `sudo apt purge pacote` | Remover o pacote e os arquivos de configuração gerenciados |
| `sudo apt autoremove` | Remover explicitamente dependências órfãs após conferência da lista |

Exemplos práticos do laboratório (`LAB-LINUX-01`):

```bash
sudo apt update
apt policy tree
sudo apt install tree
sudo apt remove tree
```

---

## 16. Consulta de documentação

| Comando | Finalidade |
|---|---|
| `man comando` | Consultar o manual de um comando |
| `comando --help` | Consultar opções disponíveis |
| `command -v comando` | Identificar a disponibilidade e localização do comando |
| `help cd` | Consultar a ajuda de um comando interno do Bash |

Exemplos:

```bash
ls --help
find --help
grep --help
wc --help
man diff
command -v locate
help cd
```

---

## 17. Atalhos úteis do terminal

| Atalho | Finalidade |
|---|---|
| Ctrl+C | Interromper o comando em primeiro plano (`SIGINT`) |
| Ctrl+Z | Suspender o comando em primeiro plano para o estado `T` (`SIGTSTP`) |
| Ctrl+D | Indicar fim da entrada ou encerrar o shell, conforme o contexto |
| Ctrl+L | Limpar a visualização do terminal |
| Ctrl+A | Mover o cursor para o início da linha |
| Ctrl+E | Mover o cursor para o final da linha |
| Ctrl+U | Remover o texto entre o cursor e o início da linha |
| Ctrl+K | Remover o texto entre o cursor e o final da linha |
| Tab | Completar comandos e caminhos |
| Seta para cima | Consultar comandos anteriores |

---

## 18. Boas práticas no uso de comandos

- Confirmar o diretório atual com `pwd`.
- Validar arquivos e caminhos antes de realizar alterações.
- Usar aspas em padrões de pesquisa.
- Consultar a documentação quando necessário.
- Evitar privilégios administrativos desnecessários.
- Testar pesquisas antes de redirecionar resultados.
- Validar códigos de saída.
- Evitar sobrescrita de arquivos de origem.
- Usar operações destrutivas com cautela.
- Preservar evidências durante investigações.
- Documentar procedimentos e resultados.

## 19. Referências práticas

- [Aula 03 — Arquivos e diretórios](../aulas/aula-03-arquivos-e-diretorios.md)
- [Aula 04 — Processos, serviços e pacotes](../aulas/aula-04-processos-servicos-pacotes.md)
- [Aula 05 — Logs e diagnóstico](../aulas/aula-05-logs-e-diagnostico.md)
- [Chamado 008 — Análise de incidentes](../chamados/chamado-008.md)
- [Chamado 009 — Falha no serviço SSH](../chamados/chamado-009.md)
- [Chamado 010 — Diagnóstico integrado de incidentes](../chamados/chamado-010.md)
- [Base de troubleshooting](../troubleshooting/README.md)

---

## 20. Navegação

- [Página inicial](../index.md)
- [Aula 01 — Fundamentos Linux](../aulas/aula-01-fundamentos-linux.md)
- [Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)
- [Aula 03 — Arquivos e diretórios](../aulas/aula-03-arquivos-e-diretorios.md)
- [Aula 04 — Processos, serviços e pacotes](../aulas/aula-04-processos-servicos-pacotes.md)
- [Aula 05 — Logs e diagnóstico](../aulas/aula-05-logs-e-diagnostico.md)
- [Catálogo de chamados](../chamados/README.md)
- [Troubleshooting](../troubleshooting/README.md)
