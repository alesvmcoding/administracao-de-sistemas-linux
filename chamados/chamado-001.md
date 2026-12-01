
# Chamado 001 — Identificação e diagnóstico de servidor Linux

## 1. Identificação

- Servidor: LAB-LINUX-01.
- Categoria: Infraestrutura Linux.
- Tipo: Diagnóstico de ambiente.
- Status documental: Reconstruído.

## 2. Vínculo com a aula

[Aula 01 — Fundamentos Linux](../aulas/aula-01-fundamentos.md)

## 3. Cenário reconstruído

Realizar o levantamento das informações de um servidor Linux,
identificando suas características e recursos computacionais.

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

    hostname
    whoami
    cat /etc/os-release
    free -h
    df -h /
    uptime
    top
    ip -br addr
    ip route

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

As informações acima foram recuperadas do histórico geral
do laboratório, não de uma transcrição deste chamado.

## 7. Critérios de validação

- Identificar corretamente o servidor.
- Interpretar os indicadores de memória.
- Identificar o espaço disponível em disco.
- Interpretar as informações de rede.
- Identificar processos e consumo de recursos.

## 8. Conhecimentos relacionados

- Identificação de ambientes Linux.
- Monitoramento básico de infraestrutura.
- Análise de recursos computacionais.
- Diagnóstico inicial de servidores.

## 9. Avaliação

Nota individual: não recuperada.

## 10. Observação documental

Este chamado foi reconstruído retrospectivamente com base
nos conteúdos estudados na Aula 01.

O registro original não foi recuperado integralmente.

Os procedimentos apresentados possuem finalidade
educacional e não representam uma transcrição literal
das atividades executadas.

## 11. Navegação

- [Página inicial](../README.md)
- [Aula 01](../aulas/aula-01-fundamentos.md)
- [Próximo chamado](chamado-002.md)
