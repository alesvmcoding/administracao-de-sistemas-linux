# Aula 02 — Usuários, grupos e permissões

> Trilha de aprendizado: Administração de Sistemas Linux  
> Ambiente: Ubuntu Server (LAB-LINUX-01)  
> Metodologia: teoria, laboratório e simulação de chamados  
> Status: Concluída

## Índice

- [1. Objetivo](#1-objetivo)
- [2. Módulo 01 — Identidade e privilégios](#2-módulo-01--identidade-e-privilégios)
- [3. Módulo 02 — Usuários e grupos](#3-módulo-02--usuários-e-grupos)
- [4. Módulo 03 — Permissões Linux](#4-módulo-03--permissões-linux)
- [5. Módulo 03 (continuação) — Diferença entre arquivos e diretórios](#5-módulo-03-continuação--diferença-entre-arquivos-e-diretórios)
- [6. Módulo 04 — Proprietários e grupos](#6-módulo-04--proprietários-e-grupos)
- [7. Módulo 05 — Revogação de acessos](#7-módulo-05--revogação-de-acessos)
- [8. Troubleshooting](#8-troubleshooting)
- [9. Atividades práticas](#9-atividades-práticas)
- [10. Competências desenvolvidas](#10-competências-desenvolvidas)
- [11. Evolução do aprendizado](#11-evolução-do-aprendizado)
- [12. Consolidação do aprendizado](#12-consolidação-do-aprendizado)
- [13. Observação documental](#13-observação-documental)
- [14. Próxima aula](#14-próxima-aula)
- [15. Navegação](#15-navegação)

---

## 1. Objetivo

Desenvolver conhecimentos de administração de usuários,
grupos, privilégios, permissões, proprietários e revogação
de acessos em servidores Linux.

Esta etapa utiliza cenários práticos relacionados às
atividades de suporte técnico, administração de sistemas
e segurança de acessos.

## 2. Módulo 01 — Identidade e privilégios

### 2.1. Conceitos

| Conceito | Descrição |
|---|---|
| Username | Nome utilizado para identificar o usuário |
| UID | Identificador numérico do usuário |
| GID | Identificador numérico do grupo |
| Root | Usuário administrativo com UID 0 |
| Sudo | Permite executar comandos com privilégios delegados |
| Home | Diretório pessoal do usuário |
| Shell | Interpretador de comandos |

### 2.2. Comandos estudados

| Comando | Finalidade |
|---|---|
| `whoami` | Identificar usuário conectado |
| `id` | Consultar identidade e grupos |
| `id usuario` | Consultar identidade de outro usuário |
| `groups usuario` | Consultar grupos |
| `sudo -l` | Consultar privilégios sudo |
| `sudo -k` | Invalidar autenticação sudo armazenada |
| `sudo -v` | Validar autenticação sudo |
| `su - usuario` | Iniciar sessão como outro usuário |
| `exit` | Encerrar sessão atual |

### 2.3. Conceito consolidado e por que o `sudo` existe

Em servidores Linux, cada ação é avaliada pelo kernel a partir do `UID` e dos `GID`s da conta que executou o comando:

- O usuário **`root` (`UID 0`)** possui poder irrestrito sobre todo o sistema operacional; trabalhar permanentemente logado como `root` aumenta o risco de erros destrutivos acidentais e dificulta a auditoria de quem executou cada comando em equipes compartilhadas.
- Contas comuns (no Ubuntu, geralmente criadas a partir do `UID 1000`) operam com privilégios limitados por padrão, seguindo o **princípio do menor privilégio**.
- Pertencer ao grupo `sudo` **não** faz com que todos os comandos sejam executados como administrador automaticamente: o privilégio só é elevado nos comandos explicitamente precedidos por `sudo`, conforme as políticas definidas em `/etc/sudoers`, deixando registro de auditoria.
- Ao alternar de usuário para testes, utilize **`su - usuario`** (com hífen) para carregar o ambiente completo de login do usuário de destino (incluindo diretório pessoal e variáveis de ambiente), em vez de herdar o ambiente da sessão anterior.

## 3. Módulo 02 — Usuários e grupos

### 3.1. Grupo principal

Cada usuário possui um grupo principal.

O grupo principal pode ser criado juntamente com o usuário
ou definido a partir de um grupo existente.

### 3.2. Grupos suplementares

Permitem conceder acessos adicionais ao usuário.

Um usuário pode pertencer a vários grupos suplementares,
facilitando a administração de permissões conforme
as necessidades de cada equipe.

### 3.3. Criação de usuário

```bash
sudo adduser analista01
```

### 3.4. Criação de grupo

```bash
sudo groupadd monitoramento
```

### 3.5. Associação ao grupo suplementar

```bash
sudo usermod -aG monitoramento analista01
```

### 3.6. Validação

```bash
id analista01
groups analista01
getent passwd analista01
getent group monitoramento
```

### 3.7. Parâmetros do usermod

| Parâmetro | Finalidade |
|---|---|
| `-g` | Alterar grupo principal |
| `-G` | Definir lista de grupos suplementares |
| `-aG` | Acrescentar grupos suplementares |

A utilização de `-G` sem `-a` substitui a lista de
grupos suplementares existentes.

O grupo principal não é alterado pelo parâmetro `-G`.

### 3.8. Remoção de grupo suplementar

```bash
sudo gpasswd -d analista01 monitoramento
```

Sintaxe:

```bash
sudo gpasswd -d USUARIO GRUPO
```

### 3.9. Arquivos importantes e como ler seus registros

| Arquivo | Finalidade | Estrutura de leitura (campos separados por `:`) |
|---|---|---|
| `/etc/passwd` | Informações cadastrais das contas | `usuario:x:UID:GID:comentario:home:shell` (ex.: indica o diretório pessoal e o shell de login) |
| `/etc/group` | Informações dos grupos | `grupo:x:GID:membros` (lista os usuários que têm o grupo como suplementar) |
| `/etc/shadow` | Informações protegidas de autenticação | Hashes de senha, bloqueio e políticas de expiração (acesso restrito ao `root`/grupo autorizado) |
| `/etc/sudoers` | Configuração de privilégios `sudo` | Regras de delegação administrativa (consultar privilégios via `sudo -l`, nunca editar diretamente sem cuidado específico) |

Em ambientes corporativos, administrar permissões por **grupos** (como `monitoramento` ou `equipe_suporte`) em vez de por usuário individual permite adicionar ou desligar colaboradores sem reconfigurar permissões de centenas de arquivos.

## 4. Módulo 03 — Permissões Linux

### 4.1. Tipos de permissões

| Símbolo | Valor | Significado |
|---|---:|---|
| `r` | 4 | Leitura |
| `w` | 2 | Escrita |
| `x` | 1 | Execução ou travessia |
| `-` | 0 | Ausência de permissão |

### 4.2. Combinações de permissões

| Valor | Permissão |
|---:|---|
| 0 | `---` |
| 1 | `--x` |
| 2 | `-w-` |
| 3 | `-wx` |
| 4 | `r--` |
| 5 | `r-x` |
| 6 | `rw-` |
| 7 | `rwx` |

### 4.3. Categorias de acesso

As permissões são divididas em três categorias:

1. Proprietário.
2. Grupo.
3. Outros.

Exemplo de interpretação da permissão 750:

```text
7          5          0
rwx        r-x        ---
Proprietário  Grupo   Outros
```

### 4.4. Exemplos de permissões

| Permissão | Proprietário | Grupo | Outros |
|---|---|---|---|
| 600 | `rw-` | `---` | `---` |
| 640 | `rw-` | `r--` | `---` |
| 644 | `rw-` | `r--` | `r--` |
| 660 | `rw-` | `rw-` | `---` |
| 664 | `rw-` | `rw-` | `r--` |
| 700 | `rwx` | `---` | `---` |
| 740 | `rwx` | `r--` | `---` |
| 750 | `rwx` | `r-x` | `---` |
| 755 | `rwx` | `r-x` | `r-x` |
| 770 | `rwx` | `rwx` | `---` |
| 777 | `rwx` | `rwx` | `rwx` |

### 4.5. Como pensar e escolher permissões (boas práticas)

- **Como calcular qualquer permissão de cabeça:** some os valores de cada dígito (`r=4`, `w=2`, `x=1`) para **Proprietário**, **Grupo** e **Outros**. Por exemplo, em um diretório compartilhado onde o dono administra tudo (`4+2+1 = 7`), a equipe apenas consulta (`4+0+1 = 5`) e terceiros não entram (`0`), o resultado natural é **`750`**. Para os arquivos internos que a equipe só deve ler (`4+0+0 = 4`) e o dono editar (`4+2+0 = 6`), o resultado é **`640`** (arquivos comuns de texto/relatório não precisam de `x`).
- **Por que `chmod 777` é um erro grave:** libera leitura, escrita e execução para **qualquer usuário ou conta de serviço** no servidor, anulando o isolamento do sistema e criando risco direto de adulteração, vazamento ou execução indevida.
- Aplicar sempre o princípio do menor privilégio e conceder somente os acessos necessários.
- Utilizar grupos para organizar acessos por equipe.
- Validar as permissões após alterações usando a identidade real do usuário afetado (sem `sudo`).
- Considerar os impactos sobre aplicações e serviços antes de alterar permissões existentes.

## 5. Módulo 03 (continuação) — Diferença entre arquivos e diretórios

### 5.1. Permissões em arquivos

| Permissão | Finalidade |
|---|---|
| `r` | Ler o conteúdo |
| `w` | Modificar diretamente o conteúdo |
| `x` | Executar diretamente, quando aplicável |

### 5.2. Permissões em diretórios

| Permissão | Finalidade |
|---|---|
| `r` | Listar nomes das entradas |
| `w` | Modificar entradas do diretório |
| `x` | Atravessar o diretório |

### 5.3. Relação entre permissões e operações

| Operação | Permissão necessária |
|---|---|
| Listar nomes | `r` no diretório |
| Atravessar | `x` no diretório |
| Ler arquivo | `r` no arquivo |
| Modificar arquivo | `w` no arquivo |
| Executar arquivo | `x` no arquivo |
| Criar arquivo | `w+x` no diretório |
| Excluir arquivo | `w+x` no diretório |
| Renomear arquivo | `w+x` no diretório |

Também devem ser consideradas as permissões dos
diretórios superiores, ACLs, sticky bit, atributos
especiais e demais restrições.

### 5.4. Conceito fundamental

Um usuário pode excluir ou renomear um arquivo sem possuir
permissão de escrita no próprio arquivo.

A exclusão e a renomeação dependem das permissões do
diretório que contém o arquivo.

A permissão `x` em um diretório significa travessia.

Ela não concede execução automática aos arquivos internos.

### 5.5. Comparação de cenários

Considerando um usuário pertencente ao grupo proprietário,
mas que não seja o proprietário do arquivo ou diretório,
sem privilégios administrativos ou restrições adicionais:

| Operação | Diretório 750 / Arquivo 660 | Diretório 770 / Arquivo 640 |
|---|---|---|
| Listar diretório | Permitido | Permitido |
| Atravessar diretório | Permitido | Permitido |
| Ler arquivo | Permitido | Permitido |
| Modificar diretamente o arquivo | Permitido | Negado |
| Criar arquivo | Negado | Permitido |
| Renomear arquivo | Negado | Permitido |
| Excluir arquivo | Negado | Permitido |
| Executar diretamente o arquivo | Negado | Negado |

Esses cenários foram trabalhados durante as revisões
e os exercícios práticos da Aula 02.

## 6. Módulo 04 — Proprietários e grupos

### 6.1. Comandos estudados

| Comando | Finalidade |
|---|---|
| `chmod` | Alterar permissões |
| `chown` | Alterar proprietário e/ou grupo |
| `chgrp` | Alterar grupo proprietário |
| `ls -l` | Consultar detalhes dos arquivos |
| `ls -la` | Consultar incluindo arquivos ocultos |
| `ls -ld` | Consultar o próprio diretório |

### 6.2. Alteração de permissões

```bash
sudo chmod 750 /opt/lab_monitoramento
sudo chmod 640 relatorio.txt
```

### 6.3. Alteração de proprietário e grupo

```bash
sudo chown lab_user:monitoramento relatorio.txt
```

### 6.4. Alteração do grupo proprietário

```bash
sudo chgrp monitoramento relatorio.txt
```

### 6.5. Caminhos absolutos e relativos

Caminho absoluto:

```text
/opt/lab_monitoramento/relatorio.txt
```

Caminho relativo:

```text
relatorio.txt
```

O caminho relativo depende do diretório atual.

Para consultar o diretório atual:

```bash
pwd
```

A utilização de caminhos absolutos durante procedimentos
administrativos ajuda a evitar alterações em arquivos
diferentes daqueles que deveriam ser modificados.

### 6.6. Redirecionamento de conteúdo

Substituir o conteúdo de um arquivo:

```bash
echo "Texto" > arquivo.txt
```

Acrescentar conteúdo:

```bash
echo "Texto" >> arquivo.txt
```

| Operador | Finalidade |
|---|---|
| `>` | Substituir conteúdo |
| `>>` | Acrescentar conteúdo |

### 6.7. Escrita com privilégios administrativos

```bash
echo "Texto" | sudo tee arquivo.txt
```

Para acrescentar conteúdo sem substituir o existente:

```bash
echo "Texto" | sudo tee -a arquivo.txt
```

**Por que `sudo echo "Texto" > /caminho/protegido` falha?** Porque o operador de redirecionamento (`>`) é aberto pelo shell do usuário atual **antes** de o `sudo` executar o `echo`. Ao enviar o texto por pipe (`|`) para `sudo tee`, quem abre e grava no arquivo protegido é o processo `tee`, que está rodando com privilégios elevados.

### 6.8. Como pensar ao diagnosticar `Permission denied`

Quando um usuário relata erro de acesso a um arquivo ou diretório, siga sempre esta ordem de verificação (a mesma ordem em que o kernel Linux avalia o acesso):

1. **Quem é o usuário e quais são seus grupos ativos na sessão?** (`whoami`, `id` dentro da sessão afetada — lembrando que novos grupos exigem nova sessão).
2. **O usuário consegue atravessar todos os diretórios pai até chegar ao arquivo?** (`ls -ld` nos diretórios do caminho — sem `x` no diretório, não há acesso ao conteúdo).
3. **Quem é o proprietário e qual é o grupo proprietário do recurso?** (`ls -ld` no diretório e `ls -l` no arquivo).
4. **Qual categoria de permissão se aplica?** O kernel aplica **a primeira categoria correspondente**: se o usuário é o proprietário, valem os 3 primeiros bits; senão, se pertence ao grupo proprietário, valem os 3 bits do meio; caso contrário, valem os 3 últimos bits (*outros*).
5. **A operação depende do arquivo ou do diretório?** Ler/modificar conteúdo depende de `r`/`w` no **arquivo**; criar, renomear ou excluir depende de `w+x` no **diretório**.

## 7. Módulo 05 — Revogação de acessos

A revogação de acessos deve considerar não apenas o
bloqueio da senha, mas também a expiração da conta,
a remoção de privilégios e a existência de sessões
ou processos ativos.

### 7.1. Bloqueio da senha

```bash
sudo passwd -l analista01
```

### 7.2. Expiração da conta

```bash
sudo usermod --expiredate 1 analista01
```

### 7.3. Remoção de grupo suplementar

```bash
sudo gpasswd -d analista01 monitoramento
```

### 7.4. Validação do bloqueio

```bash
sudo passwd -S analista01
```

| Estado | Descrição |
|---|---|
| P | Senha configurada |
| L | Senha bloqueada |
| NP | Sem senha |

### 7.5. Validação da expiração

```bash
sudo chage -l analista01
```

### 7.6. Validação dos grupos

```bash
id analista01
groups analista01
```

### 7.7. Verificação de sessões registradas

```bash
who
who | grep -w analista01
```

A ausência de resultados não garante a inexistência
de todos os tipos de sessão ou conexão.

### 7.8. Verificação de processos

```bash
pgrep -a -u analista01
```

| Parâmetro | Finalidade |
|---|---|
| `-a` | Exibir linha de comando completa |
| `-u` | Filtrar pelo usuário efetivo |

Caso existam processos ativos, avaliar sua finalidade
e impacto antes de realizar qualquer encerramento.

### 7.9. Teste de autenticação

A partir de uma conta não privilegiada:

```bash
su - analista01
```

Esse teste auxilia na validação do bloqueio, mas não
comprova isoladamente a revogação de todos os
mecanismos de autenticação.

### 7.10. Preservação do diretório pessoal

```bash
ls -ld /home/analista01
```

Quando necessário e autorizado:

```bash
sudo ls -la /home/analista01
```

A preservação do diretório pessoal pode ser necessária
para auditorias, retenção de dados e continuidade
das atividades operacionais.

### 7.11. Exclusão de usuários

Remover a conta sem solicitar a exclusão do home:

```bash
sudo userdel analista01
```

Remover a conta e seu diretório pessoal:

```bash
sudo userdel -r analista01
```

O parâmetro `-r` também remove o spool de correio,
quando aplicável.

Não utilizar esse parâmetro quando houver necessidade
de preservar os arquivos para auditoria.

### 7.12. Fluxo de revogação de acessos

```mermaid
flowchart TD
    A["Solicitação de revogação"] --> B["Identificar usuário"]
    B --> C["Bloquear senha"]
    C --> D["Expirar conta"]
    D --> E["Remover grupos de acesso"]
    E --> F["Verificar sessões e processos"]
    F --> G["Validar autenticação"]
    G --> H["Preservar dados"]
    H --> I["Documentar procedimento"]
```

### 7.13. Cuidados de segurança e modelo das 5 camadas da revogação

Um erro comum em suporte técnico é achar que rodar apenas `passwd -l` conclui um desligamento. No Linux, uma revogação segura atua em **cinco camadas complementares**:

1. **Credencial de senha (`sudo passwd -l` + `sudo passwd -S`):** impede autenticação por senha local (estado `L`).
2. **Validade da conta (`sudo usermod --expiredate 1` + `sudo chage -l`):** bloqueia novos acessos por mecanismos que validam expiração da conta.
3. **Autorizações e grupos (`sudo gpasswd -d` + `id` / `groups`):** remove acesso a diretórios de equipe e privilégios delegados (como `sudo`).
4. **Atividade em andamento (`who | grep -w`, `pgrep -a -u`, `ps -u`):** identifica sessões ou processos já abertos que não são encerrados automaticamente ao bloquear a conta (e que podem ser finalizados de forma controlada após avaliação de impacto, priorizando `SIGTERM`).
5. **Retenção de dados (`ls -ld /home/usuario`, sem `userdel -r`):** preserva o diretório pessoal quando houver necessidade de auditoria ou continuidade operacional.

Em ambientes corporativos, avaliar também:

- Chaves SSH (`authorized_keys`).
- Credenciais externas, tokens e integrações de aplicações.
- Políticas de retenção de dados e autenticação centralizada.

## 8. Troubleshooting

Esta seção documenta dificuldades encontradas durante
os laboratórios, os procedimentos de investigação
e os conhecimentos adquiridos.

### 8.1. Falha de autenticação sudo

**Sintoma**

Falhas de autenticação ao executar comandos administrativos.

**Diagnóstico**

```bash
whoami
id
sudo -k
sudo -v
```

**Orientação e solução conforme a causa identificada**

Verificar a identidade do usuário, os privilégios atribuídos e o estado da conta/autenticação:

```bash
# A partir de uma conta administrativa, validar privilégios e estado da conta
sudo -l -U usuario
sudo passwd -S usuario
sudo chage -l usuario
```

- **Se o usuário não possuir privilégios delegados** e a elevação for formalmente autorizada, adicioná-lo ao grupo `sudo` preservando os grupos existentes (`sudo usermod -aG sudo usuario`) e iniciar uma nova sessão para que o novo grupo passe a valer.
- **Se a senha estiver bloqueada (`L`) ou a conta expirada**, validar se a restrição foi intencional (revogação de acesso) antes de qualquer desbloqueio autorizado.
- **Se a conta possuir permissão e estiver ativa**, confirmar a senha digitada e limpar o cache de credenciais com `sudo -k` antes de revalidar com `sudo -v`.

**Aprendizado**

Diferenciar problemas de autenticação de problemas
relacionados à ausência de privilégios administrativos.

**Referência:** [Chamado 007](../chamados/chamado-007.md).

### 8.2. Usuário não consegue ler arquivo

**Sintoma**

Usuário pertencente ao grupo de suporte não consegue
consultar o arquivo disponibilizado.

**Causa identificada**

O grupo proprietário do arquivo estava incorreto.

**Diagnóstico**

```bash
id suporte01
ls -ld /opt/lab_suporte
ls -l /opt/lab_suporte/status_servidor.txt
```

**Solução aplicada**

```bash
sudo chown lab_user:equipe_suporte /opt/lab_suporte/status_servidor.txt
```

**Aprendizado**

A associação do usuário ao grupo correto não é suficiente
quando o arquivo possui um grupo proprietário diferente.

É necessário validar tanto a identidade do usuário
quanto os proprietários e permissões dos recursos.

**Referência:** [Chamado 006](../chamados/chamado-006.md).

### 8.3. Permission denied durante redirecionamento

**Sintoma**

Falha ao tentar inserir conteúdo em um arquivo.

**Causa provável**

Arquivo criado com privilégios administrativos e sem
permissão de escrita para o usuário.

**Diagnóstico**

```bash
whoami
ls -ld /opt/lab_permissoes
ls -l /opt/lab_permissoes/teste.txt
```

**Solução aplicada**

```bash
sudo chown lab_user:equipe_teste /opt/lab_permissoes
sudo chown lab_user:equipe_teste /opt/lab_permissoes/teste.txt
```

**Alternativa técnica**

```bash
echo "Ambiente de testes" | sudo tee /opt/lab_permissoes/teste.txt
```

**Aprendizado**

Compreensão da relação entre criação de arquivos,
proprietários, permissões e redirecionamento de conteúdo.

**Referência:** [Chamado 007](../chamados/chamado-007.md).

### 8.4. Arquivo incorreto durante teste de escrita

**Sintoma**

O teste de escrita não alterou o arquivo esperado.

**Causa**

Utilização de caminho relativo em um diretório
diferente do esperado.

**Diagnóstico**

```bash
pwd
ls -la
```

**Orientação**

Utilizar caminhos absolutos durante testes de validação.

**Aprendizado**

Verificar o diretório atual antes de executar comandos
que criam ou modificam arquivos.

**Referência:** [Chamado 006](../chamados/chamado-006.md).

### 8.5. Confirmação durante exclusão de arquivo

**Sintoma**

```text
rm: remove write-protected regular file 'relatorio.txt'?
```

**Diagnóstico**

A mensagem não representa necessariamente uma falha
de permissão.

O comando solicita confirmação para remover um arquivo
protegido contra escrita.

**Orientação**

Confirmar a exclusão somente quando ela for autorizada.

**Aprendizado**

Um usuário pode excluir um arquivo sem possuir
permissão de escrita no próprio arquivo, desde que
possua as permissões necessárias no diretório.

**Referência:** [Chamado 007](../chamados/chamado-007.md).

### 8.6. Parâmetro de expiração incorreto

**Comando incorreto**

```bash
sudo passwd --expiredate 1 teste01
```

**Comando correto**

```bash
sudo usermod --expiredate 1 teste01
```

**Validação**

```bash
sudo chage -l teste01
```

**Aprendizado**

Diferenciar os comandos responsáveis pelo gerenciamento
de senhas daqueles utilizados para administrar
as propriedades das contas.

**Referência:** [Chamado 007](../chamados/chamado-007.md).

### 8.7. Consulta incorreta de sessões

**Comando incorreto para filtrar um usuário**

```bash
who teste01
```

**Comando correto**

```bash
who | grep -w teste01
```

**Consulta complementar de processos**

```bash
pgrep -a -u teste01
```

**Aprendizado**

Compreensão da diferença entre sessões registradas
e processos associados a um usuário.

**Referência:** [Chamado 007](../chamados/chamado-007.md).

### 8.8. Falha de acesso ao diretório pessoal

**Sintoma**

Falha ao consultar o conteúdo do diretório pessoal
de outro usuário.

**Causa identificada**

Diretório pessoal com permissão 750 e usuário sem
associação ao grupo proprietário.

**Verificação da existência do diretório**

```bash
ls -ld /home/teste01
```

**Consulta de conteúdo, quando autorizada**

```bash
sudo ls -la /home/teste01
```

**Aprendizado**

Diferenciar a consulta das propriedades de um
diretório da consulta de seu conteúdo.

**Referência:** [Chamado 007](../chamados/chamado-007.md).

## 9. Atividades práticas

Os conhecimentos desta aula foram aplicados em cenários
relacionados à administração de usuários, grupos,
permissões e revogação de acessos.

| Chamado | Cenário técnico | Documentação |
|---|---|---|
| 003 | Provisionamento de usuários e grupos | [Consultar](../chamados/chamado-003.md) |
| 004 | Configuração de proprietários e permissões | [Consultar](../chamados/chamado-004.md) |
| 005 | Revogação de acessos | [Consultar](../chamados/chamado-005.md) |
| 006 | Provisionamento de ambiente de suporte | [Consultar](../chamados/chamado-006.md) |
| 007 | Validação de permissões e revogação de acessos | [Consultar](../chamados/chamado-007.md) |

### 9.1. Chamado 003 — Provisionamento de usuários e grupos

Cenário relacionado à criação de usuários e grupos,
com foco no controle de privilégios.

Conhecimentos relacionados:

- Criação de usuários.
- Criação de grupos.
- Identificação de UID e GID.
- Administração de grupos suplementares.
- Validação de privilégios.

[Consultar documentação](../chamados/chamado-003.md).

### 9.2. Chamado 004 — Proprietários e permissões

Cenário relacionado à configuração de um ambiente
de monitoramento com acesso restrito.

Conhecimentos relacionados:

- Configuração de proprietários.
- Administração de grupos.
- Permissões de arquivos.
- Permissões de diretórios.
- Controle de acesso.
- Princípio do menor privilégio.

[Consultar documentação](../chamados/chamado-004.md).

### 9.3. Chamado 005 — Revogação de acessos

Cenário relacionado ao desprovisionamento de usuários
com preservação dos dados.

Conhecimentos relacionados:

- Bloqueio de senhas.
- Expiração de contas.
- Remoção de grupos.
- Validação de autenticação.
- Consulta de sessões e processos.
- Preservação de diretórios pessoais.

[Consultar documentação](../chamados/chamado-005.md).

### 9.4. Chamado 006 — Provisionamento de ambiente de suporte

O cenário integrou a criação de usuários e grupos,
configuração de proprietários, permissões, validação
de acessos e preservação de dados.

A investigação do grupo proprietário incorreto e
da utilização de caminhos relativos contribuiu para
aprimorar os procedimentos de diagnóstico.

Conhecimentos trabalhados:

- Provisionamento de usuários.
- Administração de grupos.
- Configuração de proprietários.
- Validação de permissões.
- Troubleshooting.
- Revogação de acessos.
- Preservação de dados.
- Documentação técnica.

[Consultar documentação](../chamados/chamado-006.md).

### 9.5. Chamado 007 — Validação de permissões e revogação

**Data:** 30/11/2026.

O laboratório foi dividido em três etapas:

1. Provisionamento de ambiente.
2. Validação de permissões.
3. Revogação de acessos.

#### Etapa 01 — Provisionamento

Criação de um ambiente de testes com usuário,
grupo, diretório e arquivo.

| Recurso | Configuração |
|---|---|
| Usuário | teste01 |
| Grupo | equipe_teste |
| Diretório | /opt/lab_permissoes |
| Arquivo | teste.txt |
| Proprietário | lab_user |
| Grupo proprietário | equipe_teste |
| Permissão do diretório | 770 |
| Permissão do arquivo | 640 |

#### Etapa 02 — Validação de permissões

Foram realizados testes utilizando o usuário teste01,
sem recorrer a privilégios administrativos.

| Operação | Resultado observado |
|---|---|
| Acessar diretório | Permitido |
| Listar arquivos | Permitido |
| Ler arquivo | Permitido |
| Modificar diretamente o arquivo | Negado |
| Criar arquivo | Permitido |
| Renomear arquivo | Permitido |
| Excluir arquivo | Permitido |

Os testes permitiram consolidar a diferença entre
permissões de escrita em arquivos e diretórios.

#### Etapa 03 — Revogação de acessos

Foram realizados procedimentos de bloqueio da senha,
expiração da conta, remoção do grupo suplementar
e validação dos acessos.

| Verificação | Resultado observado |
|---|---|
| Senha | Bloqueada |
| Conta | Expirada |
| Grupo suplementar | Removido |
| Sessões registradas | Não identificadas |
| Processos consultados | Não identificados |
| Autenticação via su | Negada |
| Diretório pessoal | Preservado |

A validação foi realizada no contexto do laboratório,
sem comprovar todos os mecanismos externos de autenticação.

[Consultar documentação](../chamados/chamado-007.md).

## 10. Competências desenvolvidas

### Administração de usuários

- [x] Criação de usuários Linux.
- [x] Identificação de UID e GID.
- [x] Administração de grupos principais.
- [x] Administração de grupos suplementares.
- [x] Gerenciamento de privilégios.
- [x] Utilização do sudo.

### Administração de permissões

- [x] Configuração de permissões numéricas.
- [x] Interpretação de permissões simbólicas.
- [x] Configuração de proprietários.
- [x] Configuração de grupos proprietários.
- [x] Validação de permissões de arquivos.
- [x] Validação de permissões de diretórios.

### Administração de arquivos

- [x] Utilização de caminhos absolutos e relativos.
- [x] Redirecionamento de conteúdo.
- [x] Diagnóstico de erros de acesso.
- [x] Validação de operações com arquivos.

### Segurança e controle de acesso

- [x] Bloqueio de senhas.
- [x] Expiração de contas.
- [x] Revogação de grupos suplementares.
- [x] Consulta de sessões.
- [x] Consulta de processos.
- [x] Preservação de diretórios pessoais.

### Troubleshooting e documentação

- [x] Investigação de falhas de autenticação.
- [x] Investigação de problemas de permissões.
- [x] Identificação de erros de sintaxe.
- [x] Validação de procedimentos administrativos.
- [x] Documentação de procedimentos técnicos.

As competências representam os conteúdos estudados
e praticados durante esta etapa da trilha, não uma
certificação profissional.

## 11. Evolução do aprendizado

### 11.1. Conhecimentos iniciais

Esta etapa foi iniciada com a compreensão da estrutura
de usuários e grupos no Linux, avançando progressivamente
para o gerenciamento de permissões, proprietários
e controle de acessos.

### 11.2. Principais dificuldades identificadas

- Diferenciar grupos principais e suplementares.
- Memorizar os parâmetros `-g`, `-G` e `-aG`.
- Interpretar permissões de diretórios.
- Compreender a exclusão de arquivos sem permissão
  de escrita no próprio arquivo.
- Diferenciar bloqueio de senha e expiração de conta.
- Validar completamente a revogação de acessos.
- Utilizar caminhos corretos durante os testes.

### 11.3. Ações de desenvolvimento

- Revisão dos conceitos fundamentais.
- Repetição dos procedimentos administrativos.
- Simulação de cenários de atendimento técnico.
- Comparação de diferentes configurações de permissões.
- Investigação de falhas durante os laboratórios.
- Correção de comandos e procedimentos.
- Validação prática das soluções.
- Registro dos conhecimentos adquiridos.

### 11.4. Evolução observada

| Conhecimento | Evolução |
|---|---|
| Identidade | Compreensão da estrutura de usuários, UID e GID |
| Grupos | Diferenciação entre grupos principais e suplementares |
| Privilégios | Compreensão da utilização do sudo |
| Permissões | Interpretação de permissões numéricas e simbólicas |
| Diretórios | Compreensão das permissões de travessia e escrita |
| Arquivos | Validação de leitura, escrita, criação e exclusão |
| Proprietários | Configuração e correção de proprietários e grupos |
| Caminhos | Diferenciação entre caminhos absolutos e relativos |
| Segurança | Diferenciação entre bloqueio de senha e expiração de conta |
| Revogação | Aplicação de procedimentos de desprovisionamento |
| Auditoria | Preservação de dados durante a revogação |
| Troubleshooting | Investigação de erros de acesso e configuração |

### 11.5. Conhecimentos consolidados nos laboratórios

- Associação de usuários a grupos suplementares.
- Configuração de proprietários e permissões.
- Diferença entre escrita no arquivo e no diretório.
- Criação, renomeação e exclusão de arquivos.
- Bloqueio e expiração de contas.
- Validação de grupos, sessões e processos.
- Preservação de diretórios pessoais.

### 11.6. Pontos de desenvolvimento contínuo

- Aprimorar a memorização de parâmetros.
- Melhorar a precisão na digitação de comandos.
- Aprimorar o registro de evidências técnicas.
- Aprofundar a validação de mecanismos externos
  de autenticação.
- Padronizar continuamente a documentação técnica.

## 12. Consolidação do aprendizado

Os exercícios e laboratórios permitiram desenvolver
maior autonomia na administração de usuários,
grupos e permissões, com foco no princípio do
menor privilégio, na investigação de falhas e na
validação dos procedimentos executados.

A prática de revogação de acessos reforçou a importância
de verificar a conta, os grupos, as sessões e os
processos, preservando os dados quando necessário.

Os cenários trabalhados contribuíram para desenvolver
uma abordagem mais estruturada de troubleshooting,
priorizando a identificação da causa antes da aplicação
de alterações no ambiente.

## 13. Observação documental

Este documento foi consolidado a partir do histórico
de estudos e das atividades realizadas em laboratório.

Não representa uma transcrição integral da aula original.

Os chamados 003 e 006 possuem documentação parcialmente
recuperada.

Os chamados 004 e 005 foram reconstruídos como cenários
técnicos de referência. A associação aos enunciados
originais permanece provisória.

O Chamado 007 possui tabela resumida dos resultados
observados durante o laboratório prático, porém as
evidências brutas de terminal não constam no material
recuperado.

## 14. Próxima aula

Com a conclusão dos estudos de usuários, grupos
e permissões, a próxima etapa será direcionada ao
gerenciamento de arquivos e diretórios.

Os conhecimentos adquiridos serão utilizados como
base para atividades de manipulação de arquivos,
localização de informações e administração de
sistemas Linux.

**Próxima aula:** [Aula 03 — Arquivos e diretórios](aula-03-arquivos-e-diretorios.md)

---

## 15. Navegação

- [Página inicial](../index.md)
- [Aula anterior — Fundamentos Linux](aula-01-fundamentos-linux.md)
- [Chamado 003](../chamados/chamado-003.md)
- [Chamado 004](../chamados/chamado-004.md)
- [Chamado 005](../chamados/chamado-005.md)
- [Chamado 006](../chamados/chamado-006.md)
- [Chamado 007](../chamados/chamado-007.md)
- [Próxima aula — Arquivos e diretórios](aula-03-arquivos-e-diretorios.md)
