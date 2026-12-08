# Base de Troubleshooting

Esta seção centraliza os cenários de diagnóstico documentados nos laboratórios e define o modelo padrão para registro de novos incidentes.

## 1. Situação documental

Nenhum incidente histórico completo (com transcrição integral de terminal do início ao fim) foi recuperado dos primeiros laboratórios. Os cenários abaixo representam problemas e correções documentados como referência técnica a partir das aulas e chamados reconstruídos ou parcialmente recuperados.

## 2. Como pensar um troubleshooting Linux (Aulas 01 a 05)

Administrar servidores Linux com segurança exige investigar antes de alterar. Em qualquer incidente real, o administrador atua por camadas, partindo do contexto do servidor e das evidências objetivas até chegar à causa raiz, sem reiniciar serviços às cegas ou aplicar permissões inseguras para "fazer funcionar".

### 2.1. Fluxo mental de investigação

```mermaid
flowchart TD
    A["Sintoma relatado"] --> B["1. Confirmar servidor e usuário (hostname, whoami, id)"]
    B --> C["2. Conferir saúde básica (free -h, df -h /, uptime)"]
    C --> D["3. Isolar a camada afetada"]
    D --> E["Rede / DNS"]
    D --> F["Permissões / Acessos"]
    D --> G["Arquivos / Logs"]
    D --> H["Processos / Serviços / Pacotes"]
    E --> I["Coletar evidência e ler logs antes de alterar"]
    F --> I
    G --> I
    H --> I
    I --> J["Aplicar menor correção segura"]
    J --> K["Validar resultado e persistência"]
    K --> L["Documentar causa, evidências e aprendizado"]
```

### 2.2. Matriz de decisão rápida por sintoma

| Sintoma observado | Pergunta-chave do administrador | Primeiros comandos | O que NÃO fazer |
|---|---|---|---|
| **Servidor lento ou travando** | Falta RAM (`available`), disco (`Use%`) ou há processo saturando CPU? | `uptime`, `free -h`, `df -h /`, `top`, `ps -eo pid,ppid,user,stat,%cpu,%mem,cmd --sort=-%cpu` | Não reiniciar o servidor às cegas nem usar `kill -9` sem tentar `SIGTERM` (`kill PID`) antes |
| **Sem internet ou domínio não resolve** | Em qual camada a comunicação para: loopback, gateway, IP externo ou DNS? | `ip -br addr`, `ip route`, `ping -c 4` progressivo, `cat /etc/resolv.conf`, `resolvectl status`, `resolvectl query`, `getent hosts`, `systemctl status systemd-resolved` | Não assumir falha de DNS sem testar `resolvectl query`/`getent hosts`, pois o `ping` pode ter ICMP bloqueado |
| **SSH recusado ou serviço caiu após manutenção** | O que o log do serviço diz sobre o motivo da falha? A porta está em escuta? | `systemctl status ssh`, `journalctl -xeu ssh --no-pager`, `sudo sshd -t`, `sudo ss -tlnp`, conferir NAT (`2222→22`) | Não repetir `sudo systemctl restart` às cegas sem ler `journalctl -xeu`, nem esquecer de validar `is-enabled` |
| **`Permission denied` em arquivo ou diretório** | Quais grupos estão ativos na sessão? Falta `x` no diretório pai ou dono/grupo está errado? | `whoami`, `id`, `pwd`, `ls -ld`, `ls -l`, testar sem `sudo` | Não aplicar `chmod 777` nem usar `sudo` apenas para contornar erro de caminho ou proprietário |
| **Desligamento / revogação de usuário** | As 5 camadas (senha, expiração, grupos, sessões/processos e retenção) foram tratadas? | `sudo passwd -l`/`-S`, `sudo usermod --expiredate 1`, `sudo chage -l`, `sudo gpasswd -d`, `who \| grep -w`, `pgrep -a -u`, `ls -ld /home/...` | Não parar apenas no `passwd -l` nem executar `userdel -r` quando há política de retenção |
| **Análise de incidentes em arquivos de log** | A evidência original está preservada? O filtro (`-u` vs. `-t`, UTC) está correto? | `journalctl -b -t/-u`, `journalctl -p`, `/var/log/syslog`, `/var/log/auth.log`, `sudo dmesg -T` | Não redirecionar (`>`) sobre a origem, não confundir `-u` com `-t` nem ignorar fuso UTC |
| **Disco acusa falta de espaço com GB livres** | Os `inodes` esgotaram ou há logs sem rotação? | `df -h /`, `df -i /`, `journalctl --disk-usage`, `ls -lh /var/log` | Não apagar logs às cegas sem verificar `logrotate` nem antes de coletar evidência |
| **Instalação, atualização ou remoção de software** | O índice está atualizado? Quais dependências serão afetadas? Preciso manter configs? | `sudo apt update`, `apt policy pacote`, revisar resumo antes de `install`/`upgrade`/`remove`/`purge` | Não confirmar `upgrade` ou `autoremove` sem ler a lista de pacotes que serão alterados ou removidos |

### 2.3. Checklist mental antes de encerrar qualquer chamado

1. **Validei a correção na prática?** (ex.: `systemctl is-active` + `is-enabled`, `getent hosts`, reteste como usuário real sem `sudo`, `diff` + `echo $?`).
2. **A solução sobrevive a uma reinicialização do servidor?** (serviço `enabled`, não apenas `active`).
3. **Preservei os dados e evidências originais?** (sem alterações destrutivas desnecessárias).
4. **Diferenciei fatos comprovados de hipóteses?** (se a causa raiz não foi confirmada, manter o chamado em investigação).
5. **Registrei comandos, resultados e aprendizados?** (para resposta mais rápida em incidentes futuros).

## 3. Casos documentados por tema

### 3.1. Fundamentos, rede e serviços (Aula 01)

| Problema | Causa principal | Referência |
|---|---|---|
| Comando `cat` aparentemente travado | Executado sem argumento, aguardando entrada padrão (`Ctrl+C`/`Ctrl+D`) | [Aula 01](../aulas/aula-01-fundamentos-linux.md#101-comando-cat-aparentemente-travado) |
| Sintaxe incorreta do `systemctl` | Ordem invertida (`systemctl ssh status` vs `systemctl status ssh`) | [Aula 01](../aulas/aula-01-fundamentos-linux.md#102-sintaxe-incorreta-do-systemctl) |
| Falha de acesso remoto via SSH | Pacote ausente, serviço inativo/em falha, porta TCP `22` ou redirecionamento NAT `2222→22` | [Chamado 002](../chamados/chamado-002.md#102-falha-de-conexão-ssh) |
| Falha na resolução de nomes (DNS) | `systemd-resolved` parado/em falha, interface sem servidor DNS (`resolvectl status`) ou bloqueio ICMP | [Chamado 002](../chamados/chamado-002.md#103-falha-na-resolução-de-nomes-dns) |

### 3.2. Usuários, grupos e permissões (Aula 02)

| Problema | Causa principal | Referência |
|---|---|---|
| Falha de autenticação `sudo` | Diferenciar falha de credencial da ausência de privilégios | [Chamado 007](../chamados/chamado-007.md#71-falha-de-autenticação-sudo) |
| Usuário não consegue ler arquivo | Grupo proprietário incorreto apesar do usuário estar no grupo | [Chamado 006](../chamados/chamado-006.md#81-usuário-não-consegue-ler-arquivo) |
| `Permission denied` em redirecionamento | Redirecionamento `>`/`>>` no shell não herda `sudo` (usar `sudo tee`) | [Chamado 007](../chamados/chamado-007.md#72-permission-denied-durante-redirecionamento) |
| Arquivo incorreto no teste de escrita | Uso de caminho relativo em diretório diferente do esperado | [Chamado 006](../chamados/chamado-006.md#82-arquivo-incorreto-durante-teste-de-escrita) |
| Alteração de grupos não refletida | Sessão iniciada antes da alteração dos grupos suplementares | [Chamado 004](../chamados/chamado-004.md#104-alteração-de-grupos-não-reconhecida-na-sessão) |
| Parâmetro de expiração incorreto | Uso de `passwd --expiredate` no lugar de `usermod --expiredate` | [Chamado 007](../chamados/chamado-007.md#74-parâmetro-de-expiração-incorreto) |
| Consulta incorreta de sessões | Uso de `who usuario` no lugar de `who \| grep -w usuario` | [Chamado 007](../chamados/chamado-007.md#75-consulta-incorreta-de-sessões) |

### 3.3. Processos, serviços e pacotes (Aula 04)

| Problema | Causa principal | Referência |
|---|---|---|
| Falha no `ssh.service` após manutenção de configuração | Reinicialização às cegas sem leitura prévia de `systemctl status` e `journalctl -xeu ssh --no-pager` | [Chamado 009](../chamados/chamado-009.md#81-reinicialização-às-cegas-repetindo-a-falha) |
| Serviço ativo mas indisponível após reboot | Execução atual (`start`/`restart`) não habilita inicialização no boot (`enable`) | [Chamado 009](../chamados/chamado-009.md#82-serviço-ativo-no-momento-mas-desabilitado-no-boot) |
| Processo suspenso em estado `T` no terminal | Uso de `Ctrl+Z` (`SIGTSTP`) no lugar de `Ctrl+C` (`SIGINT`) | [Aula 04](../aulas/aula-04-processos-servicos-pacotes.md#52-processo-suspenso-em-estado-t-após-ctrlz) |
| Encerramento abrupto com `SIGKILL` (`-9`) | Forçar parada sem tentar encerramento gracioso com `SIGTERM` (`-15`) | [Aula 04](../aulas/aula-04-processos-servicos-pacotes.md#53-uso-prematuro-de-kill--9-sigkill) |
| Confusão entre `apt remove`, `apt purge` e `apt autoremove` | `remove` mantém configurações e não executa `autoremove` automaticamente | [Aula 04](../aulas/aula-04-processos-servicos-pacotes.md#54-confusão-entre-remoção-de-pacote-remoção-de-configurações-e-limpeza-de-órfãos) |

### 3.4. Logs e diagnóstico integrado (Aula 05)

| Problema | Causa principal | Referência |
|---|---|---|
| Ausência aparente de `/var/log/syslog` | Saída de `ls -lh /var/log` truncada por `head -n 25` antes da letra `s` | [Aula 05](../aulas/aula-05-logs-e-diagnostico.md#5-troubleshooting) |
| `journalctl -u` retornando `-- No entries --` | Uso de `-u` (unit `systemd`) no lugar de `-t` (`SYSLOG_IDENTIFIER` do `logger`) | [Chamado 010](../chamados/chamado-010.md#8-troubleshooting) |
| Confusão entre `ext4 journal` e `systemd-journald` | Homônimo entre o diário do sistema de arquivos em disco e o serviço de logs | [Aula 05](../aulas/aula-05-logs-e-diagnostico.md#5-troubleshooting) |
| Triagem de erros `vmwgfx` e diferença de fuso UTC | Avisos do driver gráfico virtual no VirtualBox e logs em UTC (`+00:00`) vs. horário local | [Aula 05](../aulas/aula-05-logs-e-diagnostico.md#5-troubleshooting) |

## 4. Modelo padrão para novos registros

A partir do Chamado 008, todo novo caso de troubleshooting deve registrar:

1. **Sintoma e impacto observado.**
2. **Ambiente relevante** (sem segredos ou credenciais).
3. **Evidências coletadas** (comandos executados e saídas reais).
4. **Hipóteses verificadas e resultados.**
5. **Causa identificada.**
6. **Correção aplicada e validação posterior.**
7. **Aprendizado e referências.**

---

## 5. Troubleshooting — Arquivos, diretórios e análise de logs

Esta seção reúne problemas identificados durante as atividades da Aula 03 e do Chamado 008, relacionados à manipulação de arquivos, pesquisa de informações, expressões regulares, redirecionamentos e organização de evidências técnicas.

### Índice de problemas

| Identificador | Problema | Categoria |
|---|---|---|
| ARQ-001 | Permissão negada na criação de diretórios | Sistema de arquivos |
| ARQ-002 | Permissão negada no redirecionamento com sudo | Permissões |
| ARQ-003 | Diretório de trabalho excluído | Sistema de arquivos |
| ARQ-004 | Arquivo movimentado para local incorreto | Organização |
| ARQ-005 | Nome de arquivo incorreto | Organização |
| ARQ-006 | Erro de sintaxe no find | Pesquisa |
| ARQ-007 | Arquivo não localizado pelo locate | Indexação |
| ARQ-008 | Arquivo não localizado por data de modificação | Pesquisa |
| ARQ-009 | Comando aguardando entrada de dados | Terminal |
| ARQ-010 | Expressão regular interpretada pelo shell | Pesquisa textual |
| ARQ-011 | Utilização incorreta de colchetes no grep | Expressões regulares |
| ARQ-012 | Relatório gerado sem conteúdo | Redirecionamento |
| ARQ-013 | Redirecionamento para um diretório | Redirecionamento |
| ARQ-014 | Parâmetro inválido no wc | Sintaxe |
| ARQ-015 | Relatórios armazenados no diretório incorreto | Evidências |
| ARQ-016 | Duplicação de registros em relatórios | Redirecionamento |
| ARQ-017 | Alteração da sequência cronológica dos eventos | Análise de logs |
| ARQ-018 | Quantidade incorreta de linhas no head e tail | Sintaxe |
| ARQ-019 | Falha ao retornar ao diretório anterior | Navegação |
| ARQ-020 | Dificuldade na listagem recursiva | Navegação |

!!! info "Aplicabilidade"
    Os procedimentos apresentados foram desenvolvidos ou discutidos em ambiente de laboratório.

    Alguns cenários incluem medidas preventivas e exemplos complementares que podem auxiliar em futuras investigações.

    Antes de aplicar qualquer procedimento em produção, valide o contexto, as permissões e os possíveis impactos.

---

### ARQ-001 — Permissão negada na criação de diretórios

**Categoria:** Sistema de arquivos.

#### Sintoma

```text
mkdir: cannot create directory: Permission denied
```

#### Causa identificada

Uso de um caminho absoluto iniciado por / quando o objetivo era criar um diretório dentro da pasta pessoal do usuário.

Exemplo incorreto:

```bash
mkdir /lab_arquivos
```

O comando tenta criar um diretório diretamente na raiz do sistema, onde usuários comuns normalmente não possuem permissão de escrita.

#### Diagnóstico

```bash
whoami
pwd
ls -ld /
ls -ld ~
```

#### Solução

Usar o caminho correspondente ao diretório pessoal:

```bash
mkdir -p ~/lab_arquivos
```

Criar a estrutura necessária:

```bash
cd ~/lab_arquivos
mkdir -p relatorios logs backups
```

#### Validação

```bash
pwd
ls -la
ls -R ~/lab_arquivos
```

#### Prevenção

- Confirmar o caminho antes da criação.
- Diferenciar caminhos absolutos e relativos.
- Evitar usar sudo apenas para contornar erros de localização.

!!! warning "Atenção"
    Usar sudo pode permitir a criação de uma estrutura em um local incorreto sem resolver a causa original do problema.

---

### ARQ-002 — Permissão negada no redirecionamento com sudo

**Categoria:** Permissões.

#### Sintoma

```text
Permission denied
```

#### Causa identificada

O redirecionamento de saída é realizado pelo shell atual, e não pelo comando executado com sudo.

Exemplo:

```bash
sudo echo "Servidor operacional" > /caminho/protegido/status.txt
```

Nesse caso, o echo recebe privilégios administrativos, mas o shell responsável pela abertura do arquivo não recebe automaticamente esses privilégios.

#### Diagnóstico

```bash
whoami
id
ls -ld /caminho/protegido
ls -l /caminho/protegido/status.txt
```

#### Solução

Quando a escrita administrativa for necessária e autorizada:

```bash
echo "Servidor operacional" | sudo tee /caminho/protegido/status.txt
```

Para adicionar conteúdo sem sobrescrever:

```bash
echo "Novo registro" | sudo tee -a /caminho/protegido/status.txt
```

Caso o arquivo tenha sido criado em um local incorreto, deve-se corrigir sua localização em vez de simplesmente elevar privilégios.

#### Validação

```bash
sudo cat /caminho/protegido/status.txt
```

#### Prevenção

- Compreender como o shell processa redirecionamentos.
- Validar o proprietário e as permissões do destino.
- Usar privilégios administrativos somente quando necessário.

---

### ARQ-003 — Diretório de trabalho excluído

**Categoria:** Sistema de arquivos.

#### Sintoma

O usuário permanece em um diretório que foi removido durante uma operação de exclusão.

Dependendo do comando executado, podem ocorrer falhas na identificação do diretório atual ou na criação de novos arquivos.

#### Causa identificada

Exclusão do diretório enquanto ele ainda era utilizado como diretório de trabalho.

#### Diagnóstico

```bash
pwd
ls -la .
ls -la ..
```

#### Solução

Retornar a um diretório válido:

```bash
cd ~
pwd
```

#### Validação

```bash
ls -la
```

#### Prevenção

Antes de remover um diretório:

1. Sair do diretório que será removido.
2. Confirmar seu caminho absoluto.
3. Verificar o conteúdo.
4. Avaliar a necessidade da exclusão.
5. Utilizar rmdir quando o diretório estiver vazio.

---

### ARQ-004 — Arquivo movimentado para local incorreto

**Categoria:** Organização de arquivos.

#### Sintoma

O arquivo não é localizado no diretório esperado após a execução do comando mv.

#### Causa identificada

Uso de um destino relativo incorreto.

Exemplo:

```bash
mv backups/status.txt status.bak
```

O comando movimenta e renomeia o arquivo para o diretório atual, em vez de mantê-lo dentro de backups.

#### Diagnóstico

```bash
pwd
ls -la
find ~/lab_arquivos -type f -name "status.bak*"
```

#### Solução

Caso o arquivo esteja no diretório principal do laboratório:

```bash
mv ~/lab_arquivos/status.bak ~/lab_arquivos/backups/
```

Para renomear um arquivo sem alterar seu diretório:

```bash
mv ~/lab_arquivos/backups/status.txt ~/lab_arquivos/backups/status.bak
```

#### Validação

```bash
ls -la ~/lab_arquivos/backups
cat ~/lab_arquivos/backups/status.bak
```

#### Prevenção

- Confirmar o diretório de trabalho.
- Informar explicitamente o destino.
- Validar a localização após movimentações.

---

### ARQ-005 — Nome de arquivo incorreto

**Categoria:** Organização de arquivos.

#### Sintoma

```text
No such file or directory
```

ou:

```text
cannot stat
```

#### Causa identificada

Diferenças entre o nome informado no comando e o nome efetivamente existente.

Exemplos identificados durante as atividades:

```text
status.bak.
status.bak
eventos-criticos.xt
eventos_criticos.txt
eventos-criticos.txt
```

#### Diagnóstico

```bash
ls -la
find . -type f -name "*criticos*"
```

#### Solução

Identificar o nome existente e realizar a renomeação, quando necessária.

Exemplo:

```bash
mv -i eventos_criticos.txt eventos-criticos.txt
```

#### Validação

```bash
ls -l eventos-criticos.txt
wc -l eventos-criticos.txt
```

#### Prevenção

- Usar autocompletar com Tab.
- Padronizar nomes de arquivos.
- Conferir extensões.
- Evitar espaços e caracteres desnecessários.
- Validar a existência do arquivo antes da operação.

---

### ARQ-006 — Erro de sintaxe no find

**Categoria:** Pesquisa de arquivos.

#### Sintoma

O comando retorna um erro relacionado ao argumento do parâmetro -type.

#### Causa identificada

Uso de extensões ou nomes de arquivos como argumento do parâmetro -type.

Exemplo incorreto:

```bash
find . -type "*.bak"
```

#### Diagnóstico

Consultar as opções disponíveis:

```bash
find --help
```

#### Solução

Usar -type para definir o tipo de recurso e -name para definir o padrão de nome.

```bash
find . -type f -name "*.bak"
```

Pesquisa sem diferenciação entre maiúsculas e minúsculas:

```bash
find . -type f -iname "*.bak"
```

#### Validação

Verificar se os resultados correspondem aos arquivos esperados.

#### Prevenção

| Parâmetro | Aplicação |
|---|---|
| -type f | Arquivos regulares |
| -type d | Diretórios |
| -type l | Links simbólicos |
| -name | Pesquisa por nome |
| -iname | Pesquisa por nome sem diferenciação de maiúsculas e minúsculas |

---

### ARQ-007 — Arquivo não localizado pelo locate

**Categoria:** Indexação.

#### Sintoma

O arquivo existe no sistema, mas não é apresentado nos resultados do locate.

#### Possíveis causas

- Base de indexação desatualizada.
- Diretório excluído da indexação.
- Restrições de acesso.
- Pacote de pesquisa indisponível.

#### Diagnóstico

```bash
command -v locate
find ~/lab_arquivos -type f -name "teste_indexacao.txt"
locate teste_indexacao.txt
```

#### Solução

Quando `command -v locate` não retornar resultado (pacote indisponível):

```bash
sudo apt update
sudo apt install plocate
sudo updatedb
```

Quando o comando estiver instalado e a causa estiver relacionada à desatualização da base:

```bash
sudo updatedb
```

Executar novamente a pesquisa:

```bash
locate teste_indexacao.txt
```

#### Validação

Confirmar se o caminho apresentado corresponde a um arquivo existente.

#### Fluxo de diagnóstico

```mermaid
flowchart TD
    A["Arquivo não localizado pelo locate"] --> B["Pesquisar utilizando find"]
    B --> C{"Arquivo encontrado?"}
    C -->|Não| D["Verificar nome, caminho e permissões"]
    C -->|Sim| E["Verificar base de indexação"]
    E --> F["Executar updatedb quando autorizado"]
    F --> G["Repetir pesquisa"]
    G --> H{"Arquivo localizado?"}
    H -->|Sim| I["Validar caminho"]
    H -->|Não| J["Investigar exclusões e permissões"]
```

#### Prevenção

Compreender que o locate depende de uma base indexada, enquanto o find pesquisa diretamente no sistema de arquivos.

---

### ARQ-008 — Arquivo não localizado por data de modificação

**Categoria:** Pesquisa de arquivos.

#### Sintoma

O comando find não retorna arquivos que foram modificados recentemente.

#### Causa identificada

Interpretação incorreta do parâmetro -mtime.

Exemplo:

```bash
find . -type f -mtime 1
```

Esse comando pesquisa arquivos modificados entre 24 e menos de 48 horas atrás.

#### Solução

Para localizar arquivos modificados nas últimas 24 horas:

```bash
find . -type f -mtime -1
```

Para localizar arquivos modificados nos últimos 30 minutos:

```bash
find . -type f -mmin -30
```

#### Referência

| Parâmetro | Intervalo |
|---|---|
| -mtime 0 | Menos de 24 horas |
| -mtime -1 | Menos de 24 horas |
| -mtime 1 | Entre 24 e menos de 48 horas |
| -mtime +1 | 48 horas ou mais |
| -mtime -7 | Menos de sete dias |
| -mmin -30 | Menos de 30 minutos |

#### Prevenção

Confirmar o intervalo de pesquisa e compreender que -mtime considera períodos completos de 24 horas.

---

### ARQ-009 — Comando aguardando entrada de dados

**Categoria:** Terminal.

#### Sintoma

O terminal permanece aguardando informações após a execução de um comando.

Exemplos:

```bash
cat
```

```bash
grep -E "ERROR|WARNING"
```

#### Causa identificada

Nenhum arquivo ou fluxo de entrada foi informado.

Os comandos passam a aguardar dados pela entrada padrão, conhecida como stdin.

#### Solução

Interromper o comando com:

```text
Ctrl+C
```

Executar novamente informando o arquivo:

```bash
cat sistema-original.log
```

```bash
grep -E "ERROR|WARNING" sistema-original.log
```

Também é possível usar Ctrl+D para indicar o fim da entrada, conforme o contexto.

#### Prevenção

Verificar se o comando exige um arquivo ou recebe informações pela entrada padrão.

!!! note "Comportamento esperado"
    Um comando aguardando dados pela entrada padrão não significa necessariamente que o terminal esteja travado.

---

### ARQ-010 — Expressão regular interpretada pelo shell

**Categoria:** Pesquisa textual.

#### Sintoma

```text
command not found
```

#### Causa identificada

O operador | foi interpretado pelo shell como um pipe, em vez de uma alternativa da expressão regular.

Exemplo incorreto:

```bash
grep -E {ERROR|WARNING} sistema-original.log
```

#### Solução

Proteger a expressão regular utilizando aspas:

```bash
grep -E "ERROR|WARNING" sistema-original.log
```

#### Validação

```bash
grep -E "ERROR|WARNING" sistema-original.log | wc -l
```

Resultado esperado no Chamado 008:

```text
5
```

#### Prevenção

Diferenciar os dois contextos de utilização do operador.

| Contexto | Comportamento |
|---|---|
| Dentro de uma regex estendida entre aspas | Alternativa entre padrões |
| Fora das aspas | Pipe entre comandos |

---

### ARQ-011 — Utilização incorreta de colchetes no grep

**Categoria:** Expressões regulares.

#### Sintoma

Erro de sintaxe ou resultados diferentes do esperado.

Exemplo incorreto:

```bash
grep -E [ERROR | WARNING] sistema-original.log
```

#### Causa identificada

Os colchetes representam uma classe de caracteres, e não alternativas entre palavras completas.

Além disso, a ausência de aspas permite que o shell interprete o operador | como um pipe.

#### Solução

```bash
grep -E "ERROR|WARNING" sistema-original.log
```

Alternativa:

```bash
grep -e "ERROR" -e "WARNING" sistema-original.log
```

#### Prevenção

| Expressão | Significado |
|---|---|
| [ABC] | Um caractere A, B ou C |
| [0-9] | Um caractere numérico |
| ERROR ou WARNING com operador de alternância | Alternativa entre palavras completas |

Usar expressões regulares estendidas quando houver necessidade de combinar múltiplos padrões.

---

### ARQ-012 — Relatório gerado sem conteúdo

**Categoria:** Redirecionamento.

#### Sintoma

O arquivo de relatório existe, mas não possui conteúdo.

#### Possíveis causas

- Expressão regular incorreta.
- Ausência de registros correspondentes.
- Arquivo de origem incorreto.
- Falha na execução do comando.
- Truncamento do arquivo pelo redirecionamento.

Exemplo identificado no laboratório:

```bash
grep "ERROR,WARNING" sistema-original.log > eventos-criticos.txt
```

A expressão procura a sequência literal ERROR,WARNING, que não existe no log simulado.

#### Diagnóstico

```bash
ls -l eventos-criticos.txt
wc -l eventos-criticos.txt
cat eventos-criticos.txt
```

Testar a pesquisa sem redirecionamento:

```bash
grep -E "ERROR|WARNING" sistema-original.log
```

Consultar imediatamente o código de saída:

```bash
echo $?
```

#### Interpretação

| Código do grep | Significado |
|---|---|
| 0 | Registros correspondentes encontrados |
| 1 | Nenhum registro correspondente |
| 2 | Erro durante a execução |

#### Solução

Após confirmar a origem e validar a pesquisa:

```bash
grep -E "ERROR|WARNING" sistema-original.log > eventos-criticos.txt
```

#### Validação

```bash
wc -l eventos-criticos.txt
cat eventos-criticos.txt
```

#### Prevenção

Sempre testar a pesquisa antes de redirecionar sua saída.

!!! warning "Redirecionamento"
    O shell pode criar ou truncar o arquivo de destino antes da execução do grep.

    A existência do arquivo não comprova que a pesquisa foi executada corretamente.

---

### ARQ-013 — Redirecionamento para um diretório

**Categoria:** Redirecionamento.

#### Sintoma

```text
Is a directory
```

#### Causa identificada

O destino informado no redirecionamento corresponde a um diretório.

Exemplo incorreto:

```bash
grep -E "ERROR|WARNING" sistema-original.log > ../relatorios/
```

#### Solução

Informar o nome completo do arquivo de destino:

```bash
grep -E "ERROR|WARNING" sistema-original.log > ../relatorios/eventos-criticos.txt
```

#### Validação

```bash
ls -l ../relatorios/
wc -l ../relatorios/eventos-criticos.txt
```

#### Prevenção

Confirmar se o destino informado é um arquivo ou outro recurso apropriado para receber a saída.

---

### ARQ-014 — Parâmetro inválido no wc

**Categoria:** Sintaxe.

#### Sintoma

```text
invalid option
```

#### Causa identificada

Uso de um parâmetro inexistente para realizar a contagem de linhas.

Exemplo incorreto:

```bash
wc -n eventos-criticos.txt
```

#### Solução

```bash
wc -l eventos-criticos.txt
```

#### Validação

Resultado esperado no Chamado 008:

```text
5 eventos-criticos.txt
```

#### Prevenção

Consultar a documentação:

```bash
wc --help
```

| Parâmetro | Finalidade |
|---|---|
| -l | Contar caracteres de nova linha |
| -w | Contar palavras |
| -c | Contar bytes |
| -m | Contar caracteres |

---

### ARQ-015 — Relatórios armazenados no diretório incorreto

**Categoria:** Organização de evidências.

#### Sintoma

Arquivos de relatório armazenados junto à cópia do log utilizado como evidência.

#### Causa identificada

Redirecionamento realizado sem considerar a estrutura de diretórios definida para o chamado.

#### Diagnóstico

```bash
ls -R ~/lab_arquivos/chamado-008
```

#### Solução

Acessar o diretório de evidências:

```bash
cd ~/lab_arquivos/chamado-008/evidencias
```

Movimentar os relatórios:

```bash
mv alertas.txt erros.txt informativos.txt ../relatorios/
```

#### Validação

```bash
ls -la
ls -la ../relatorios/
```

Estrutura de referência:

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

#### Prevenção

- Definir a estrutura antes de iniciar a investigação.
- Separar evidências dos resultados de análise.
- Confirmar os caminhos de destino.
- Validar a organização após cada etapa.

---

### ARQ-016 — Duplicação de registros em relatórios

**Categoria:** Redirecionamento.

#### Sintoma

O relatório apresenta quantidade de registros superior à esperada.

#### Possível causa

Execução repetida de comandos utilizando o operador >>.

Exemplo:

```bash
grep "ERROR" sistema.log >> erros.txt
```

Cada nova execução adiciona novamente os registros encontrados.

#### Diagnóstico

```bash
wc -l erros.txt
cat erros.txt
grep -c "ERROR" sistema.log
```

#### Solução

Quando o objetivo for regenerar integralmente um relatório derivado:

```bash
grep "ERROR" sistema.log > erros.txt
```

#### Validação

```bash
wc -l erros.txt
grep -c "ERROR" sistema.log
```

Os resultados devem corresponder quando o relatório contém exclusivamente as linhas selecionadas.

#### Prevenção

| Operador | Aplicação |
|---|---|
| > | Criar ou regenerar um relatório |
| >> | Adicionar novos dados intencionalmente |

!!! note "Preservação de informações"
    Antes de sobrescrever um relatório, confirme que ele pode ser regenerado e que não contém informações adicionais que precisam ser preservadas.

---

### ARQ-017 — Alteração da sequência cronológica dos eventos

**Categoria:** Análise de logs.

#### Sintoma

Os registros do relatório consolidado estão agrupados por classificação, em vez de seguir a sequência do arquivo original.

#### Causa identificada

Execução de pesquisas separadas, adicionando os resultados ao mesmo arquivo.

Exemplo:

```bash
grep "ERROR" sistema.log > eventos-criticos.txt
grep "WARNING" sistema.log >> eventos-criticos.txt
```

O resultado apresenta primeiro os erros e posteriormente os alertas.

#### Solução

Realizar uma única pesquisa utilizando múltiplos padrões:

```bash
grep -E "ERROR|WARNING" sistema.log > eventos-criticos.txt
```

#### Validação

```bash
cat eventos-criticos.txt
```

Resultado esperado no laboratório:

```text
08:10 WARNING Uso de memoria elevado
08:15 ERROR Falha na conexao com banco de dados
08:25 ERROR Falha na autenticacao
08:30 WARNING Espaco em disco reduzido
08:40 ERROR Falha na execucao do backup
```

#### Prevenção

Usar uma única pesquisa para preservar a ordem original dos registros.

!!! note "Ordem cronológica"
    O grep preserva a ordem das linhas do arquivo pesquisado.

    Ele não realiza automaticamente a ordenação por data ou horário.

---

### ARQ-018 — Quantidade incorreta de linhas no head e tail

**Categoria:** Sintaxe.

#### Sintoma

O comando apresenta dez linhas quando a necessidade era consultar uma quantidade específica de registros.

#### Causa identificada

Execução sem informar o parâmetro -n.

#### Solução

Consultar as primeiras três linhas:

```bash
head -n 3 sistema.log
```

Consultar as últimas três linhas:

```bash
tail -n 3 sistema.log
```

#### Validação

Conferir a quantidade de registros apresentados.

#### Prevenção

Lembrar que head e tail exibem dez linhas por padrão, quando disponíveis.

---

### ARQ-019 — Falha ao retornar ao diretório anterior

**Categoria:** Navegação.

#### Sintoma

```text
command not found
```

#### Causa identificada

Ausência de espaço entre o comando cd e o argumento.

Exemplo incorreto:

```bash
cd-
```

#### Solução

```bash
cd -
```

#### Validação

```bash
pwd
```

#### Prevenção

Respeitar a separação entre o comando e seus argumentos.

---

### ARQ-020 — Dificuldade na listagem recursiva

**Categoria:** Navegação.

#### Sintoma

Necessidade de visualizar arquivos e subdiretórios de uma estrutura completa.

#### Diagnóstico

Consultar a documentação:

```bash
ls --help
```

#### Solução

```bash
ls -R ~/lab_arquivos
```

Para consultar especificamente a estrutura do chamado:

```bash
ls -R ~/lab_arquivos/chamado-008
```

#### Validação

Confirmar a existência dos diretórios e arquivos esperados.

#### Prevenção

Consultar a documentação do comando sempre que houver dúvida sobre seus parâmetros.

---

## 6. Procedimento de investigação — Integridade de evidências

### Objetivo

Validar se uma cópia de arquivo apresenta conteúdo idêntico ao arquivo utilizado como origem.

### Procedimento

```bash
diff ~/lab_arquivos/logs/sistema.log ~/lab_arquivos/chamado-008/evidencias/sistema-original.log
echo $?
```

### Interpretação

| Código de saída | Resultado |
|---|---|
| 0 | Conteúdo idêntico |
| 1 | Diferenças identificadas |
| 2 | Erro durante a comparação |

### Fluxo de investigação

```mermaid
flowchart TD
    A["Comparar origem e evidência"] --> B["Executar diff"]
    B --> C{"Código de saída"}
    C -->|0| D["Conteúdo idêntico"]
    C -->|1| E["Investigar diferenças"]
    C -->|2| F["Verificar caminhos e permissões"]
    E --> G["Preservar arquivos existentes"]
    F --> H["Corrigir condições da comparação"]
    H --> B
    D --> I["Documentar resultado"]
    G --> I
```

!!! warning "Limites da comparação"
    A igualdade de conteúdo não comprova a igualdade de todos os metadados nem a autenticidade histórica da evidência.

    Caso sejam identificadas diferenças, não sobrescreva automaticamente a evidência. Preserve os arquivos e investigue a origem das alterações.

---

## 7. Procedimento de investigação — Correlação de eventos

### Cenário

Durante a análise do Chamado 008, foram identificados eventos relacionados ao armazenamento e à execução de backup.

| Horário | Evento |
|---|---|
| 08:30 | Alerta de espaço reduzido em disco |
| 08:35 | Início do backup |
| 08:40 | Falha na execução do backup |

### Hipótese inicial

A falha na execução do backup pode estar relacionada à capacidade de armazenamento disponível.

### Verificações recomendadas

```bash
df -h
free -h
top
```

Também devem ser identificados:

- O destino do backup.
- O espaço disponível no destino.
- O volume necessário para a operação.
- Os logs específicos do processo.
- As permissões de acesso.
- A disponibilidade do armazenamento.

### Fluxo de investigação

```mermaid
flowchart TD
    A["Falha na execução do backup"] --> B["Consultar eventos anteriores"]
    B --> C["Identificar alerta de armazenamento"]
    C --> D["Levantar hipótese"]
    D --> E["Identificar destino do backup"]
    E --> F["Verificar capacidade e disponibilidade"]
    F --> G["Consultar logs específicos"]
    G --> H{"Causa confirmada?"}
    H -->|Sim| I["Planejar tratativa autorizada"]
    H -->|Não| J["Investigar outras hipóteses"]
    I --> K["Validar resultado após tratativa"]
    J --> L["Documentar investigação"]
    K --> L
```

### Critérios de encerramento

A resolução deve ser confirmada mediante evidências adequadas, como:

- Identificação da causa da falha.
- Execução da tratativa necessária.
- Confirmação do funcionamento do processo.
- Validação do resultado do backup.
- Registro das atividades realizadas.

!!! warning "Diagnóstico preliminar"
    A ocorrência de um alerta antes de uma falha não comprova uma relação causal.

    O último registro informando que o servidor estava operacional também não comprova a normalização de todos os serviços.

    No Chamado 008, essas verificações foram recomendadas para continuidade da investigação, não executadas como ações corretivas.

---

## 8. Checklist de troubleshooting — Arquivos e logs

### Identificação

- [ ] Confirmar o servidor.
- [ ] Identificar o usuário.
- [ ] Confirmar o diretório atual.
- [ ] Identificar o arquivo de origem.

### Investigação

- [ ] Verificar existência e permissões dos arquivos.
- [ ] Consultar o conteúdo.
- [ ] Identificar padrões de pesquisa.
- [ ] Testar comandos antes de redirecionar resultados.
- [ ] Verificar códigos de saída.

### Organização de evidências

- [ ] Preservar o arquivo de origem.
- [ ] Separar evidências de relatórios.
- [ ] Padronizar nomes de arquivos.
- [ ] Validar a quantidade de registros.
- [ ] Comparar o conteúdo da evidência quando necessário.

### Diagnóstico

- [ ] Identificar erros e alertas.
- [ ] Construir uma linha do tempo.
- [ ] Levantar hipóteses.
- [ ] Identificar verificações adicionais.
- [ ] Avaliar os impactos de possíveis tratativas.

### Documentação

- [ ] Registrar os procedimentos realizados.
- [ ] Registrar os resultados obtidos.
- [ ] Diferenciar evidências de hipóteses.
- [ ] Documentar limitações.
- [ ] Informar o status real do incidente.

---

## 9. Referências relacionadas

- [Aula 03 — Arquivos e diretórios](../aulas/aula-03-arquivos-e-diretorios.md)
- [Aula 04 — Processos, serviços e pacotes](../aulas/aula-04-processos-servicos-pacotes.md)
- [Aula 05 — Logs e diagnóstico](../aulas/aula-05-logs-e-diagnostico.md)
- [Chamado 008 — Falhas recorrentes em servidor de aplicação](../chamados/chamado-008.md)
- [Chamado 009 — Falha no serviço SSH](../chamados/chamado-009.md)
- [Chamado 010 — Diagnóstico integrado de incidentes e análise de logs](../chamados/chamado-010.md)
- [Catálogo de comandos Linux](../comandos/catalogo-de-comandos.md)

---

## 10. Navegação

- [Página inicial](../index.md)
- [Aula 01 — Fundamentos Linux](../aulas/aula-01-fundamentos-linux.md)
- [Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)
- [Aula 03 — Arquivos e diretórios](../aulas/aula-03-arquivos-e-diretorios.md)
- [Aula 04 — Processos, serviços e pacotes](../aulas/aula-04-processos-servicos-pacotes.md)
- [Aula 05 — Logs e diagnóstico](../aulas/aula-05-logs-e-diagnostico.md)
- [Catálogo de chamados](../chamados/README.md)
- [Catálogo de comandos](../comandos/catalogo-de-comandos.md)
