# Chamado 003 — Provisionamento de usuários e grupos

## 1. Identificação

- Servidor: LAB-LINUX-01.
- Categoria: Administração Linux.
- Tipo: Provisionamento de acesso.
- Status documental: Parcialmente recuperado.

## 2. Vínculo com a aula

[Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)

**Módulos relacionados:**

- Módulo 02 — Usuários e grupos.

## 3. Cenário reconstruído

Provisionar uma conta de usuário para atividades de monitoramento, sem conceder privilégios administrativos.

O cenário busca reproduzir uma solicitação corporativa de provisionamento de acesso, considerando a necessidade de conceder somente os privilégios necessários para o desempenho das atividades do usuário.

## 4. Requisitos

- Criar o usuário `analista01`.
- Criar o grupo `monitoramento`.
- Adicionar o usuário ao grupo suplementar.
- Preservar os grupos existentes.
- Não conceder privilégios sudo.
- Validar a identidade do usuário.
- Validar o diretório pessoal.
- Validar os grupos atribuídos.

## 5. Procedimento técnico de referência

### 5.1. Criação do usuário

```bash
sudo adduser analista01
```

O comando realiza a criação da conta de usuário e, na configuração padrão do Ubuntu, também prepara seu diretório pessoal.

### 5.2. Criação do grupo

```bash
sudo groupadd monitoramento
```

O grupo será utilizado para organizar os acessos relacionados às atividades de monitoramento.

### 5.3. Associação ao grupo suplementar

```bash
sudo usermod -aG monitoramento analista01
```

A utilização do parâmetro `-aG` permite acrescentar o grupo suplementar sem remover as associações existentes.

### 5.4. Finalidade dos comandos

| Comando | Finalidade |
|---|---|
| `adduser` | Criar uma conta de usuário |
| `groupadd` | Criar um grupo no sistema |
| `usermod -aG` | Acrescentar grupos suplementares |
| `id` | Consultar UID, GID e grupos |
| `groups` | Consultar os grupos do usuário |
| `getent passwd` | Consultar informações da conta |
| `getent group` | Consultar informações do grupo |
| `sudo -l -U` | Consultar privilégios sudo de um usuário |
| `su -` | Iniciar uma sessão como outro usuário |

### 5.5. Fluxo de provisionamento

```mermaid
flowchart TD
    A["Solicitação de acesso"] --> B["Identificar requisitos"]
    B --> C["Criar usuário"]
    C --> D["Criar grupo"]
    D --> E["Associar usuário ao grupo"]
    E --> F["Validar identidade e grupos"]
    F --> G["Verificar privilégios administrativos"]
    G --> H["Testar autenticação"]
    H --> I["Validar diretório pessoal"]
    I --> J["Documentar procedimento"]
```

## 6. Validação

### 6.1. Validação da identidade

```bash
id analista01
```

Informações a serem verificadas:

- Identificador numérico do usuário — UID.
- Identificador do grupo principal — GID.
- Grupo principal.
- Grupos suplementares.

### 6.2. Validação dos grupos

```bash
groups analista01
getent group monitoramento
```

Verificar se o usuário pertence ao grupo `monitoramento` e se os grupos anteriormente atribuídos foram preservados.

### 6.3. Validação das informações da conta

```bash
getent passwd analista01
```

Consultar as informações cadastrais da conta, incluindo o diretório pessoal e o shell configurado.

### 6.4. Validação dos privilégios administrativos

```bash
sudo -l -U analista01
```

O resultado esperado é que o usuário não possua autorização para executar comandos administrativos por meio do sudo.

A ausência de associação ao grupo sudo, isoladamente, não garante a inexistência de privilégios administrativos.

### 6.5. Validação da autenticação

```bash
su - analista01
whoami
id
pwd
exit
```

| Comando | Resultado esperado |
|---|---|
| `su - analista01` | Iniciar sessão como analista01 |
| `whoami` | Identificar o usuário analista01 |
| `id` | Exibir a identidade e os grupos atribuídos |
| `pwd` | Exibir o diretório /home/analista01 |
| `exit` | Encerrar a sessão do usuário |

O teste de autenticação deve ser realizado a partir de uma conta não privilegiada quando o objetivo for validar a autenticação por senha.

## 7. Informações recuperadas do laboratório

| Informação | Resultado |
|---|---|
| Usuário | analista01 |
| UID | 1001 |
| GID principal | 1001 |
| Grupo principal | analista01 |
| Grupos suplementares | users, monitoramento |
| Diretório pessoal | /home/analista01 |
| Privilégios administrativos | Não concedidos |

As informações apresentadas foram recuperadas do histórico do laboratório da Aula 02.

Não foi recuperada uma transcrição integral dos comandos e resultados associados especificamente a este chamado.

## 8. Troubleshooting

### 8.1. Criação de grupos

**Dificuldade identificada**

Diferenciar a criação de um grupo da associação de um usuário a um grupo existente.

**Comando para criação**

```bash
sudo groupadd monitoramento
```

**Comando para associação**

```bash
sudo usermod -aG monitoramento analista01
```

**Aprendizado**

O comando `groupadd` cria um grupo no sistema, mas não adiciona automaticamente usuários ao grupo.

A associação deve ser realizada por meio de um comando apropriado, como `usermod`.

### 8.2. Preservação dos grupos suplementares

**Situação de risco**

Utilizar o parâmetro `-G` sem `-a` durante a associação de um usuário a um novo grupo.

```bash
sudo usermod -G monitoramento analista01
```

Esse comando substitui a lista de grupos suplementares existentes pela lista informada.

**Procedimento recomendado**

```bash
sudo usermod -aG monitoramento analista01
```

**Validação**

```bash
id analista01
groups analista01
```

**Aprendizado**

A utilização incorreta dos parâmetros pode provocar a remoção involuntária de acessos anteriormente concedidos.

### 8.3. Diferença entre os parâmetros do usermod

| Parâmetro | Finalidade | Impacto |
|---|---|---|
| `-g` | Alterar grupo principal | Modifica o grupo principal |
| `-G` | Definir grupos suplementares | Substitui a lista existente |
| `-aG` | Acrescentar grupos suplementares | Preserva as associações existentes |

O parâmetro `-G` não altera o grupo principal do usuário.

### 8.4. Atualização dos grupos na sessão

Após alterar os grupos suplementares de um usuário, uma sessão já existente pode continuar utilizando as associações anteriores.

Quando necessário, encerrar a sessão e realizar uma nova autenticação.

```bash
exit
su - analista01
id
```

**Aprendizado**

A alteração das informações da conta não atualiza automaticamente os grupos de todos os processos e sessões existentes.

## 9. Critérios de validação técnica

| Requisito | Resultado esperado |
|---|---|
| Criação do usuário | Conta disponível no sistema |
| Criação do grupo | Grupo monitoramento disponível |
| Associação ao grupo | Usuário pertencente ao grupo monitoramento |
| Preservação dos grupos | Associações anteriores mantidas |
| Grupo principal | Identificado corretamente |
| Diretório pessoal | /home/analista01 disponível |
| Privilégios administrativos | Não concedidos |
| Autenticação | Sessão iniciada com sucesso |
| Identidade | UID e GID identificados |

Os critérios representam as verificações necessárias para validar o provisionamento e não constituem novas evidências de execução.

## 10. Conhecimentos relacionados

- Administração de usuários Linux.
- Administração de grupos.
- Identificação de UID e GID.
- Grupos principais e suplementares.
- Gerenciamento de contas.
- Controle de privilégios administrativos.
- Validação de autenticação.
- Preservação de acessos existentes.
- Princípio do menor privilégio.
- Troubleshooting de acessos.

## 11. Aprendizados técnicos

O cenário contribui para a compreensão da estrutura de identidades e grupos em sistemas Linux.

A criação de usuários e a associação a grupos suplementares permitem organizar os acessos de acordo com as necessidades operacionais de cada equipe.

A diferenciação entre os parâmetros `-g`, `-G` e `-aG` é fundamental para evitar alterações indevidas nas permissões dos usuários.

### 11.1. Evolução do conhecimento

| Conhecimento | Aprendizado |
|---|---|
| Usuários | Compreensão do processo de criação de contas |
| UID e GID | Identificação numérica de usuários e grupos |
| Grupo principal | Compreensão da associação principal da conta |
| Grupos suplementares | Organização de acessos adicionais |
| Usermod | Diferenciação entre alteração e inclusão de grupos |
| Privilégios | Aplicação do princípio do menor privilégio |
| Autenticação | Validação da identidade em uma sessão |
| Segurança | Preservação dos acessos existentes |
| Troubleshooting | Investigação de problemas de associação a grupos |

### 11.2. Aplicação em ambientes corporativos

Os conhecimentos trabalhados neste cenário podem ser aplicados em atividades como:

- Provisionamento de novos colaboradores.
- Administração de contas de serviço.
- Organização de acessos por equipes.
- Controle de privilégios administrativos.
- Revisão de acessos.
- Investigação de problemas de autenticação e autorização.
- Padronização de procedimentos de administração Linux.

### 11.3. Boas práticas

- Sempre utilizar `-aG` ao acrescentar grupos suplementares para não remover associações existentes.
- Aplicar o princípio do menor privilégio evitando concessões desnecessárias de `sudo`.
- Validar identidade, grupos e diretório pessoal após o provisionamento.

## 12. Observação documental

Este documento foi consolidado utilizando informações parcialmente recuperadas do laboratório da Aula 02.

A associação dessas informações ao Chamado 003 não foi confirmada pelo enunciado original.

Os comandos, fluxogramas, orientações complementares e critérios de validação representam procedimentos técnicos de referência, não uma transcrição integral do terminal.

Todos os cenários são desenvolvidos em ambiente de laboratório.

---

## 13. Navegação

- [Página inicial](../index.md)
- [Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)
- [Catálogo de chamados](README.md)
- [Chamado anterior — 002](chamado-002.md)
- [Próximo chamado — 004](chamado-004.md)
