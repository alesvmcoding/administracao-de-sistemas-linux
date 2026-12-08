# Chamado 010 — Diagnóstico integrado de incidentes e análise de logs

## 1. Identificação

- Servidor: `LAB-LINUX-01`.
- Categoria: Administração Linux — Logs e Diagnóstico Integrado.
- Tipo: Simulação integrada de incidente (Aulas 01 a 05).
- Data: 08/12/2026.
- Status documental: Documentado com evidências.

## 2. Vínculo com a aula

[Aula 05 — Logs e diagnóstico](../aulas/aula-05-logs-e-diagnostico.md)

**Módulos relacionados:**

- Módulo 01 — Fundamentos de logs.
- Módulo 02 — Consulta de eventos do sistema com `journalctl`.
- Módulo 03 — Diagnóstico integrado de incidentes.

## 3. Cenário

Uma aplicação interna simulada (`app-saipher`) passou a registrar latência elevada e falha ao gravar arquivos temporários no diretório `~/lab_chamado_010/evidencias` no servidor `LAB-LINUX-01`, mantendo também um processo auxiliar em segundo plano na sessão.

Para isolar o treinamento sem modificar arquivos de `/etc` nem reiniciar serviços do sistema, o cenário utilizou uma estrutura própria no diretório pessoal de `lab_user`, mensagens injetadas de forma controlada com `logger -t app-saipher` e um processo de teste `sleep 300`, mantendo todo o atendimento sem `sudo` e com remoção validada ao final.

## 4. Requisitos

- Levantar a linha de base de saúde do servidor (`hostname`, fuso horário, RAM `available`, `df -h /`, `df -i /` e portas TCP em escuta com `ss -tlnp`).
- Investigar os eventos de `app-saipher` no `journalctl` e confirmar seu registro correspondente no `/var/log/syslog`.
- Identificar e corrigir a permissão restritiva (`740`) do diretório `~/lab_chamado_010/evidencias` para o grupo poder atravessar e ler (`750`) mantendo terceiros sem acesso.
- Preservar a evidência original em `~/lab_chamado_010/evidencias/app-saipher-original.log` e gerar relatório filtrado (`relatorios/criticos.txt`) com conferência de linhas (`wc -l`).
- Localizar, encerrar graciosamente (`SIGTERM`) e validar a saída do processo de teste `sleep 300`.
- Redigir parecer técnico estruturado e limpar somente o diretório temporário `~/lab_chamado_010`.

## 5. Procedimento técnico de referência

### 5.1. Preparação isolada do cenário (sem `sudo`)

```bash
mkdir -p ~/lab_chamado_010/evidencias ~/lab_chamado_010/relatorios
chmod 740 ~/lab_chamado_010/evidencias
logger -t app-saipher -p user.info "Servico app-saipher iniciado no worker local"
logger -t app-saipher -p user.warning "Latencia acima de 800ms na gravacao de relatorio"
logger -t app-saipher -p user.err "Falha ao gravar arquivo temporario: permissao negada em evidencias"
sleep 300 &
```

### 5.2. Levantamento de saúde inicial e rede

```bash
hostname; date; timedatectl status | head -n 5
uptime; free -h; df -h /; df -i /
ip -br addr; ss -tlnp
```

### 5.3. Consulta de logs por tag (`-t`) e verificação no `syslog`

```bash
journalctl -b -t app-saipher --no-pager
journalctl -b -t app-saipher -p warning --no-pager
journalctl -b -t app-saipher -p err --no-pager
grep "app-saipher" /var/log/syslog
```

### 5.4. Correção de permissão, preservação de evidências e controle de processo

```bash
ls -ld ~/lab_chamado_010/evidencias/
chmod 750 ~/lab_chamado_010/evidencias/
ls -ld ~/lab_chamado_010/evidencias/

journalctl -b -t app-saipher --no-pager > ~/lab_chamado_010/evidencias/app-saipher-original.log
journalctl -b -t app-saipher -p warning --no-pager > ~/lab_chamado_010/relatorios/criticos.txt
wc -l ~/lab_chamado_010/evidencias/app-saipher-original.log ~/lab_chamado_010/relatorios/criticos.txt

pgrep -a sleep
ps -o pid,ppid,stat,cmd -p <PID>
kill <PID>
pgrep -a sleep
```

### 5.5. Finalidade dos comandos

| Comando | Finalidade |
|---|---|
| `logger -t app-saipher -p ...` | Injetar registros simulados com identificador e severidade controlados no syslog/journal |
| `timedatectl status` | Confirmar o fuso horário ativo do servidor antes de correlacionar logs |
| `df -i /` | Verificar uso de inodes (complementa `df -h /` em erros de gravação) |
| `ss -tlnp` | Listar sockets TCP em escuta para confirmar disponibilidade de portas |
| `journalctl -b -t app-saipher` | Filtrar eventos no boot atual pela tag `SYSLOG_IDENTIFIER` |
| `journalctl -b -t app-saipher -p warning` | Filtrar alertas (`warning`) e erros mais graves (`err`..`emerg`) da tag |
| `chmod 750` | Permitir leitura e travessia (`r-x`) para o grupo proprietário mantendo terceiros bloqueados (`---`) |
| `wc -l` | Conferir a quantidade de linhas preservadas na evidência e extraídas no relatório |
| `kill <PID>` + `pgrep -a` | Enviar `SIGTERM` para encerramento gracioso e confirmar a saída do processo |

### 5.6. Fluxo do atendimento

```mermaid
flowchart TD
    A["Incidente simulado em app-saipher"] --> B["Checar saúde, fuso UTC, blocos, inodes e portas"]
    B --> C["Consultar journalctl -b -t app-saipher e /var/log/syslog"]
    C --> D["Inspecionar ~/lab_chamado_010/evidencias (740)"]
    D --> E["Corrigir permissão para 750 e validar"]
    E --> F["Salvar evidência original e extrair críticos"]
    F --> G["Localizar sleep 300, enviar SIGTERM e validar"]
    G --> H["Remover apenas ~/lab_chamado_010 e registrar parecer"]
```

## 6. Validação

- Linha de base confirmada em UTC (`2026-12-08 21:51:12 UTC`) com RAM, blocos (`9%`) e inodes (`5%`) disponíveis, além das portas `22` e `53` em escuta.
- Permissão do diretório corrigida de `drwxr-----` (`740`) para `drwxr-x---` (`750`).
- Registros da tag `app-saipher` confirmados às `21:48:19 UTC` no `journalctl -b -t app-saipher` e no `/var/log/syslog`.
- Processo `sleep 300` (`PID 4303`) encerrado com `SIGTERM` (`kill 4303`) e validado por saída vazia em `pgrep -a sleep`.
- Diretório temporário `~/lab_chamado_010` removido com `rm -r ~/lab_chamado_010` e validado com `ls -lh ~/lab_chamado_010` retornando inexistência.

## 7. Evidências técnicas

Saídas reais observadas no `LAB-LINUX-01` durante a execução do Chamado 010 (08/12/2026):

### 7.1. Linha de base do ambiente (`21:51:12 UTC`)

| Indicador observado | Valor real registrado no `LAB-LINUX-01` |
|---|---|
| Hostname | `LAB-LINUX-01` |
| Data / fuso horário da coleta | `Tue 2026-12-08 21:51:12 UTC` |
| Memória RAM `available` | `2.8 GiB` |
| Uso de blocos em `/` (`df -h /`) | `9%` |
| Uso de inodes em `/` (`df -i /`) | `5%` |
| Portas TCP em escuta (`ss -tlnp`) | `22` e `53` |

### 7.2. Registros reais no `journalctl` e `/var/log/syslog` (`21:48:19 UTC`)

```text
lab_user@LAB-LINUX-01:~$ journalctl -b -t app-saipher
Dec 08 21:48:19 LAB-LINUX-01 app-saipher[4127]: Servico app-saipher iniciado no worker local
Dec 08 21:48:19 LAB-LINUX-01 app-saipher[4130]: Latencia acima de 800ms na gravacao de relatorio
Dec 08 21:48:19 LAB-LINUX-01 app-saipher[4133]: Falha ao gravar arquivo temporario: permissao negada em evidencias
```

```text
lab_user@LAB-LINUX-01:~$ grep "app-saipher" /var/log/syslog
2026-12-08T21:48:19.570129+00:00 LAB-LINUX-01 app-saipher: Servico app-saipher iniciado no worker local
2026-12-08T21:48:19.584214+00:00 LAB-LINUX-01 app-saipher: Latencia acima de 800ms na gravacao de relatorio
2026-12-08T21:48:19.594177+00:00 LAB-LINUX-01 app-saipher: Falha ao gravar arquivo temporario: permissao negada em evidencias
```

### 7.3. Permissão, processo e limpeza validados

```text
drwxr----- 2 lab_user lab_user 4096 Dec  8 21:48 /home/lab_user/lab_chamado_010/evidencias/
drwxr-x--- 2 lab_user lab_user 4096 Dec  8 21:48 /home/lab_user/lab_chamado_010/evidencias/
```

```text
4303 sleep 300
kill 4303
[1]+  Terminated                 sleep 300
```

## 8. Troubleshooting

### 8.1. Uso de `journalctl -u` no lugar de `-t` gerando relatório vazio

**Sintoma**

Executar `journalctl -u app-saipher` retornou `-- No entries --`, produzindo arquivo de evidência com `17` bytes e `0` linhas em `criticos.txt`.

**Diagnóstico**

```bash
journalctl -b -t app-saipher --no-pager
```

**Solução / Orientação técnica**

Usar `-t` (`SYSLOG_IDENTIFIER`) para eventos enviados com `logger -t`, reservando `-u` apenas para units do `systemd`. (Também foram corrigidos na prática um erro de digitação `app=saipher` por `app-saipher` e o caminho `lab_chamado_10` por `lab_chamado_010`.)

**Aprendizado**

Inspecionar o conteúdo e a contagem de linhas (`wc -l`) logo após redirecionar evita arquivar saídas vazias ou mensagens `-- No entries --` como evidência válida.

### 8.2. `grep -E "ERROR|WARNING"` no `/var/log/syslog` sem retornar os eventos do cenário

**Sintoma**

`grep -E "ERROR|WARNING" /var/log/syslog` retornou apenas registros antigos de `vmwgfx`, `55-scsi-sg3_id.rules` e `snapd`, sem exibir as linhas de `app-saipher`.

**Diagnóstico**

```bash
grep "app-saipher" /var/log/syslog
journalctl -b -t app-saipher -p warning --no-pager
```

**Solução / Orientação técnica**

No syslog em texto plano, nem toda entrada traz a palavra `"ERROR"` ou `"WARNING"` escrita no corpo da linha. Filtrar pelo identificador da aplicação (`app-saipher`) ou usar o campo estruturado de prioridade `-p warning` no `journalctl` localiza os eventos exatos.

**Aprendizado**

Prioridades numéricas estruturadas no `journald` são mais confiáveis que buscas textuais por palavras-chave genéricas.

### 8.3. Precisão de linha do tempo e afirmações sem teste pós-correção no parecer

**Sintoma**

O rascunho inicial do parecer registrou o horário da coleta (`21:51:12 UTC`) no lugar do horário dos eventos (`21:48:19 UTC`) e concluiu que a aplicação voltou a gravar sem um novo teste pós-ajuste.

**Solução / Orientação técnica**

Separar claramente o horário do incidente nos logs (`21:48:19 UTC`) do horário da coleta (`21:51:12 UTC`), incluir as linhas literais do erro no corpo do parecer e registrar o status real após o `chmod 750`: permissão ajustada, aguardando validação de nova gravação pela aplicação.

**Aprendizado**

Parecer técnico de suporte e SRE relata exatamente o que foi provado por evidência e testes executados, sem assumir recuperação não verificada.

## 9. Critérios de validação técnica

| Requisito | Resultado esperado |
|---|---|
| Linha de base de saúde e fuso | `LAB-LINUX-01` em UTC, RAM `available`, blocos, inodes e portas TCP verificados |
| Consulta de logs por tag e syslog | 3 eventos de `app-saipher` localizados às `21:48:19 UTC` em ambas as fontes |
| Correção de permissão em `evidencias` | Alterada de `740` para `750` e confirmada via `ls -ld` |
| Preservação de evidência e filtro | Original salvo sem sobrescrita e relatório de críticos gerado |
| Encerramento do processo `sleep 300` | Encerrado via `SIGTERM` (`kill 4303`) com validação vazia via `pgrep -a` |
| Limpeza do ambiente | Somente `~/lab_chamado_010` removido ao final |

## 10. Conhecimentos relacionados

- Análise de logs em `/var/log/syslog` e `systemd-journald`.
- Diferenciação entre filtro por unit (`-u`) e identificador (`-t`).
- Uso de prioridades estruturadas (`-p warning`, `-p err`) e janela temporal (`--since`) com fuso UTC.
- Verificação de saúde em camadas (`free -h` `available`, `df -h`, `df -i`, `ss -tlnp`).
- Permissões octais (`740` vs. `750`), preservação de evidências e controle gracioso de processos (`SIGTERM`).

## 11. Aprendizados técnicos

### 11.1. Evolução do conhecimento

| Conhecimento | Aprendizado |
|---|---|
| `journalctl -u` vs. `-t` | Identificar o filtro certo conforme a origem do registro (unit vs. tag de aplicação) |
| Busca no `/var/log/syslog` | Combinar filtragem por identificador com consulta de prioridade real no `journald` |
| Validação de saída | Conferir conteúdo e `wc -l` de arquivos gerados para evitar evidência vazia |
| Redação de parecer | Separar timestamp do evento, horário da coleta, evidências literais e limite do teste |

### 11.2. Aplicação em ambientes corporativos

- Triagem estruturada de incidentes de aplicação combinando métricas de sistema, portas, permissões e logs em uma única linha do tempo.
- Passagem de turno objetiva entre equipes N1/N2/SRE sem conclusões precipitadas.

### 11.3. Boas práticas

- Validar fuso horário (`timedatectl`) antes de cruzar timestamps de chamados com logs.
- Conferir `df -i` além de `df -h` diante de erros de gravação em disco.
- Preservar o arquivo bruto de evidência antes de aplicar filtros ou gerar relatórios.
- Declarar recuperação completa de um serviço apenas após teste funcional pós-correção.

## 12. Observação documental

Este chamado foi registrado como **Documentado com evidências** a partir da simulação integrada executada em 08/12/2026 no laboratório `LAB-LINUX-01` (usuário `lab_user`, sem `sudo`). As saídas transcritas na seção 7 refletem os comandos e respostas reais obtidos no terminal do laboratório; no bloco final de recriação temporária da pasta (`evidencias` e `criticos.txt`), recomenda-se conferir `wc -l` e confirmar a limpeza final caso uma pasta temporária tenha sido recriada após a primeira remoção validada.

---

## 13. Navegação

- [Página inicial](../index.md)
- [Aula 05 — Logs e diagnóstico](../aulas/aula-05-logs-e-diagnostico.md)
- [Catálogo de chamados](README.md)
- [Chamado anterior — 009](chamado-009.md)
- [Catálogo de comandos](../comandos/catalogo-de-comandos.md)
- [Base de troubleshooting](../troubleshooting/README.md)
