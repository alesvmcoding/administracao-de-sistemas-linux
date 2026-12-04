# Chamado 007 — Validação de permissões e revogação de acessos

## 1. Identificação

- Servidor: LAB-LINUX-01.
- Categoria: Administração Linux.
- Tipo: Laboratório prático de consolidação e validação técnica.
- Data: 30/11/2026.
- Status documental: Parcialmente recuperado.

## 2. Vínculo com a aula

[Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)

**Módulos relacionados:**

- Módulo 01 — Identidade e privilégios.
- Módulo 02 — Usuários e grupos.
- Módulo 03 — Permissões Linux.
- Módulo 04 — Proprietários e grupos.
- Módulo 05 — Revogação de acessos.

## 3. Cenário

Executar um laboratório prático em três etapas para comprovar na prática a diferença entre permissões de arquivos e permissões de diretórios, diagnosticar inconsistências de configuração e validar procedimentos completos de revogação de acessos.

## 4. Requisitos

- Provisionar usuário `teste01`, grupo `equipe_teste`, diretório `/opt/lab_permissoes` e arquivo `teste.txt`.
- Configurar proprietário `lab_user`, grupo `equipe_teste`, permissão `770` no diretório e `640` no arquivo.
- Validar leitura, modificação direta, criação, renomeação e exclusão de arquivos sem privilégios administrativos.
- Executar e validar bloqueio de senha, expiração da conta, remoção do grupo suplementar, verificação de sessões/processos e preservação do diretório pessoal.

## 5. Procedimento técnico de referência

### 5.1. Etapa 01 — Provisionamento

```bash
sudo adduser teste01
sudo groupadd equipe_teste
sudo usermod -aG equipe_teste teste01
sudo mkdir -p /opt/lab_permissoes
sudo touch /opt/lab_permissoes/teste.txt
sudo chown lab_user:equipe_teste /opt/lab_permissoes
sudo chown lab_user:equipe_teste /opt/lab_permissoes/teste.txt
sudo chmod 770 /opt/lab_permissoes
sudo chmod 640 /opt/lab_permissoes/teste.txt
```

### 5.2. Etapa 02 — Validação de permissões

Testes executados com o usuário `teste01`, sem privilégios administrativos:

```bash
su - teste01
cd /opt/lab_permissoes
ls -la
cat teste.txt
echo "teste" >> teste.txt
touch novo.txt
mv novo.txt novo_renomeado.txt
rm novo_renomeado.txt
exit
```

### 5.3. Etapa 03 — Revogação de acessos

```bash
sudo passwd -l teste01
sudo usermod --expiredate 1 teste01
sudo gpasswd -d teste01 equipe_teste
sudo passwd -S teste01
sudo chage -l teste01
id teste01
who | grep -w teste01
pgrep -a -u teste01
ls -ld /home/teste01
```

### 5.4. Finalidade dos comandos

| Comando | Finalidade |
|---|---|
| `chmod 770` / `chmod 640` | Definir permissões do diretório e do arquivo |
| `chown lab_user:equipe_teste` | Definir proprietário e grupo proprietário |
| `passwd -l` / `passwd -S` | Bloquear a senha e consultar seu estado |
| `usermod --expiredate 1` / `chage -l` | Expirar a conta e validar a expiração |
| `gpasswd -d` | Remover o usuário do grupo suplementar |
| `who \| grep -w` | Filtrar sessões registradas do usuário |
| `pgrep -a -u` | Consultar processos ativos associados ao usuário |
| `ls -ld` | Confirmar a preservação do diretório pessoal |

### 5.5. Fluxo do laboratório

```mermaid
flowchart TD
    A["Etapa 01 — Provisionamento"] --> B["Configurar diretório 770 e arquivo 640"]
    B --> C["Etapa 02 — Validação de permissões como teste01"]
    C --> D["Comprovar diferença arquivo vs diretório"]
    D --> E["Etapa 03 — Bloqueio, expiração e remoção de grupo"]
    E --> F["Validar sessões, processos, su e preservação do home"]
```

## 6. Informações recuperadas e resultados observados

### 6.1. Configuração do ambiente de testes

| Recurso | Configuração |
|---|---|
| Usuário | `teste01` |
| Grupo | `equipe_teste` |
| Diretório | `/opt/lab_permissoes` |
| Arquivo | `teste.txt` |
| Proprietário | `lab_user` |
| Grupo proprietário | `equipe_teste` |
| Permissão do diretório | `770` |
| Permissão do arquivo | `640` |

### 6.2. Resultados técnicos observados

| Etapa | Resultado observado |
|---|---|
| Provisionamento | Usuário, grupo e recursos configurados |
| Configuração de permissões | Diretório com permissão `770` e arquivo com permissão `640` |
| Teste de leitura | Permitido |
| Alteração direta do conteúdo | Negada |
| Criação de arquivos | Permitida |
| Renomeação de arquivos | Permitida |
| Exclusão de arquivos | Permitida |
| Bloqueio da senha | Realizado |
| Expiração da conta | Realizada |
| Revogação do grupo suplementar | Realizada |
| Consulta de sessões e processos | Realizada, sem registros correspondentes identificados |
| Autenticação via `su` | Negada |
| Diretório pessoal | Preservado |

Os resultados apresentados correspondem às verificações resumidas do ambiente de laboratório em 30/11/2026.

A negativa de autenticação via `su` não comprova, isoladamente, a revogação de todos os mecanismos de acesso.

## 7. Troubleshooting

Ocorrências registradas na Aula 02 e vinculadas a este laboratório:

### 7.1. Falha de autenticação `sudo`

**Sintoma:** falhas de autenticação ao executar comandos administrativos.

```bash
whoami
id
sudo -k
sudo -v
```

**Solução / Orientação técnica**

A partir de uma conta administrativa, confirmar privilégios delegados e estado da conta:

```bash
sudo -l -U usuario
sudo passwd -S usuario
sudo chage -l usuario
```

- Se o usuário não tiver privilégio `sudo` e a delegação for autorizada, adicioná-lo com `sudo usermod -aG sudo usuario` e iniciar nova sessão.
- Se a senha estiver bloqueada (`L`) ou a conta expirada, confirmar se houve revogação intencional antes de qualquer ajuste autorizado.
- Caso tenha privilégio e conta ativa, conferir a senha e revalidar com `sudo -v`.

**Aprendizado:** diferenciar problemas de autenticação de ausência de privilégios administrativos.

### 7.2. `Permission denied` durante redirecionamento

**Sintoma:** falha ao tentar inserir conteúdo em `/opt/lab_permissoes/teste.txt`.

**Solução aplicada / Alternativa técnica:** ajustar propriedade ou utilizar `sudo tee`:

```bash
sudo chown lab_user:equipe_teste /opt/lab_permissoes
sudo chown lab_user:equipe_teste /opt/lab_permissoes/teste.txt
echo "Ambiente de testes" | sudo tee /opt/lab_permissoes/teste.txt
```

### 7.3. Confirmação durante exclusão de arquivo

**Sintoma:** `rm: remove write-protected regular file 'relatorio.txt'?`

**Aprendizado:** um usuário pode excluir um arquivo sem permissão `w` no próprio arquivo, desde que possua `w+x` no diretório que o contém.

### 7.4. Parâmetro de expiração incorreto

**Comando incorreto:** `sudo passwd --expiredate 1 teste01`

**Comando correto:**

```bash
sudo usermod --expiredate 1 teste01
sudo chage -l teste01
```

### 7.5. Consulta incorreta de sessões

**Comando incorreto:** `who teste01`

**Comando correto:**

```bash
who | grep -w teste01
pgrep -a -u teste01
```

### 7.6. Falha de acesso ao diretório pessoal

**Sintoma:** falha ao listar o conteúdo do diretório pessoal de outro usuário (`750`).

```bash
ls -ld /home/teste01
sudo ls -la /home/teste01
```

**Aprendizado:** diferenciar a consulta das propriedades de um diretório da listagem de seu conteúdo.

## 8. Critérios de validação técnica

| Requisito | Resultado esperado |
|---|---|
| Permissões configuradas | Diretório `/opt/lab_permissoes` (`770`) e `teste.txt` (`640`) |
| Leitura vs. escrita no arquivo | Leitura permitida e escrita direta negada para `teste01` |
| Operações no diretório | Criação, renomeação e exclusão permitidas via `w+x` no diretório |
| Desativação da conta | Senha bloqueada (`L`) e conta expirada |
| Limpeza de autorizações | Grupo `equipe_teste` removido |
| Auditoria e retenção | Sessões/processos verificados e `/home/teste01` preservado |

## 9. Conhecimentos relacionados

- Administração de usuários e grupos.
- Autenticação e privilégios administrativos.
- Configuração de permissões e proprietários.
- Manipulação de arquivos e redirecionamento.
- Diagnóstico e correção de erros.
- Bloqueio de senhas e expiração de contas.
- Revogação de grupos.
- Consulta de sessões e processos.
- Preservação de diretórios pessoais.
- Princípio do menor privilégio.

## 10. Aprendizados técnicos

O laboratório permitiu consolidar a compreensão das permissões Linux e sua aplicação em cenários de administração de infraestrutura.

Os testes realizados demonstraram que as permissões de um arquivo e as permissões do diretório que o contém possuem responsabilidades distintas: um usuário pode estar impedido de modificar diretamente o conteúdo de um arquivo, mas possuir autorização para renomeá-lo ou excluí-lo dependendo das permissões atribuídas ao diretório.

### 10.1. Evolução do conhecimento

| Conhecimento | Aprendizado |
|---|---|
| Permissões arquivo vs. diretório | Distinção prática entre escrita no conteúdo e alteração de entradas |
| Redirecionamento com privilégio | Uso de `sudo tee` em arquivos protegidos |
| Expiração vs. bloqueio | Uso correto de `usermod --expiredate` e `passwd -l` |
| Sessões e processos | Uso combinado de `who \| grep -w` e `pgrep -a -u` |

### 10.2. Aplicação em ambientes corporativos

- Administração de servidores Linux.
- Provisionamento de acessos.
- Configuração de ambientes compartilhados.
- Investigação de incidentes relacionados a permissões.
- Troubleshooting de autenticação e autorização.
- Revogação de acessos de colaboradores.
- Segurança de infraestrutura.
- Preservação de informações para auditoria.
- Documentação de procedimentos operacionais.

### 10.3. Boas práticas

- Validar na prática as permissões utilizando a identidade real afetada (sem `sudo`).
- Diferenciar comandos de senha (`passwd`) dos de conta (`usermod`, `chage`).
- Registrar saídas reais de terminal nos novos chamados a partir do Chamado 008.

## 11. Observação documental

Este chamado possui registro detalhado de objetivos, competências, resultados resumidos da atividade de 30/11/2026 e casos de troubleshooting vinculados na Aula 02.

Entretanto, as saídas brutas de terminal não constam no material recuperado, razão pela qual os blocos de comandos representam procedimentos de referência alinhados às verificações documentadas.

---

## 12. Navegação

- [Página inicial](../index.md)
- [Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)
- [Catálogo de chamados](README.md)
- [Chamado anterior — 006](chamado-006.md)
- [Próximo chamado — 008](chamado-008.md)
