# Chamado 005 — Revogação de acessos de usuário

## 1. Identificação

- Servidor: LAB-LINUX-01.
- Categoria: Administração de acessos.
- Tipo: Desprovisionamento de usuário.
- Status documental: Reconstruído.

## 2. Vínculo com a aula

[Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)

**Módulos relacionados:**

- Módulo 05 — Revogação de acessos.

## 3. Cenário reconstruído

Revogar os acessos do usuário `analista01` ao servidor Linux, preservando seus arquivos para possíveis auditorias e continuidade das atividades operacionais.

O cenário busca reproduzir um processo corporativo de desligamento de colaboradores, considerando a necessidade de impedir acessos não autorizados, preservar informações e validar a efetividade das medidas aplicadas.

## 4. Requisitos

- Bloquear a senha do usuário.
- Expirar a conta.
- Remover o grupo suplementar `monitoramento`.
- Validar o bloqueio da senha.
- Validar a expiração da conta.
- Validar a remoção do grupo.
- Verificar sessões registradas.
- Verificar processos ativos.
- Testar a autenticação.
- Preservar o diretório pessoal.
- Documentar os procedimentos de revogação.

## 5. Levantamento inicial

Antes de realizar alterações, consultar as informações da conta e identificar possíveis acessos em utilização.

### 5.1. Identidade e grupos

```bash
id analista01
groups analista01
```

### 5.2. Estado da senha e da conta

```bash
sudo passwd -S analista01
sudo chage -l analista01
```

### 5.3. Sessões e processos

```bash
who
pgrep -a -u analista01
```

### 5.4. Finalidade dos comandos

| Comando | Finalidade |
|---|---|
| `id` | Consultar UID, GID e grupos |
| `groups` | Consultar os grupos atribuídos |
| `passwd -S` | Consultar o estado da senha |
| `chage -l` | Consultar informações de expiração |
| `who` | Consultar sessões registradas |
| `pgrep -a -u` | Identificar processos pelo UID efetivo do usuário |
| `passwd -l` | Bloquear a senha |
| `usermod --expiredate` | Definir a data de expiração da conta |
| `gpasswd -d` | Remover um usuário de um grupo suplementar |
| `su -` | Iniciar uma sessão como outro usuário |
| `ls -ld` | Consultar propriedades de um diretório |

### 5.5. Fluxo de revogação de acessos

```mermaid
flowchart TD
    A["Solicitação de revogação"] --> B["Identificar usuário e acessos"]
    B --> C["Bloquear senha"]
    C --> D["Expirar conta"]
    D --> E["Remover grupos de acesso"]
    E --> F["Verificar sessões e processos"]
    F --> G["Validar autenticação"]
    G --> H["Preservar dados"]
    H --> I["Documentar procedimento"]
```

O fluxograma representa uma referência educacional para o processo de revogação de acessos em servidores Linux.

## 6. Bloqueio da senha

### 6.1. Procedimento

```bash
sudo passwd -l analista01
```

O comando bloqueia a senha da conta, impedindo sua utilização pelos mecanismos de autenticação que dependem dessa senha.

### 6.2. Validação

```bash
sudo passwd -S analista01
```

### 6.3. Estados possíveis

| Estado | Significado |
|---|---|
| P | Senha utilizável |
| L | Senha bloqueada |
| NP | Sem senha |

**Resultado esperado:** estado `L`.

### 6.4. Limitações do bloqueio

O bloqueio da senha não desabilita necessariamente todos os mecanismos de autenticação associados à conta.

Outras formas de acesso, como chaves SSH, devem ser consideradas durante o processo de revogação.

## 7. Expiração da conta

### 7.1. Procedimento

```bash
sudo usermod --expiredate 1 analista01
```

O comando define uma data de expiração anterior à data atual, tornando a conta expirada.

### 7.2. Validação

```bash
sudo chage -l analista01
```

**Resultado esperado:** conta expirada em 02/01/1970.

### 7.3. Diferença entre bloqueio e expiração

| Procedimento | Finalidade |
|---|---|
| Bloqueio da senha | Impedir a utilização da senha da conta |
| Expiração da conta | Restringir novos acessos por mecanismos que verificam a validade da conta |
| Remoção de grupos | Revogar associações utilizadas no controle de acesso |
| Encerramento de sessões | Interromper sessões anteriormente estabelecidas |

O bloqueio da senha e a expiração da conta são procedimentos distintos e complementares.

Nenhum desses procedimentos garante, isoladamente, o encerramento de sessões ou processos existentes.

## 8. Revogação de grupos

### 8.1. Procedimento

```bash
sudo gpasswd -d analista01 monitoramento
```

O comando remove o usuário do grupo suplementar `monitoramento`, preservando as demais associações.

### 8.2. Validação

```bash
groups analista01
id analista01
getent group monitoramento
```

**Resultado esperado:** ausência do grupo `monitoramento` entre os grupos atribuídos ao usuário.

### 8.3. Considerações sobre sessões existentes

A remoção de um grupo não atualiza automaticamente as credenciais de processos e sessões anteriormente iniciados.

Por esse motivo, a revogação de grupos deve ser acompanhada da verificação de sessões e processos ativos.

## 9. Verificação de sessões

### 9.1. Consulta geral

```bash
who
```

### 9.2. Consulta direcionada

```bash
who | grep -w analista01
```

A ausência de resultados indica que não foram encontradas sessões correspondentes nos registros consultados.

Essa verificação não garante a inexistência de todos os tipos de sessão ou conexão.

### 9.3. Cuidados operacionais

Caso sejam identificadas sessões relacionadas ao usuário:

- Identificar a origem da sessão.
- Verificar sua finalidade.
- Avaliar possíveis impactos operacionais.
- Encerrar a sessão conforme os procedimentos autorizados.
- Validar novamente os registros disponíveis.

## 10. Verificação de processos

### 10.1. Consulta

```bash
pgrep -a -u analista01
```

O comando permite consultar processos associados ao UID efetivo do usuário.

### 10.2. Consulta complementar

```bash
ps -u analista01 -o pid,user,stat,cmd
```

| Campo | Significado |
|---|---|
| PID | Identificador do processo |
| USER | Usuário efetivo associado ao processo |
| STAT | Estado do processo |
| CMD | Comando relacionado ao processo |

### 10.3. Cuidados operacionais

Caso sejam encontrados processos, avaliar sua finalidade e impacto antes de qualquer encerramento.

Em ambientes corporativos, processos podem estar associados a:

- Aplicações.
- Serviços.
- Rotinas automatizadas.
- Processamentos em andamento.
- Integrações entre sistemas.

Não finalizar processos indiscriminadamente.

## 11. Validação de autenticação

### 11.1. Procedimento

Executar a partir de um usuário não privilegiado:

```bash
su - analista01
```

### 11.2. Resultado esperado

A autenticação deve ser negada.

Exemplo ilustrativo de mensagem:

```text
su: Authentication failure
```

A mensagem apresentada pode variar conforme a configuração do sistema e o mecanismo de autenticação utilizado.

### 11.3. Limitações da validação

O teste de autenticação via `su` não comprova isoladamente a revogação de todos os mecanismos de acesso.

Também devem ser considerados, quando aplicáveis:

- Autenticação SSH.
- Chaves públicas autorizadas.
- Autenticação centralizada.
- Credenciais de aplicações.
- Sessões anteriormente estabelecidas.

## 12. Preservação de dados

### 12.1. Validação do diretório pessoal

```bash
ls -ld /home/analista01
```

Caso seja necessário consultar o conteúdo com autorização administrativa:

```bash
sudo ls -la /home/analista01
```

### 12.2. Resultado esperado

O diretório pessoal deve permanecer existente, permitindo a preservação dos dados conforme as políticas de segurança e retenção aplicáveis.

A preservação dos arquivos não significa que o usuário desligado deve continuar possuindo acesso ao ambiente.

### 12.3. Diferença entre desativação e exclusão

| Procedimento | Impacto |
|---|---|
| `passwd -l` | Bloqueia a senha |
| `usermod --expiredate` | Define a expiração da conta |
| `userdel` | Solicita a remoção da conta |
| `userdel -r` | Solicita a remoção da conta, do diretório pessoal e do spool de e-mail |

### 12.4. Procedimento não autorizado neste cenário

Não executar:

```bash
sudo userdel -r analista01
```

A exclusão definitiva da conta e de seus arquivos não faz parte dos requisitos deste chamado.

A remoção de dados deve ocorrer somente mediante autorização e conforme as políticas de retenção da organização.

## 13. Troubleshooting

### 13.1. Senha bloqueada, mas conta não expirada

**Sintoma**

A senha apresenta estado bloqueado, porém a conta permanece sem uma data de expiração efetiva.

**Diagnóstico**

```bash
sudo passwd -S analista01
sudo chage -l analista01
```

**Procedimento corretivo de referência**

```bash
sudo usermod --expiredate 1 analista01
```

**Validação**

```bash
sudo chage -l analista01
```

**Aprendizado**

O bloqueio da senha não equivale à expiração da conta.

### 13.2. Usuário permanece associado ao grupo de acesso

**Sintoma**

O grupo `monitoramento` continua presente entre os grupos atribuídos ao usuário.

**Diagnóstico**

```bash
id analista01
groups analista01
getent group monitoramento
```

**Procedimento corretivo de referência**

```bash
sudo gpasswd -d analista01 monitoramento
```

**Validação**

```bash
groups analista01
```

**Aprendizado**

A revogação deve contemplar as associações utilizadas para conceder acesso aos recursos do sistema.

### 13.3. Sessões ou processos permanecem ativos

**Sintoma**

Mesmo após o bloqueio e a expiração da conta, são identificadas sessões ou processos relacionados ao usuário.

**Diagnóstico**

```bash
who | grep -w analista01
pgrep -a -u analista01
ps -u analista01 -o pid,user,stat,cmd
```

**Procedimento corretivo de referência**

Após identificar os `PID`s e confirmar que o encerramento é autorizado e não impacta rotinas ou serviços críticos:

```bash
# 1. Priorizar encerramento gracioso (SIGTERM - sinal 15) em cada PID identificado
sudo kill <PID>

# 2. Revalidar se ainda existem processos ativos do usuário
pgrep -a -u analista01
who | grep -w analista01

# 3. Somente se o processo não responder ao SIGTERM (ou para encerrar todos os processos restantes do usuário após confirmação), recorrer a:
sudo kill -9 <PID>
# ou, em lote após conferir pgrep -a -u analista01:
sudo pkill -u analista01
```

**Validação**

```bash
who | grep -w analista01
pgrep -a -u analista01
```

**Aprendizado**

A alteração do estado da conta não encerra automaticamente atividades anteriormente iniciadas. O encerramento de sessões e processos remanescentes deve priorizar `SIGTERM` (`kill`) antes de `SIGKILL` (`kill -9`), sempre após avaliar o impacto operacional.

### 13.4. Falha na consulta do diretório pessoal

**Sintoma**

Uma conta sem as permissões necessárias recebe uma mensagem de acesso negado ao tentar consultar os arquivos do usuário.

**Diagnóstico**

```bash
ls -ld /home/analista01
```

**Consulta administrativa autorizada**

```bash
sudo ls -la /home/analista01
```

**Aprendizado**

Uma mensagem de acesso negado não significa necessariamente que o diretório foi removido.

É necessário diferenciar ausência do recurso de ausência de permissões.

## 14. Cuidados adicionais

Em ambientes corporativos, a revogação de acessos deve considerar todos os mecanismos de autenticação e autorização associados ao usuário.

Verificar, quando aplicável:

- Chaves SSH.
- Sessões existentes.
- Processos ativos.
- Credenciais externas.
- Grupos adicionais.
- Privilégios administrativos.
- Integrações com aplicações.
- Contas em serviços externos.
- Tokens e credenciais de API.
- Rotinas automatizadas.
- Políticas de retenção de dados.
- Sistemas de autenticação centralizada.

### 14.1. Abrangência da revogação

```mermaid
flowchart LR
    A["Revogação de acessos"] --> B["Identidade"]
    A --> C["Autorizações"]
    A --> D["Sessões e processos"]
    A --> E["Credenciais externas"]
    A --> F["Preservação de dados"]

    B --> G["Bloqueio e expiração"]
    C --> H["Grupos e privilégios"]
    D --> I["Verificação e tratamento"]
    E --> J["Chaves e tokens"]
    F --> K["Retenção e auditoria"]
```

O processo de desligamento não deve ser limitado ao bloqueio da senha do usuário.

## 15. Critérios de validação técnica

| Verificação | Resultado esperado |
|---|---|
| Identidade do usuário | Confirmada |
| Senha | Bloqueada |
| Conta | Expirada |
| Grupo monitoramento | Removido |
| Demais grupos | Revisados |
| Sessões registradas | Verificadas |
| Processos | Verificados |
| Autenticação via su | Negada |
| Diretório pessoal | Preservado |
| Credenciais adicionais | Verificadas, quando aplicável |
| Procedimentos | Documentados |

O checklist representa as verificações necessárias para o processo de revogação e não constitui uma confirmação de que todas foram executadas no chamado original.

## 16. Informações recuperadas

O histórico geral da Aula 02 registra atividades de bloqueio e expiração da conta `analista01`.

Também registra uma tentativa de autenticação via `su` sem sucesso após o bloqueio.

| Informação | Registro recuperado |
|---|---|
| Usuário | analista01 |
| Bloqueio da senha | Registrado |
| Expiração da conta | Registrada |
| Tentativa de autenticação via su | Sem sucesso |
| Transcrição integral do chamado | Não recuperada |

As demais verificações apresentadas neste documento constituem procedimentos técnicos de referência.

## 17. Conhecimentos relacionados

- Gestão do ciclo de vida de usuários.
- Administração de identidades.
- Revogação de acessos.
- Bloqueio de senhas.
- Expiração de contas.
- Remoção de grupos.
- Validação de autenticação.
- Consulta de sessões e processos.
- Preservação de dados.
- Segurança de infraestrutura.
- Princípio do menor privilégio.
- Boas práticas de offboarding.

## 18. Aprendizados técnicos

O cenário contribui para a compreensão do processo de revogação de acessos em servidores Linux, considerando a necessidade de restringir novas autenticações, remover autorizações e preservar informações.

A revogação deve ser tratada como um conjunto de procedimentos complementares, e não como uma operação isolada.

### 18.1. Evolução do conhecimento

| Conhecimento | Aprendizado |
|---|---|
| Bloqueio de senha | Compreensão das restrições aplicadas à autenticação por senha |
| Expiração de conta | Diferenciação entre bloqueio de senha e validade da conta |
| Grupos | Revogação de autorizações suplementares |
| Sessões | Identificação de acessos anteriormente estabelecidos |
| Processos | Investigação de atividades associadas ao usuário |
| Autenticação | Validação das restrições aplicadas |
| Preservação de dados | Diferenciação entre desativação e exclusão |
| Segurança | Compreensão dos limites de cada mecanismo de revogação |
| Troubleshooting | Investigação de inconsistências no desligamento |
| Auditoria | Importância do registro das alterações realizadas |

### 18.2. Aplicação em ambientes corporativos

Os conhecimentos trabalhados neste cenário podem ser aplicados em atividades como:

- Desligamento de colaboradores.
- Encerramento de contratos de terceiros.
- Revogação de acessos temporários.
- Revisão periódica de permissões.
- Investigação de acessos indevidos.
- Administração de identidades.
- Atendimento a solicitações de auditoria.
- Preservação de informações corporativas.
- Padronização de processos de offboarding.

### 18.3. Boas práticas

- Confirmar a identidade do usuário antes de realizar alterações.
- Validar a autorização para revogação.
- Identificar os mecanismos de acesso existentes.
- Aplicar medidas complementares de bloqueio.
- Verificar sessões e processos ativos.
- Preservar informações conforme as políticas organizacionais.
- Evitar exclusões irreversíveis sem autorização.
- Validar os resultados após cada alteração.
- Documentar os procedimentos realizados.
- Considerar integrações e dependências externas.

## 19. Observação documental

Este chamado foi reconstruído retrospectivamente com base nos conteúdos estudados durante a Aula 02.

A associação desse cenário ao Chamado 005 é provisória.

Os comandos, fluxogramas, procedimentos complementares e resultados esperados possuem finalidade educacional e não representam uma transcrição literal das atividades executadas.

As informações recuperadas foram diferenciadas dos procedimentos técnicos de referência.

Não foram inseridas evidências de terminal sem comprovação.

Todos os cenários são desenvolvidos em ambiente de laboratório.

---

## 20. Navegação

- [Página inicial](../index.md)
- [Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)
- [Catálogo de chamados](README.md)
- [Chamado anterior — 004](chamado-004.md)
- [Próximo chamado — 006](chamado-006.md)
