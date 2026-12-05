# Chamado 006 — Provisionamento de ambiente de suporte

## 1. Identificação

- Servidor: LAB-LINUX-01.
- Categoria: Administração Linux.
- Tipo: Laboratório prático de consolidação.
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

Consolidar os conhecimentos adquiridos durante a Aula 02 por meio de um cenário integrado de administração de usuários, grupos e permissões em servidores Linux.

O laboratório simula o ciclo de vida de acesso de um colaborador da equipe de suporte, contemplando o provisionamento da conta (`suporte01`) e do grupo (`equipe_suporte`), a configuração de proprietários e permissões no diretório `/opt/lab_suporte`, a validação dos acessos ao arquivo `status_servidor.txt` e sua posterior revogação com preservação de dados.

## 4. Requisitos

- Provisionar o usuário `suporte01` e o grupo `equipe_suporte`.
- Disponibilizar o diretório `/opt/lab_suporte` e o arquivo `status_servidor.txt` sob propriedade administrativa de `lab_user` e grupo `equipe_suporte`.
- Usar `sudo` somente quando necessário e validar acessos com a conta `suporte01`.
- Diagnosticar e corrigir inconsistências de grupo proprietário e caminhos relativos durante os testes.
- Executar a revogação de acessos ao final do ciclo, preservando o diretório pessoal.

## 5. Procedimento técnico de referência

### 5.1. Provisionamento de usuário e grupo

```bash
sudo adduser suporte01
sudo groupadd equipe_suporte
sudo usermod -aG equipe_suporte suporte01
```

### 5.2. Configuração do ambiente compartilhado

```bash
sudo mkdir -p /opt/lab_suporte
sudo touch /opt/lab_suporte/status_servidor.txt
sudo chown lab_user:equipe_suporte /opt/lab_suporte
sudo chown lab_user:equipe_suporte /opt/lab_suporte/status_servidor.txt
```

### 5.3. Finalidade dos comandos

| Comando | Finalidade |
|---|---|
| `adduser` | Criar a conta `suporte01` |
| `groupadd` | Criar o grupo `equipe_suporte` |
| `usermod -aG` | Associar `suporte01` ao grupo suplementar sem remover grupos existentes |
| `mkdir -p` | Criar o diretório `/opt/lab_suporte` |
| `chown` | Definir proprietário (`lab_user`) e grupo proprietário (`equipe_suporte`) |
| `ls -ld` / `ls -l` | Validar proprietários, grupos e permissões |
| `pwd` | Confirmar o diretório atual antes de testes com arquivos |

### 5.4. Fluxo do ciclo de vida no laboratório

```mermaid
flowchart TD
    A["Provisionar usuário e grupo"] --> B["Configurar diretório e arquivo"]
    B --> C["Validar acesso como suporte01"]
    C --> D{"Acesso conforme esperado?"}
    D -->|Não| E["Investigar grupo proprietário e caminho"]
    E --> C
    D -->|Sim| F["Executar revogação de acessos"]
    F --> G["Preservar dados e documentar"]
```

## 6. Validação

```bash
id suporte01
ls -ld /opt/lab_suporte
ls -l /opt/lab_suporte/status_servidor.txt
```

Após a revogação de acessos no encerramento do ciclo:

```bash
sudo passwd -S suporte01
sudo chage -l suporte01
ls -ld /home/suporte01
```

## 7. Informações recuperadas

Os registros abaixo foram recuperados da documentação consolidada da Aula 02:

| Informação | Registro recuperado |
|---|---|
| Usuário | `suporte01` |
| Grupo | `equipe_suporte` |
| Diretório | `/opt/lab_suporte` |
| Arquivo | `status_servidor.txt` |
| Proprietário administrativo | `lab_user` |
| Ocorrências registradas | Grupo proprietário incorreto no arquivo; uso de caminho relativo durante teste de escrita |
| Transcrição integral do chamado | Não recuperada |

## 8. Troubleshooting

### 8.1. Usuário não consegue ler arquivo

**Sintoma**

Usuário pertencente ao grupo `equipe_suporte` não consegue consultar o arquivo `status_servidor.txt`.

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

A associação do usuário ao grupo correto não é suficiente quando o arquivo possui um grupo proprietário diferente.

### 8.2. Arquivo incorreto durante teste de escrita

**Sintoma**

O teste de escrita não alterou o arquivo esperado.

**Causa**

Utilização de caminho relativo em um diretório diferente do esperado.

**Diagnóstico**

```bash
pwd
ls -la
```

**Orientação técnica**

Usar caminhos absolutos durante testes de validação (ex.: `/opt/lab_suporte/status_servidor.txt`).

**Aprendizado**

Verificar o diretório atual (`pwd`) antes de executar comandos que criam ou modificam arquivos.

## 9. Critérios de validação técnica

| Requisito | Resultado esperado |
|---|---|
| Provisionamento | Usuário `suporte01` e grupo `equipe_suporte` criados e associados |
| Propriedade dos recursos | Diretório e arquivo atribuídos a `lab_user:equipe_suporte` |
| Validação de leitura | Usuário `suporte01` consegue consultar `status_servidor.txt` |
| Troubleshooting | Inconsistência de grupo proprietário corrigida e caminhos validados |
| Revogação | Acessos revogados com preservação do diretório pessoal |

## 10. Conhecimentos relacionados

- Provisionamento de usuários e grupos.
- Configuração de proprietários.
- Administração de permissões.
- Validação de acessos.
- Caminhos absolutos e relativos.
- Troubleshooting de acessos.
- Revogação de acessos e preservação de dados.
- Princípio do menor privilégio.

## 11. Aprendizados técnicos

O cenário reproduz atividades relacionadas à administração de infraestrutura Linux e à gestão de acessos em ambientes corporativos, abrangendo processos de onboarding, offboarding, troubleshooting e segurança.

### 11.1. Evolução do conhecimento

| Conhecimento | Aprendizado |
|---|---|
| Ciclo de vida | Integração entre provisionamento, uso controlado e revogação |
| Grupos e propriedade | Importância de validar tanto os grupos do usuário quanto os do recurso |
| Caminhos | Prevenção de falhas usando caminhos absolutos em testes |
| Auditoria | Preservação dos dados após desligamento |

### 11.2. Aplicação em ambientes corporativos

- Onboarding e offboarding completo de analistas de suporte.
- Padronização de diretórios compartilhados por equipe.
- Investigação de falhas de acesso em ambientes multiusuário.

### 11.3. Boas práticas

- Sempre conferir `pwd` antes de operar com caminhos relativos, preferindo caminhos absolutos em rotinas administrativas.
- Validar identidade (`id`) e propriedades do recurso (`ls -ld`, `ls -l`) em conjunto ao investigar permissões.
- Preservar diretórios pessoais após revogação conforme políticas de retenção.

## 12. Observação documental

Este chamado possui documentação parcialmente recuperada a partir dos registros da Aula 02.

Os comandos de provisionamento e validação que não constavam isoladamente no enunciado foram estruturados como procedimentos técnicos de referência, mantendo fidelidade aos recursos (`suporte01`, `equipe_suporte`, `/opt/lab_suporte/status_servidor.txt`) e aos dois casos de troubleshooting documentados na Aula 02.

Todos os cenários são desenvolvidos em ambiente de laboratório.

---

## 13. Navegação

- [Página inicial](../index.md)
- [Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)
- [Catálogo de chamados](README.md)
- [Chamado anterior — 005](chamado-005.md)
- [Próximo chamado — 007](chamado-007.md)
