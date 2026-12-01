
# Chamado 001 — Identificação e diagnóstico de servidor Linux

## 1. Identificação

- Servidor: LAB-LINUX-01.
- Categoria: Infraestrutura Linux.
- Tipo: Diagnóstico de ambiente.
- Status documental: Reconstruído.

## 2. Vínculo com a aula

[Aula 01 — Fundamentos Linux](../aulas/aula-01-fundamentos-linux.md)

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

## 6. Informações conhecidas do laboratório

| Informação | Configuração |
|---|---|
| Hostname | LAB-LINUX-01 |
| Usuário | lab_user |
| Sistema operacional | Ubuntu Server |
| Virtualização | VirtualBox |
| Memória identificada | Aproximadamente 3,3 GiB |
| Disco virtual | 40 GB |
| Interface de rede | enp0s3 |
| Endereço IP | 10.0.2.15 |
| Gateway | 10.0.2.2 |

As informações acima foram recuperadas do histórico geral do laboratório, não de uma transcrição deste chamado.

## 7. Critérios de validação técnica

- Identificar corretamente o servidor.
- Interpretar os indicadores de memória.
- Identificar o espaço disponível em disco.
- Interpretar as informações de rede.
- Identificar processos e consumo de recursos.

## 8. Conhecimentos relacionados

- Identificação de ambientes Linux.
- Monitoramento básico de infraestrutura.
- Análise de recursos computacionais.
- Interpretação de informações do sistema operacional.
- Diagnóstico inicial de servidores.
- Identificação de interfaces e configurações de rede.

## 9. Aprendizados técnicos

O cenário contribui para a compreensão dos procedimentos iniciais de diagnóstico de servidores Linux.

O levantamento de informações sobre o sistema operacional, memória, armazenamento, processos e conectividade permite estabelecer uma visão inicial do ambiente antes da investigação de incidentes ou da execução de atividades administrativas.

A utilização desses comandos também estabelece uma base para atividades posteriores de monitoramento, troubleshooting e administração de infraestrutura.

## 10. Observação documental

Este chamado foi reconstruído retrospectivamente com base nos conteúdos estudados na Aula 01.

O registro original não foi recuperado integralmente.

Os procedimentos apresentados possuem finalidade educacional e não representam uma transcrição literal das atividades executadas.

Todos os cenários são desenvolvidos em ambiente de laboratório.

---

## 11. Navegação

- [Página inicial](../index.md)
- [Aula 01 — Fundamentos Linux](../aulas/aula-01-fundamentos-linux.md)
- [Catálogo de chamados](README.md)
- [Próximo chamado — 002](chamado-002.md)
