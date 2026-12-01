
# Aula 02 — Usuários, grupos e permissões

## 1. Objetivo

Desenvolver conhecimentos de administração de usuários,
grupos, privilégios, permissões, proprietários e revogação
de acessos em servidores Linux.

## 2. Módulo 01 — Identidade e privilégios

### 2.1. Conceitos

- Username: nome utilizado para identificar o usuário.
- UID: identificador numérico do usuário.
- GID: identificador numérico do grupo.
- Root: usuário administrativo com UID 0.
- Sudo: permite executar comandos com privilégios delegados.
- Home: diretório pessoal do usuário.
- Shell: interpretador de comandos.

### 2.2. Comandos

| Comando | Finalidade |
|---|---|
| whoami | Identificar usuário conectado |
| id | Consultar identidade e grupos |
| id usuario | Consultar identidade de outro usuário |
| groups usuario | Consultar grupos |
| sudo -l | Consultar privilégios sudo |
| sudo -k | Invalidar autenticação sudo armazenada |
| sudo -v | Validar autenticação sudo |
| su - usuario | Iniciar sessão como outro usuário |
| exit | Encerrar sessão atual |

Pertencer ao grupo sudo não significa que todos os comandos
executados pelo usuário possuem privilégios administrativos.

## 3. Módulo 02 — Usuários e grupos

### 3.1. Grupo principal

Cada usuário possui um grupo principal.

O grupo principal pode ser criado juntamente com o usuário
ou definido a partir de um grupo existente.

### 3.2. Grupos suplementares

Permitem conceder acessos adicionais ao usuário.

Um usuário pode pertencer a vários grupos suplementares.

### 3.3. Comandos administrativos

```bash
sudo adduser analista01
sudo groupadd monitoramento
sudo usermod -aG monitoramento analista01
```

### 3.4. Validação

```bash
id analista01
groups analista01
getent passwd analista01
getent group monitoramento
```

### 3.5. Parâmetros do usermod

| Parâmetro | Finalidade |
|---|---|
| -g | Alterar grupo principal |
| -G | Definir lista de grupos suplementares |
| -aG | Acrescentar grupos suplementares |

A utilização de -G sem -a substitui a lista de grupos
suplementares existentes.

O grupo principal não é alterado pelo parâmetro -G.

### 3.6. Remoção de grupo suplementar

```bash
sudo gpasswd -d analista01 monitoramento
```

Sintaxe:

```bash
sudo gpasswd -d USUARIO GRUPO
```

### 3.7. Arquivos importantes

| Arquivo | Finalidade |
|---|---|
| /etc/passwd | Informações das contas |
| /etc/group | Informações dos grupos |
| /etc/shadow | Informações protegidas de autenticação |
| /etc/sudoers | Configuração de privilégios sudo |

## 4. Módulo 03 — Permissões Linux

### 4.1. Tipos de permissões

| Símbolo | Valor | Significado |
|---|---:|---|
| r | 4 | Leitura |
| w | 2 | Escrita |
| x | 1 | Execução ou travessia |
| - | 0 | Ausência de permissão |

### 4.2. Combinações

| Valor | Permissão |
|---:|---|
| 0 | --- |
| 1 | --x |
| 2 | -w- |
| 3 | -wx |
| 4 | r-- |
| 5 | r-x |
| 6 | rw- |
| 7 | rwx |

### 4.3. Categorias

As permissões são divididas em três categorias:

1. Proprietário.
2. Grupo.
3. Outros.

### 4.4. Exemplos

| Permissão | Proprietário | Grupo | Outros |
|---|---|---|---|
| 600 | rw- | --- | --- |
| 640 | rw- | r-- | --- |
| 644 | rw- | r-- | r-- |
| 660 | rw- | rw- | --- |
| 664 | rw- | rw- | r-- |
| 700 | rwx | --- | --- |
| 740 | rwx | r-- | --- |
| 750 | rwx | r-x | --- |
| 755 | rwx | r-x | r-x |
| 770 | rwx | rwx | --- |
| 777 | rwx | rwx | rwx |

Evitar a utilização indiscriminada de 777.

## 5. Diferença entre arquivos e diretórios

### 5.1. Permissões em arquivos

- r: ler o conteúdo.
- w: modificar diretamente o conteúdo.
- x: executar diretamente, quando aplicável.

### 5.2. Permissões em diretórios

- r: listar nomes das entradas.
- w: modificar entradas do diretório.
- x: atravessar o diretório.

### 5.3. Relação entre permissões e operações

| Operação | Permissão necessária |
|---|---|
| Listar nomes | r no diretório |
| Atravessar | x no diretório |
| Ler arquivo | r no arquivo |
| Modificar arquivo | w no arquivo |
| Executar arquivo | x no arquivo |
| Criar arquivo | w+x no diretório |
| Excluir arquivo | w+x no diretório |
| Renomear arquivo | w+x no diretório |

Considerar também as permissões dos diretórios superiores,
ACLs, sticky bit, atributos especiais e demais restrições.

### 5.4. Conceito fundamental

Um usuário pode excluir ou renomear um arquivo sem possuir
permissão de escrita no próprio arquivo.

A exclusão e a renomeação dependem das permissões do
diretório que contém o arquivo.

A permissão x em um diretório significa travessia.
Ela não concede execução automática aos arquivos internos.

### 5.5. Comparação de cenários

Considerando um usuário pertencente ao grupo proprietário,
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

### 6.1. Comandos

| Comando | Finalidade |
|---|---|
| chmod | Alterar permissões |
| chown | Alterar proprietário e/ou grupo |
| chgrp | Alterar grupo proprietário |
| ls -l | Consultar detalhes dos arquivos |
| ls -la | Consultar incluindo arquivos ocultos |
| ls -ld | Consultar o próprio diretório |

### 6.2. Exemplos

```bash
sudo chmod 750 /opt/lab_monitoramento
sudo chmod 640 relatorio.txt
sudo chown lab_user:monitoramento relatorio.txt
sudo chgrp monitoramento relatorio.txt
```

### 6.3. Caminhos absolutos e relativos

Caminho absoluto:

```text
/opt/lab_monitoramento/relatorio.txt
```

Caminho relativo:

```text
relatorio.txt
```

O caminho relativo depende do diretório atual.

Consultar o diretório atual:

```bash
pwd
```

### 6.4. Redirecionamento

```bash
echo "Texto" > arquivo.txt
```

O operador > substitui o conteúdo existente.

```bash
echo "Texto" >> arquivo.txt
```

O operador >> acrescenta conteúdo.

### 6.5. Escrita com privilégios administrativos

```bash
echo "Texto" | sudo tee arquivo.txt
```

Utilizar tee -a para acrescentar conteúdo sem substituir
o conteúdo existente.

## 7. Módulo 05 — Revogação de acessos

### 7.1. Bloquear senha

```bash
sudo passwd -l analista01
```

### 7.2. Expirar conta

```bash
sudo usermod --expiredate 1 analista01
```

### 7.3. Remover grupo suplementar

```bash
sudo gpasswd -d analista01 monitoramento
```

### 7.4. Validar bloqueio

```bash
sudo passwd -S analista01
```

Estados:

- P: senha configurada.
- L: senha bloqueada.
- NP: sem senha.

### 7.5. Validar expiração

```bash
sudo chage -l analista01
```

### 7.6. Validar grupos

```bash
id analista01
groups analista01
```

### 7.7. Verificar sessões registradas

```bash
who
who | grep -w analista01
```

### 7.8. Verificar processos

```bash
pgrep -a -u analista01
```

Parâmetros:

- -a: exibir linha de comando completa.
- -u: filtrar pelo usuário efetivo.

### 7.9. Testar autenticação

```bash
su - analista01
```

### 7.10. Preservar e validar diretório pessoal

```bash
ls -ld /home/analista01
```

Quando necessário e autorizado:

```bash
sudo ls -la /home/analista01
```

### 7.11. Exclusão de usuários

```bash
sudo userdel analista01
```

Remove a conta, sem solicitar a remoção do home.

```bash
sudo userdel -r analista01
```

Remove a conta, o diretório pessoal e o spool de correio
quando aplicável.

Não utilizar userdel -r quando houver necessidade de
preservação de arquivos para auditoria.

### 7.12. Cuidados de segurança

Bloquear uma senha não garante a revogação de todos os
mecanismos de autenticação.

Avaliar também:

- Chaves SSH.
- Sessões existentes.
- Processos ativos.
- Grupos de acesso.
- Credenciais externas.
- Integrações e aplicações.
- Políticas de retenção de dados.

## 8. Troubleshooting

### 8.1. Falha de autenticação sudo

**Sintoma:** falhas de autenticação ao executar comandos
administrativos.

**Diagnóstico:**

```bash
whoami
id
sudo -k
sudo -v
```

**Orientação:** verificar a identidade do usuário,
os privilégios atribuídos e a autenticação.

**Referência:** [Chamado 007](../chamados/chamado-007.md).

### 8.2. Usuário não consegue ler arquivo

**Causa identificada:** o grupo proprietário do arquivo
estava incorreto.

**Diagnóstico:**

```bash
id suporte01
ls -ld /opt/lab_suporte
ls -l /opt/lab_suporte/status_servidor.txt
```

**Solução aplicada:**

```bash
sudo chown lab_user:equipe_suporte /opt/lab_suporte/status_servidor.txt
```

**Referência:** [Chamado 006](../chamados/chamado-006.md).

### 8.3. Permission denied durante redirecionamento

**Causa provável:** arquivo criado com privilégios
administrativos e sem permissão de escrita para o usuário.

**Diagnóstico:**

```bash
whoami
ls -ld /opt/lab_permissoes
ls -l /opt/lab_permissoes/teste.txt
```

**Solução aplicada:**

```bash
sudo chown lab_user:equipe_teste /opt/lab_permissoes
sudo chown lab_user:equipe_teste /opt/lab_permissoes/teste.txt
```

**Alternativa técnica:**

```bash
echo "Ambiente de testes" | sudo tee /opt/lab_permissoes/teste.txt
```

**Referência:** [Chamado 007](../chamados/chamado-007.md).

### 8.4. Arquivo incorreto durante teste de escrita

**Causa:** utilização de caminho relativo em um diretório
diferente do esperado.

**Diagnóstico:**

```bash
pwd
ls -la
```

**Orientação:** utilizar caminhos absolutos durante
testes de validação.

**Referência:** [Chamado 006](../chamados/chamado-006.md).

### 8.5. Confirmação durante exclusão de arquivo

**Sintoma:**

```text
rm: remove write-protected regular file 'relatorio.txt'?
```

A mensagem não representa necessariamente uma falha
de permissão.

O comando solicita confirmação para remover um arquivo
protegido contra escrita.

Confirmar a exclusão somente quando ela for autorizada.

**Referência:** [Chamado 007](../chamados/chamado-007.md).

### 8.6. Parâmetro de expiração incorreto

Comando incorreto:

```bash
sudo passwd --expiredate 1 teste01
```

Comando correto:

```bash
sudo usermod --expiredate 1 teste01
```

Validação:

```bash
sudo chage -l teste01
```

**Referência:** [Chamado 007](../chamados/chamado-007.md).

### 8.7. Consulta incorreta de sessões

Comando incorreto para filtrar um usuário:

```bash
who teste01
```

Comando correto:

```bash
who | grep -w teste01
```

Consulta complementar de processos:

```bash
pgrep -a -u teste01
```

**Referência:** [Chamado 007](../chamados/chamado-007.md).

### 8.8. Falha de acesso ao diretório pessoal

**Causa identificada:** diretório pessoal com permissão
750 e usuário sem associação ao grupo proprietário.

Para verificar apenas a existência do diretório:

```bash
ls -ld /home/teste01
```

Para listar o conteúdo, quando necessário e autorizado:

```bash
sudo ls -la /home/teste01
```

**Referência:** [Chamado 007](../chamados/chamado-007.md).

## 9. Chamados práticos relacionados

| Chamado | Atividade | Nota | Documentação |
|---|---|---:|---|
| 003 | Provisionamento de usuário | Não recuperada | [Consultar](../chamados/chamado-003.md) |
| 004 | Atividade pendente de confirmação | Não recuperada | [Consultar](../chamados/chamado-004.md) |
| 005 | Atividade pendente de confirmação | Não recuperada | [Consultar](../chamados/chamado-005.md) |
| 006 | Avaliação prática final | 8,50 | [Consultar](../chamados/chamado-006.md) |
| 007 | Recuperação prática | 9,67 | [Consultar](../chamados/chamado-007.md) |

### 9.1. Chamado 003 — Provisionamento de usuário

Atividade relacionada ao módulo de usuários e grupos,
conforme informações parcialmente recuperadas.

Competências relacionadas:

- Criação de usuários.
- Criação de grupos.
- Identificação de UID e GID.
- Administração de grupos suplementares.
- Validação de privilégios.

[Consultar documentação do Chamado 003](../chamados/chamado-003.md).

### 9.2. Chamado 004

Associação provisória à Aula 02.

O enunciado original, o módulo específico e as evidências
ainda precisam ser recuperados.

[Consultar documentação do Chamado 004](../chamados/chamado-004.md).

### 9.3. Chamado 005

Associação provisória à Aula 02.

O enunciado original, o módulo específico e as evidências
ainda precisam ser recuperados.

[Consultar documentação do Chamado 005](../chamados/chamado-005.md).

### 9.4. Chamado 006 — Provisionamento de ambiente de suporte

Tipo: avaliação prática final.

Competências avaliadas:

- Provisionamento de usuários e grupos.
- Configuração de proprietários.
- Administração de permissões.
- Validação de acessos.
- Troubleshooting.
- Revogação de acessos.
- Preservação de dados.
- Documentação técnica.

Resultado: 8,50/10.

[Consultar documentação do Chamado 006](../chamados/chamado-006.md).

### 9.5. Chamado 007 — Validação de permissões e revogação de acessos

Tipo: recuperação prática e consolidação de conhecimentos.

Data: 30/11/2026.

Objetivos:

- Superar dificuldades identificadas nas avaliações anteriores.
- Consolidar a diferença entre permissões de arquivos e diretórios.
- Comprovar na prática o comportamento das permissões.
- Desenvolver autonomia na execução de comandos.
- Aprimorar a capacidade de troubleshooting.
- Executar e validar procedimentos de revogação de acessos.
- Melhorar o registro de evidências técnicas.

#### Resultado da avaliação

| Etapa | Nota |
|---|---:|
| Provisionamento | 9,50 |
| Testes de permissões | 10,00 |
| Revogação de acessos | 9,50 |
| Média final | 9,67 |

Situação: aprovado.

[Consultar documentação do Chamado 007](../chamados/chamado-007.md).

## 10. Histórico de avaliações

### 10.1. Avaliações originais

| Avaliação | Nota |
|---|---:|
| Módulo 01 — Identidade e privilégios | 9,00 |
| Módulo 02 — Usuários e grupos | 8,50 |
| Módulo 03 — Permissões Linux | 10,00 |
| Módulo 04 — Proprietários e grupos | 9,50 |
| Módulo 05 — Revogação de acessos | 9,00 |
| Chamado 006 — Avaliação prática final | 8,50 |
| Média original da aula | 9,08 |

### 10.2. Revisões e recuperações

| Avaliação | Nota |
|---|---:|
| Revisão anterior | 8,75 |
| Recuperação teórica 01 | 6,00 |
| Recuperação teórica 02 | 6,67 |
| Revisão de 30/11/2026 | 8,20 |
| Recuperação prática — Chamado 007 | 9,67 |

## 11. Competências desenvolvidas

- Administração de usuários Linux.
- Administração de grupos.
- Identificação de UID e GID.
- Gerenciamento de privilégios.
- Utilização do sudo.
- Configuração de permissões numéricas.
- Interpretação de permissões simbólicas.
- Configuração de proprietários.
- Configuração de grupos proprietários.
- Validação de permissões de arquivos.
- Validação de permissões de diretórios.
- Utilização de caminhos absolutos e relativos.
- Redirecionamento de conteúdo.
- Diagnóstico de erros de acesso.
- Bloqueio de senhas.
- Expiração de contas.
- Revogação de grupos suplementares.
- Consulta de sessões.
- Consulta de processos.
- Preservação de diretórios pessoais.
- Documentação de procedimentos técnicos.

## 12. Evolução do aprendizado

### 12.1. Principais dificuldades identificadas

- Diferenciar grupos principais e suplementares.
- Memorizar os parâmetros -g, -G e -aG.
- Interpretar permissões de diretórios.
- Compreender a exclusão de arquivos sem permissão
  de escrita no próprio arquivo.
- Diferenciar bloqueio de senha e expiração de conta.
- Validar completamente a revogação de acessos.
- Utilizar caminhos corretos durante os testes.

### 12.2. Dificuldades superadas nos cenários avaliados

- Associação de usuários a grupos suplementares.
- Configuração de proprietários e permissões.
- Diferença entre escrita no arquivo e no diretório.
- Criação, renomeação e exclusão de arquivos.
- Bloqueio e expiração de contas.
- Validação de grupos, sessões e processos.
- Preservação de diretórios pessoais.

### 12.3. Pontos de desenvolvimento

- Memorização de parâmetros.
- Precisão na digitação de comandos.
- Registro completo de evidências.
- Validação de mecanismos externos de autenticação.
- Padronização da documentação técnica.

## 13. Resultado pedagógico

| Indicador | Resultado |
|---|---|
| Status da aula | Concluída |
| Média original | 9,08/10 |
| Avaliação prática final | 8,50/10 |
| Recuperação prática | 9,67/10 |
| Situação | Aprovado |

O aluno demonstrou evolução na compreensão das permissões
Linux e na execução de procedimentos administrativos.

As principais dificuldades conceituais foram superadas
nos cenários avaliados e validadas por meio de testes
práticos no servidor LAB-LINUX-01.

A recuperação prática demonstrou capacidade de executar
procedimentos de provisionamento, validação de permissões,
troubleshooting e revogação de acessos.

## 14. Observação documental

Conteúdo consolidado a partir do histórico de estudos.

Este documento não representa uma transcrição integral
da aula original.

Os chamados 003 e 006 possuem documentação parcialmente
recuperada.

Os chamados 004 e 005 possuem associação provisória
e aguardam confirmação do conteúdo original.

O Chamado 007 possui documentação detalhada das evidências
disponíveis durante a recuperação prática.

## 15. Próxima aula

Aula 03 — Gerenciamento de arquivos e diretórios.

## 16. Navegação

- [Página inicial](../README.md)
- [Aula anterior — Fundamentos Linux](aula-01-fundamentos.md)
- [Chamado 003](../chamados/chamado-003.md)
- [Chamado 004](../chamados/chamado-004.md)
- [Chamado 005](../chamados/chamado-005.md)
- [Chamado 006](../chamados/chamado-006.md)
- [Chamado 007](../chamados/chamado-007.md)
