# Chamado 004 — Configuração de proprietários e permissões

## 1. Identificação

- Servidor: LAB-LINUX-01.
- Categoria: Administração Linux.
- Tipo: Configuração de acesso.
- Status documental: Reconstruído.

## 2. Vínculo com a aula

[Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)

**Módulos relacionados:**

- Módulo 03 — Permissões Linux.
- Módulo 04 — Proprietários e grupos.

## 3. Cenário reconstruído

Configurar um diretório de monitoramento, permitindo que os integrantes do grupo consultem relatórios, sem autorização para modificar ou excluir os arquivos.

O cenário busca reproduzir uma necessidade corporativa de compartilhamento controlado de informações, aplicando o princípio do menor privilégio e restringindo operações não autorizadas.

## 4. Requisitos

- Utilizar o usuário `analista01`.
- Utilizar o grupo `monitoramento`.
- Criar o diretório `/opt/lab_monitoramento`.
- Criar o arquivo `relatorio.txt`.
- Definir `lab_user` como proprietário.
- Definir `monitoramento` como grupo proprietário.
- Aplicar permissão 750 ao diretório.
- Aplicar permissão 640 ao arquivo.
- Validar as restrições de acesso.

## 5. Procedimento técnico de referência

### 5.1. Criação do diretório

```bash
sudo mkdir -p /opt/lab_monitoramento
```

O parâmetro `-p` permite criar os diretórios intermediários necessários e evita erros caso o diretório já exista.

### 5.2. Criação do arquivo

```bash
sudo touch /opt/lab_monitoramento/relatorio.txt
```

O arquivo será utilizado para os testes de acesso e validação das permissões.

### 5.3. Configuração dos proprietários

```bash
sudo chown lab_user:monitoramento /opt/lab_monitoramento

sudo chown lab_user:monitoramento /opt/lab_monitoramento/relatorio.txt
```

O usuário `lab_user` será responsável pela administração dos recursos, enquanto o grupo `monitoramento` receberá os acessos definidos pelas permissões.

### 5.4. Configuração das permissões

```bash
sudo chmod 750 /opt/lab_monitoramento
sudo chmod 640 /opt/lab_monitoramento/relatorio.txt
```

### 5.5. Finalidade dos comandos

| Comando | Finalidade |
|---|---|
| `mkdir -p` | Criar diretórios |
| `touch` | Criar arquivos vazios ou atualizar seus timestamps |
| `chown` | Alterar proprietário e grupo |
| `chgrp` | Alterar grupo proprietário |
| `chmod` | Alterar permissões |
| `ls -ld` | Consultar propriedades de um diretório |
| `ls -l` | Consultar propriedades de arquivos |
| `id` | Consultar identidade e grupos do usuário |

### 5.6. Fluxo de configuração

```mermaid
flowchart TD
    A["Identificar requisitos de acesso"]
    B["Criar diretório e arquivo"]
    C["Configurar proprietários e grupos"]
    D["Aplicar permissões"]
    E["Validar configuração"]
    F["Testar acesso como usuário"]
    G{"Permissões adequadas?"}
    H["Investigar e corrigir configuração"]
    I["Documentar resultados"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G -->|Não| H
    H --> E
    G -->|Sim| I
```

## 6. Validação da configuração

### 6.1. Validação do diretório

```bash
ls -ld /opt/lab_monitoramento
```

### 6.2. Validação do arquivo

```bash
ls -l /opt/lab_monitoramento/relatorio.txt
```

### 6.3. Validação da identidade do usuário

```bash
id analista01
groups analista01
```

Verificar se o usuário pertence ao grupo `monitoramento`.

### 6.4. Configuração esperada

| Recurso | Proprietário | Grupo | Permissão |
|---|---|---|---|
| lab_monitoramento | lab_user | monitoramento | 750 |
| relatorio.txt | lab_user | monitoramento | 640 |

### 6.5. Representação simbólica esperada

```text
drwxr-x--- lab_user monitoramento lab_monitoramento
-rw-r----- lab_user monitoramento relatorio.txt
```

A representação acima é ilustrativa e corresponde à configuração esperada, não a uma saída original recuperada do terminal.

## 7. Testes de acesso

Os testes devem ser realizados utilizando o usuário `analista01`, sem recorrer a privilégios administrativos.

### 7.1. Autenticação e identificação

```bash
su - analista01
whoami
id
```

### 7.2. Acesso ao diretório

```bash
cd /opt/lab_monitoramento
pwd
ls
```

**Resultado esperado:** acesso e listagem permitidos.

### 7.3. Leitura do arquivo

```bash
cat relatorio.txt
```

**Resultado esperado:** leitura permitida.

Caso o arquivo esteja vazio, a ausência de conteúdo não representa uma falha de leitura.

### 7.4. Teste de escrita

```bash
echo "Novo registro" >> relatorio.txt
```

**Resultado esperado:** escrita negada.

O grupo proprietário possui somente permissão de leitura no arquivo.

### 7.5. Teste de criação

```bash
touch novo.txt
```

**Resultado esperado:** criação negada.

O grupo proprietário não possui permissão de escrita no diretório.

### 7.6. Teste de renomeação

```bash
mv relatorio.txt relatorio_novo.txt
```

**Resultado esperado:** renomeação negada.

### 7.7. Teste de exclusão

```bash
rm relatorio.txt
```

**Resultado esperado:** exclusão negada.

### 7.8. Encerramento da sessão

```bash
exit
```

Os testes de alteração, renomeação e exclusão devem ser realizados somente em arquivos descartáveis de laboratório.

Caso uma operação seja permitida inesperadamente, interromper os testes e investigar a configuração antes de prosseguir.

## 8. Resultados esperados

Considerando um usuário pertencente ao grupo proprietário, sem privilégios administrativos ou permissões adicionais:

| Operação | Resultado esperado | Fundamentação |
|---|---|---|
| Listar diretório | Permitido | Grupo possui leitura no diretório |
| Atravessar diretório | Permitido | Grupo possui travessia no diretório |
| Ler arquivo | Permitido | Grupo possui leitura no arquivo |
| Modificar arquivo | Negado | Grupo não possui escrita no arquivo |
| Criar arquivo | Negado | Grupo não possui escrita no diretório |
| Renomear arquivo | Negado | Grupo não possui escrita no diretório |
| Excluir arquivo | Negado | Grupo não possui escrita no diretório |
| Executar diretamente o arquivo | Negado | Grupo não possui execução no arquivo |

Os resultados apresentados representam o comportamento esperado para as permissões configuradas.

## 9. Fundamentação técnica

### 9.1. Permissão do diretório — 750

```text
7              5          0
rwx            r-x        ---
Proprietário   Grupo      Outros
```

| Categoria | Permissão | Acesso |
|---|---|---|
| Proprietário | rwx | Leitura, escrita e travessia |
| Grupo | r-x | Leitura e travessia |
| Outros | --- | Sem acesso |

### 9.2. Permissão do arquivo — 640

```text
6              4          0
rw-            r--        ---
Proprietário   Grupo      Outros
```

| Categoria | Permissão | Acesso |
|---|---|---|
| Proprietário | rw- | Leitura e escrita |
| Grupo | r-- | Somente leitura |
| Outros | --- | Sem acesso |

### 9.3. Representação da estrutura de acesso

```mermaid
flowchart TD
    A["Diretório /opt/lab_monitoramento — 750"]
    B["Arquivo relatorio.txt — 640"]
    C["Proprietário: lab_user"]
    D["Grupo: monitoramento"]
    E["Outros usuários"]

    A --> B
    C -->|Leitura, escrita e travessia| A
    C -->|Leitura e escrita| B
    D -->|Leitura e travessia| A
    D -->|Somente leitura| B
    E -->|Sem acesso| A
```

### 9.4. Diferença entre permissões de arquivos e diretórios

| Permissão | Arquivo | Diretório |
|---|---|---|
| r | Ler conteúdo | Listar nomes das entradas |
| w | Modificar conteúdo | Modificar entradas |
| x | Executar diretamente | Atravessar o diretório |

A criação, renomeação e exclusão de arquivos normalmente dependem das permissões de escrita e travessia no diretório que contém esses arquivos.

Também devem ser consideradas restrições adicionais, como ACLs, sticky bit, atributos especiais e permissões dos diretórios superiores.

### 9.5. Diferença entre comandos administrativos

| Comando | Finalidade |
|---|---|
| `chmod` | Alterar permissões |
| `chown` | Alterar proprietário e/ou grupo |
| `chgrp` | Alterar grupo proprietário |

## 10. Troubleshooting

### 10.1. Usuário não consegue acessar o diretório

**Sintoma**

O usuário recebe uma mensagem de acesso negado ao tentar acessar o diretório de monitoramento.

**Possíveis causas**

- Usuário não associado ao grupo correto.
- Grupo proprietário incorreto.
- Ausência de permissão de travessia.
- Sessão iniciada antes da alteração dos grupos.
- Restrições nos diretórios superiores.

**Diagnóstico**

```bash
id analista01
groups analista01
ls -ld /opt
ls -ld /opt/lab_monitoramento
```

**Procedimento corretivo de referência**

Aplicar a correção conforme a causa confirmada no diagnóstico:

- **Usuário não associado ao grupo `monitoramento`:**

```bash
sudo usermod -aG monitoramento analista01
```

  *(Encerrar a sessão ativa do usuário e iniciar nova sessão para que o grupo seja reconhecido.)*

- **Grupo proprietário do diretório incorreto:**

```bash
sudo chgrp monitoramento /opt/lab_monitoramento
```

- **Ausência de permissão de leitura ou travessia (`r-x`) para o grupo:**

```bash
sudo chmod 750 /opt/lab_monitoramento
```

**Validação**

```bash
id analista01
ls -ld /opt/lab_monitoramento
```

Repetir o teste de acesso como `analista01` (`su - analista01`, `cd /opt/lab_monitoramento`, `ls`).

### 10.2. Usuário acessa o diretório, mas não consegue ler o arquivo

**Sintoma**

O usuário consegue acessar o diretório, porém não consegue consultar o conteúdo do relatório.

**Possíveis causas**

- Grupo proprietário do arquivo incorreto.
- Ausência de permissão de leitura.
- Restrições adicionais de acesso.

**Diagnóstico**

```bash
id analista01
ls -ld /opt/lab_monitoramento
ls -l /opt/lab_monitoramento/relatorio.txt
```

**Procedimento corretivo de referência**

Caso seja confirmado que o grupo proprietário está incorreto:

```bash
sudo chgrp monitoramento /opt/lab_monitoramento/relatorio.txt
```

Caso a permissão esteja incorreta:

```bash
sudo chmod 640 /opt/lab_monitoramento/relatorio.txt
```

**Validação**

```bash
ls -l /opt/lab_monitoramento/relatorio.txt
```

Realizar novamente o teste de leitura como `analista01`.

### 10.3. Usuário consegue modificar ou excluir arquivos indevidamente

**Sintoma**

O usuário consegue realizar operações que deveriam estar restritas.

**Diagnóstico**

```bash
id analista01
ls -ld /opt/lab_monitoramento
ls -l /opt/lab_monitoramento/relatorio.txt
```

**Verificações**

- Permissão de escrita no arquivo.
- Permissão de escrita no diretório.
- Proprietário dos recursos.
- Grupos atribuídos ao usuário.
- Existência de privilégios adicionais.
- Existência de ACLs ou outras configurações de acesso.

**Procedimento corretivo de referência**

Remover permissões excessivas e restaurar propriedade e modos conforme o princípio do menor privilégio:

```bash
# Restaurar proprietário e grupo proprietário esperados
sudo chown lab_user:monitoramento /opt/lab_monitoramento
sudo chown lab_user:monitoramento /opt/lab_monitoramento/relatorio.txt

# Remover escrita do grupo no diretório (impedindo criar, renomear e excluir) e no arquivo
sudo chmod 750 /opt/lab_monitoramento
sudo chmod 640 /opt/lab_monitoramento/relatorio.txt
```

Se `sudo -l -U analista01` revelar privilégio administrativo indevido, revogar a associação ao grupo `sudo` (`sudo gpasswd -d analista01 sudo`).

**Validação**

```bash
ls -ld /opt/lab_monitoramento
ls -l /opt/lab_monitoramento/relatorio.txt
```

Retestar as operações de escrita, criação, renomeação e exclusão como `analista01` para confirmar que estão negadas.

**Aprendizado**

Restringir a escrita no arquivo não é suficiente para impedir sua exclusão quando o usuário possui as permissões necessárias no diretório.

### 10.4. Alteração de grupos não reconhecida na sessão

**Possível causa**

A sessão do usuário foi iniciada antes da alteração dos grupos suplementares.

**Orientação**

Encerrar a sessão existente e realizar uma nova autenticação.

```bash
exit
su - analista01
id
```

**Aprendizado**

Sessões existentes podem manter as associações de grupos anteriores até que uma nova sessão seja iniciada.

## 11. Critérios de validação técnica

| Requisito | Resultado esperado |
|---|---|
| Diretório criado | `/opt/lab_monitoramento` existente |
| Arquivo criado | `/opt/lab_monitoramento/relatorio.txt` existente |
| Proprietário e grupo | `lab_user:monitoramento` aplicados em ambos os recursos |
| Permissão do diretório | `750` (`drwxr-x---`) aplicada |
| Permissão do arquivo | `640` (`-rw-r-----`) aplicada |
| Testes de acesso | Leitura permitida; escrita, criação, renomeação e exclusão negadas para `analista01` |

## 12. Conhecimentos relacionados

- Permissões numéricas.
- Permissões simbólicas.
- Proprietários de arquivos.
- Grupos proprietários.
- Administração de diretórios.
- Controle de acesso.
- Validação de permissões.
- Princípio do menor privilégio.
- Troubleshooting de acessos.
- Diferenciação entre permissões de arquivos e diretórios.

## 13. Aprendizados técnicos

O cenário contribui para a compreensão da relação entre identidade, propriedade e permissões em sistemas Linux.

A configuração adequada desses elementos permite disponibilizar informações para determinados grupos sem conceder privilégios desnecessários.

### 13.1. Evolução do conhecimento

| Conhecimento | Aprendizado |
|---|---|
| Proprietários | Identificação e configuração dos responsáveis pelos recursos |
| Grupos | Organização de acessos compartilhados |
| Permissões numéricas | Interpretação das configurações `750` e `640` |
| Permissões simbólicas | Interpretação de leitura, escrita e execução |
| Diretórios | Compreensão da relação entre travessia e acesso |
| Arquivos | Diferenciação entre leitura e alteração de conteúdo |
| Segurança | Aplicação do princípio do menor privilégio |
| Troubleshooting | Investigação de configurações incorretas |
| Validação | Teste de operações utilizando contas não privilegiadas |

### 13.2. Aplicação em ambientes corporativos

Os conhecimentos trabalhados neste cenário podem ser aplicados em atividades como:

- Compartilhamento controlado de relatórios.
- Organização de diretórios por equipes.
- Restrição de acesso a informações operacionais.
- Administração de arquivos de aplicações.
- Investigação de incidentes relacionados a permissões.
- Revisão de acessos.
- Proteção de informações contra alterações indevidas.
- Padronização de ambientes Linux.

### 13.3. Boas práticas

- Aplicar o princípio do menor privilégio.
- Utilizar grupos para organizar acessos.
- Evitar permissões excessivas.
- Evitar a utilização indiscriminada de `chmod 777`.
- Validar proprietários e grupos antes de alterar permissões.
- Realizar testes utilizando a identidade do usuário afetado.
- Documentar as alterações realizadas.
- Considerar os impactos sobre aplicações e serviços.

## 14. Observação documental

Este chamado foi reconstruído com base nos conteúdos estudados durante a Aula 02.

O ambiente `lab_monitoramento` e o arquivo `relatorio.txt` constam no histórico geral do laboratório.

A associação desse cenário ao Chamado 004 é provisória.

Os comandos, fluxogramas, procedimentos complementares e resultados apresentados possuem finalidade educacional.

Os resultados esperados não representam evidências recuperadas do chamado original.

Todos os cenários são desenvolvidos em ambiente de laboratório.

---

## 15. Navegação

- [Página inicial](../index.md)
- [Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)
- [Catálogo de chamados](README.md)
- [Chamado anterior — 003](chamado-003.md)
- [Próximo chamado — 005](chamado-005.md)
