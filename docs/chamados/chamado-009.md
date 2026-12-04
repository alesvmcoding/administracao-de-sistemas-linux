# Chamado 009 — Diagnóstico de falha no serviço SSH após manutenção de configuração

## 1. Identificação

- Servidor: `LAB-LINUX-01`.
- Categoria: Administração Linux — Serviços e Systemd.
- Tipo: Simulação de incidente e troubleshooting (avaliação prática do Módulo 02 — nota `8,0/10`).
- Status documental: Parcialmente recuperado.

## 2. Vínculo com a aula

[Aula 04 — Processos, serviços e pacotes](../aulas/aula-04-processos-servicos-pacotes.md)

**Módulos relacionados:**

- Módulo 02 — Systemd, serviços e daemons.

## 3. Cenário

Após uma manutenção de configuração em um servidor Linux (`LAB-LINUX-01`), o serviço `ssh.service` apresentou falha e deixou de aceitar conexões remotas, comprometendo o acesso administrativo via SSH.

O atendimento simulado tem como foco aplicar um método seguro e estruturado de investigação no `systemd`: inspecionar o estado atual da unidade e consultar os logs detalhados no `journalctl` **antes** de executar `sudo systemctl restart ssh` às cegas, identificar e corrigir a causa da falha, escolher adequadamente entre `reload` e `restart`, e validar tanto a execução ativa quanto a inicialização automática no boot.

## 4. Requisitos

- Inspecionar o estado detalhado da unidade `ssh.service` com `systemctl`.
- Consultar os logs completos da unidade via `journalctl` antes de qualquer tentativa de reinicialização.
- Identificar a causa da falha registrada após a manutenção de configuração (sem repetir `restart` às cegas).
- Aplicar a correção necessária e decidir conscientemente entre `reload` e `restart`.
- Validar após a normalização se o serviço está ativo (`is-active`) e habilitado para iniciar automaticamente no boot (`is-enabled`).
- Documentar o fluxo técnico para referência rápida em incidentes semelhantes de suporte e infraestrutura.

## 5. Procedimento técnico de referência

### 5.1. Inspeção inicial do estado do serviço

Antes de realizar qualquer alteração, verificar o estado atual da unidade e confirmar se ela está em falha:

```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-failed ssh
systemctl is-enabled ssh
```

O que observar nesta etapa:

- Linha `Loaded`: confirma o caminho da unit (`ssh.service`) e se a inicialização no boot está `enabled` ou `disabled`.
- Linha `Active`: indica se o serviço está `active (running)`, `inactive (dead)` ou `failed`.
- `Main PID` e código de saída: indicam se o daemon `sshd` encerrou com erro de configuração ao tentar subir.

### 5.2. Coleta e análise de logs detalhados antes de reiniciar

O `systemctl status` exibe apenas um recorte resumido das últimas mensagens. Para enxergar o motivo real da falha antes de agir, consultar o `journalctl` filtrado pela unidade `ssh`:

```bash
journalctl -xeu ssh --no-pager
```

Para inspecionar a linha do tempo recente do serviço (como eventos de parada, boot e autenticações anteriores):

```bash
journalctl -u ssh -n 15 --no-pager
```

!!! danger "Por que ler o log antes de reiniciar"
    Executar `sudo systemctl restart ssh` imediatamente após uma falha de configuração apenas repete o erro de inicialização, polui o log e pode derrubar sessões remanescentes sem resolver a causa raiz. O `journalctl -xeu ssh --no-pager` aponta diretamente a linha ou diretiva rejeitada pelo daemon.

### 5.3. Correção da configuração, validação da sintaxe e escolha entre `reload` e `restart`

Após identificar no log qual arquivo e linha causaram o erro (por exemplo, `/etc/ssh/sshd_config`), localizar o trecho afetado, corrigir a diretiva e validar a sintaxe do OpenSSH antes de aplicar a mudança ao serviço *(procedimento técnico de referência complementar)*:

```bash
# 1. Localizar a linha indicada no log de erro
cat -n /etc/ssh/sshd_config

# 2. Editar o arquivo de configuração para corrigir a diretiva inválida (Ctrl+O para salvar, Ctrl+X para sair)
sudo nano /etc/ssh/sshd_config

# 3. Validar a sintaxe do OpenSSH antes de recarregar ou reiniciar (sem saída indica sintaxe válida)
sudo sshd -t
```

Com a configuração validada, escolher a ação apropriada no `systemd`:

| Situação do serviço | Comando indicado | Motivo técnico |
|---|---|---|
| Serviço ativo (`active`) sofrendo ajuste de configuração compatível | `sudo systemctl reload ssh` | Recarrega a configuração sem encerrar o processo principal nem derrubar sessões ativas |
| Serviço parado ou em estado de falha (`failed` / `inactive`) após correção | `sudo systemctl restart ssh` | Sobe uma nova instância limpa do daemon `sshd` com a configuração corrigida |

### 5.4. Recuperação e validação pós-intervenção

Após corrigir a causa identificada nos logs e restabelecer o serviço:

```bash
sudo systemctl restart ssh
systemctl is-active ssh
systemctl is-enabled ssh
systemctl status ssh
```

Como validação complementar de camada de rede no servidor, pode-se confirmar a porta TCP `22` em escuta:

```bash
sudo ss -tlnp
```

### 5.5. Finalidade dos comandos

| Comando | Finalidade |
|---|---|
| `systemctl status ssh` | Consultar estado detalhado da unidade, `Main PID`, habilitação e resumo de logs |
| `systemctl is-active ssh` | Confirmar objetivamente se o serviço está ativo (`active`) |
| `systemctl is-enabled ssh` | Confirmar se o serviço iniciará automaticamente no próximo boot (`enabled`) |
| `systemctl is-failed ssh` | Verificar se a unidade permanece marcada em estado de falha (`failed`) |
| `journalctl -xeu ssh --no-pager` | Ler os logs detalhados da unidade com mensagens explicativas sem paginação |
| `journalctl -u ssh -n 15 --no-pager` | Consultar os 15 registros mais recentes da unidade `ssh` |
| `cat -n /etc/ssh/sshd_config` | Inspecionar o arquivo de configuração numerando linhas para localizar o erro apontado no log |
| `sudo nano /etc/ssh/sshd_config` | Editar o arquivo de configuração no terminal para corrigir a diretiva inválida *(referência complementar)* |
| `sudo sshd -t` | Validar a sintaxe da configuração do OpenSSH antes de recarregar ou reiniciar *(referência complementar)* |
| `sudo systemctl reload ssh` | Recarregar configurações de um serviço ativo sem interromper o processo |
| `sudo systemctl restart ssh` | Reiniciar completamente o serviço após correção de falha |
| `sudo ss -tlnp` | Confirmar que o daemon `sshd` voltou a escutar na porta TCP `22` |

### 5.6. Fluxo do atendimento

```mermaid
flowchart TD
    A["Incidente: falha no ssh.service após manutenção"] --> B["Consultar estado: systemctl status ssh"]
    B --> C["Ler logs completos: journalctl -xeu ssh --no-pager"]
    C --> D["Identificar causa no log antes de reiniciar"]
    D --> E["Corrigir configuração e validar sintaxe"]
    E --> F{"Serviço ativo suportando recarga?"}
    F -->|Sim| G["Executar sudo systemctl reload ssh"]
    F -->|Não| H["Executar sudo systemctl restart ssh"]
    G --> I["Validar is-active, is-enabled e status"]
    H --> I
    I --> J{"Serviço active e enabled?"}
    J -->|Sim| K["Confirmar acesso e documentar chamado"]
    J -->|Não| C
```

## 6. Validação

Após a correção e o restabelecimento do serviço, os comandos abaixo confirmam a normalização operacional:

```bash
systemctl is-active ssh
systemctl is-enabled ssh
systemctl is-failed ssh
systemctl status ssh
```

Resultados esperados para encerramento seguro:

- `systemctl is-active ssh` retorna `active`.
- `systemctl is-enabled ssh` retorna `enabled` (garantindo persistência após reinicialização do servidor).
- `systemctl is-failed ssh` não retorna `failed` (retorna `active`).
- `systemctl status ssh` apresenta `Active: active (running)` com `Main PID` válido e sem novos erros nos registros recentes.

## 7. Informações recuperadas

Os registros abaixo correspondem às informações reais validadas no encerramento do Módulo 02 no `LAB-LINUX-01`:

| Informação | Registro observado |
|---|---|
| Ambiente de laboratório | `LAB-LINUX-01` (Ubuntu Server, usuário `lab_user`) |
| Contexto avaliativo | Avaliação do Módulo 02 (Systemd, serviços e daemons) — nota `8,0/10` |
| Serviço avaliado | `ssh.service` (OpenSSH) |
| Execução real de `journalctl -u ssh -n 15 --no-pager` | Evidenciou encerramento gracioso do daemon com sinal `15` (`SIGTERM`), marcador de boot do sistema e autenticação de `lab_user` a partir de `10.0.2.2` |
| Lição operacional validada | Inspecionar `systemctl status ssh` e `journalctl -xeu ssh --no-pager` antes de executar `sudo systemctl restart ssh`; validar `is-active` e `is-enabled`; diferenciar `reload` de `restart` |

## 8. Troubleshooting

### 8.1. Reinicialização às cegas repetindo a falha

**Sintoma**

Executar `sudo systemctl restart ssh` retorna erro imediato informando que o job falhou (`Job for ssh.service failed`) e orienta a consultar `systemctl status` e `journalctl -xeu`.

**Diagnóstico**

```bash
systemctl status ssh
journalctl -xeu ssh --no-pager
```

**Solução / Orientação técnica**

Interromper tentativas repetidas de `restart`, localizar no log a diretiva ou linha rejeitada na configuração do serviço, corrigir o arquivo e validar antes de iniciar novamente.

**Aprendizado**

O `systemd` informa explicitamente onde procurar a causa raiz. Ler o log economiza tempo de atendimento e evita agravar o incidente.

### 8.2. Serviço ativo no momento, mas desabilitado no boot

**Sintoma**

O acesso SSH volta a funcionar imediatamente após `sudo systemctl restart ssh`, mas deixa de responder novamente após uma reinicialização do servidor.

**Diagnóstico**

```bash
systemctl is-active ssh
systemctl is-enabled ssh
```

**Solução / Orientação técnica**

Caso `is-enabled` retorne `disabled`, habilitar a inicialização automática:

```bash
sudo systemctl enable ssh
systemctl is-enabled ssh
```

**Aprendizado**

Execução atual (`start`/`restart`) e inicialização automática no boot (`enable`/`disable`) são independentes. Todo fechamento de incidente em serviço crítico exige validar ambos os estados.

### 8.3. Uso de `restart` quando `reload` era suficiente

**Sintoma**

Interrupção desnecessária de serviço ativo durante aplicação de um ajuste de configuração suportado por recarga.

**Diagnóstico**

Avaliar se a unidade já está `active` e se a alteração pode ser aplicada com `reload`:

```bash
systemctl is-active ssh
```

**Solução / Orientação técnica**

Em serviços ativos em produção que suportam recarga, preferir `sudo systemctl reload ssh` após validar a sintaxe da configuração, reservando `restart` para falhas, paradas ou alterações que exijam reinício completo do daemon.

**Aprendizado**

Escolher `reload` em vez de `restart` reduz o impacto sobre usuários e conexões em andamento durante janelas de manutenção.

## 9. Critérios de validação técnica

| Requisito | Resultado esperado |
|---|---|
| Inspeção prévia | Estado verificado com `systemctl status ssh` antes de qualquer ação corretiva |
| Diagnóstico em logs | Causa investigada com `journalctl -xeu ssh --no-pager` antes de reiniciar |
| Critério de intervenção | Distinção correta entre `reload` (serviço ativo) e `restart` (serviço em falha/parado) |
| Disponibilidade imediata | `systemctl is-active ssh` retorna `active` |
| Persistência no boot | `systemctl is-enabled ssh` retorna `enabled` |
| Ausência de falha residual | `systemctl is-failed ssh` sem indicação de `failed` |

## 10. Conhecimentos relacionados

- Arquitetura do `systemd` (`PID 1`).
- Diferença entre `daemon` (processo em execução) e `unit` (definição controlada pelo `systemd`).
- Inspeção de serviços com `systemctl status`, `is-active`, `is-enabled` e `is-failed`.
- Consulta de logs por unidade com `journalctl -u` e `journalctl -xeu --no-pager`.
- Diferença entre controle de execução atual (`start`, `stop`, `reload`, `restart`) e inicialização no boot (`enable`, `disable`).
- Sinais de encerramento gracioso (`SIGTERM` / sinal `15`) registrados no journal.
- Boas práticas de resposta a incidentes em serviços críticos de acesso remoto.

## 11. Aprendizados técnicos

### 11.1. Evolução do conhecimento

| Conhecimento | Aprendizado |
|---|---|
| Diagnóstico antes da ação | Consultar `systemctl status` e `journalctl -xeu` antes de executar `restart` |
| `daemon` vs. `unit` | Compreender que `sshd` é o processo em segundo plano e `ssh.service` é a unidade que o gerencia |
| `reload` vs. `restart` | Priorizar `reload` em serviços ativos quando aplicável para minimizar impacto |
| Validação completa | Confirmar tanto `is-active` quanto `is-enabled` após recuperar um serviço crítico |
| Leitura do journal | Interpretar sinais (`SIGTERM`/15), marcadores de boot e eventos de autenticação de `lab_user` |

### 11.2. Aplicação em ambientes corporativos

- Resposta rápida e segura a indisponibilidades de serviços críticos (SSH, servidores web, bancos de dados e agentes de monitoramento) após janelas de mudança.
- Prevenção de bloqueio de acesso administrativo remoto (*lockout*) durante manutenções no OpenSSH.
- Padronização de checklists de pós-mudança exigindo validação de estado ativo, logs limpos e habilitação no boot.

### 11.3. Boas práticas

- Nunca reiniciar um serviço em falha repetidamente sem ler primeiro o `journalctl -xeu <unidade> --no-pager`.
- Ao alterar configurações do OpenSSH remotamente, manter uma sessão SSH aberta enquanto valida a sintaxe e testa uma nova conexão em paralelo.
- Utilizar `--no-pager` ao consultar logs para diagnóstico rápido ou coleta de evidências sem truncamento.
- Confirmar sempre `is-active` e `is-enabled` antes de encerrar o chamado.

## 12. Observação documental

Este chamado foi registrado como **Parcialmente recuperado** com base na simulação prática executada na avaliação do Módulo 02 da Aula 04 no laboratório `LAB-LINUX-01` (nota `8,0/10`) e nas observações reais obtidas com `journalctl -u ssh -n 15 --no-pager` (sinal `15`/`SIGTERM`, marcador de boot e autenticação de `lab_user` via `10.0.2.2`).

As saídas brutas integrais de terminal não foram arquivadas textualmente; portanto, nenhum log foi fabricado ou simulado como saída real. Os blocos de comandos e o fluxo apresentados constituem procedimentos técnicos de referência alinhados integralmente ao cenário validado.

---

## 13. Navegação

- [Página inicial](../index.md)
- [Aula 04 — Processos, serviços e pacotes](../aulas/aula-04-processos-servicos-pacotes.md)
- [Catálogo de chamados](README.md)
- [Chamado anterior — 008](chamado-008.md)
- [Catálogo de comandos](../comandos/catalogo-de-comandos.md)
- [Base de troubleshooting](../troubleshooting/README.md)
