# Chamado 001 — Identificação e diagnóstico de servidor Linux

## 1. Identificação

- Servidor: LAB-LINUX-01.
- Categoria: Infraestrutura Linux.
- Tipo: Diagnóstico de ambiente.
- Status documental: Reconstruído.

## 2. Vínculo com a aula

[Aula 01 — Fundamentos Linux](../aulas/aula-01-fundamentos-linux.md)

**Módulos relacionados:**

- Identificação do ambiente.
- Análise de recursos computacionais.

## 3. Cenário reconstruído

Realizar o levantamento das informações de um servidor Linux, identificando suas características e recursos computacionais.

O cenário busca reproduzir uma atividade de diagnóstico inicial de infraestrutura, permitindo conhecer as características do ambiente antes de realizar intervenções administrativas.

## 4. Requisitos

- Identificar o hostname.
- Identificar o usuário conectado.
- Identificar o sistema operacional.
- Consultar a memória RAM.
- Consultar o armazenamento.
- Verificar o tempo de atividade.
- Consultar os processos em execução.
- Identificar as configurações de rede.

## 5. Procedimento técnico de referência

### 5.1. Identificação do ambiente

```bash
hostname
whoami
cat /etc/os-release
```

### 5.2. Consulta de recursos computacionais

```bash
free -h
df -h /
```

### 5.3. Tempo de atividade e processos

```bash
uptime
top
```

### 5.4. Configurações de rede

```bash
ip -br addr
ip route
```

### 5.5. Finalidade dos comandos

| Comando | Finalidade |
|---|---|
| `hostname` | Identificar o nome do servidor |
| `whoami` | Identificar o usuário conectado |
| `cat /etc/os-release` | Consultar informações do sistema operacional |
| `free -h` | Consultar a utilização da memória RAM |
| `df -h /` | Consultar a utilização do sistema de arquivos raiz |
| `uptime` | Consultar o tempo de atividade e a carga do sistema |
| `top` | Monitorar processos e consumo de recursos |
| `ip -br addr` | Consultar interfaces e endereços IP |
| `ip route` | Consultar a tabela de roteamento |

### 5.6. Fluxo de diagnóstico inicial

```mermaid
flowchart TD
    A["Iniciar levantamento"] --> B["Identificar servidor e usuário"]
    B --> C["Consultar sistema operacional"]
    C --> D["Analisar memória e disco"]
    D --> E["Verificar uptime e processos"]
    E --> F["Consultar interfaces e rotas"]
    F --> G["Documentar estado do ambiente"]
```

## 6. Informações conhecidas do laboratório

| Informação | Configuração |
|---|---|
| Hostname | LAB-LINUX-01 |
| Usuário | `lab_user` |
| Sistema operacional | Ubuntu Server |
| Virtualização | VirtualBox |
| Memória identificada | Aproximadamente 3,3 GiB |
| Disco virtual | 40 GB |
| Interface de rede | `enp0s3` |
| Endereço IP | `10.0.2.15` |
| Gateway | `10.0.2.2` |

As informações acima foram recuperadas do histórico geral do laboratório, não de uma transcrição deste chamado.

## 7. Troubleshooting

### 7.1. Comando `cat` aparentemente travado

**Sintoma**

O terminal permanece aguardando uma ação após a execução de `cat`.

**Causa**

O comando foi executado sem informar um arquivo como argumento, aguardando dados pela entrada padrão.

**Diagnóstico / Solução**

Utilizar `Ctrl+C` ou `Ctrl+D` para encerrar a operação e informar o caminho completo do arquivo na execução correta (ex.: `cat /etc/os-release`).

**Aprendizado**

Interpretar o comportamento da entrada padrão antes de assumir falha no sistema.

### 7.2. Interpretação da memória RAM livre

**Sintoma**

Valor baixo no campo `free` ao executar `free -h`.

**Diagnóstico**

Analisar principalmente o campo `available`, além da utilização de `swap` e dos processos em `top`.

Caso `available` esteja realmente crítico e o uso de `swap` continue crescendo, continuar a investigação identificando os processos com maior consumo de memória:

```bash
free -h
ps -eo pid,ppid,user,stat,%mem,cmd --sort=-%mem | head -n 10
top
```

**Solução / Orientação técnica**

- Se `available` estiver saudável e `swap` estável, nenhuma intervenção é necessária (memória em cache/buffers é liberada automaticamente pelo kernel).
- Se um processo anômalo estiver esgotando a memória disponível, identificar o `PID` ou o serviço responsável (`systemctl status <servico>`), avaliar o impacto operacional e, quando autorizado, reiniciar o serviço de forma controlada ou enviar encerramento gracioso (`kill <PID>`, priorizando `SIGTERM` antes de `SIGKILL`), revalidando com `free -h`.

**Aprendizado**

Pouca memória `free` não indica necessariamente falta de memória disponível para novas aplicações; quando há pressão real (`available` baixo), a tratativa parte da identificação do processo responsável antes de qualquer ação.

## 8. Critérios de validação técnica

| Requisito | Resultado esperado |
|---|---|
| Identificação do servidor | Hostname `LAB-LINUX-01` e usuário `lab_user` confirmados |
| Sistema operacional | Distribuição identificada via `/etc/os-release` |
| Memória RAM | Indicadores `total`, `used`, `free` e `available` interpretados |
| Armazenamento | Utilização da partição `/` verificada com `df -h /` |
| Processos e carga | `uptime` e `top` consultados |
| Rede | Interface `enp0s3`, IP `10.0.2.15` e rota padrão identificados |

## 9. Conhecimentos relacionados

- Identificação de ambientes Linux.
- Monitoramento básico de infraestrutura.
- Análise de recursos computacionais.
- Interpretação de informações do sistema operacional.
- Diagnóstico inicial de servidores.
- Identificação de interfaces e configurações de rede.

## 10. Aprendizados técnicos

O cenário contribui para a compreensão dos procedimentos iniciais de diagnóstico de servidores Linux.

O levantamento de informações sobre o sistema operacional, memória, armazenamento, processos e conectividade permite estabelecer uma visão inicial do ambiente antes da investigação de incidentes ou da execução de atividades administrativas.

### 10.1. Evolução do conhecimento

| Conhecimento | Aprendizado |
|---|---|
| Identificação do ambiente | Uso sistemático de `hostname`, `whoami` e `/etc/os-release` |
| Memória RAM | Diferenciação entre memória `free` e `available` |
| Armazenamento | Leitura da ocupação do sistema de arquivos |
| Processos | Consulta de carga média e consumo em tempo real |
| Redes | Levantamento inicial de interface, IP e gateway |

### 10.2. Aplicação em ambientes corporativos

- Levantamento inicial de servidores recém-provisionados.
- Checagem de saúde básica antes de janelas de manutenção.
- Coleta preliminar de contexto durante abertura de incidentes.

### 10.3. Boas práticas

- Sempre confirmar hostname e usuário conectado antes de executar alterações.
- Analisar o campo `available` ao avaliar pressão de memória.
- Registrar o estado inicial do servidor antes de intervenções.

## 11. Observação documental

Este chamado foi reconstruído retrospectivamente com base nos conteúdos estudados na Aula 01.

O registro original não foi recuperado integralmente.

Os procedimentos apresentados possuem finalidade educacional e não representam uma transcrição literal das atividades executadas.

Todos os cenários são desenvolvidos em ambiente de laboratório.

---

## 12. Navegação

- [Página inicial](../index.md)
- [Aula 01 — Fundamentos Linux](../aulas/aula-01-fundamentos-linux.md)
- [Catálogo de chamados](README.md)
- [Próximo chamado — 002](chamado-002.md)
