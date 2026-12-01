
# Aula 01 — Fundamentos Linux

## 1. Objetivo

Desenvolver conhecimentos fundamentais de administração Linux,
identificação de ambientes, diagnóstico de infraestrutura,
conectividade de rede e gerenciamento de serviços.

## 2. Ambiente de laboratório

| Recurso | Configuração |
|---|---|
| Virtualização | VirtualBox |
| Sistema operacional | Ubuntu Server |
| Hostname | LAB-LINUX-01 |
| Usuário administrativo | lab_user |
| Processadores virtuais | 2 vCPUs |
| Memória alocada | 4 GB |
| Memória identificada | Aproximadamente 3,3 GiB |
| Disco virtual | 40 GB |
| Interface de rede | enp0s3 |
| Endereço IP | 10.0.2.15 |
| Gateway | 10.0.2.2 |
| Modo de rede | NAT |
| Serviço remoto | OpenSSH |
| Porta SSH | TCP 22 |
| Porta redirecionada | TCP 2222 |

## 3. Identificação do ambiente

| Comando | Finalidade |
|---|---|
| hostname | Identificar o nome do servidor |
| whoami | Identificar o usuário conectado |
| id | Consultar UID, GID e grupos |
| cat /etc/os-release | Consultar a distribuição Linux |
| uptime | Consultar tempo de atividade e carga média |
| free -h | Consultar utilização de memória |
| df -h / | Consultar utilização do sistema de arquivos raiz |
| top | Monitorar processos e recursos em tempo real |

### 3.1. Memória RAM

- total: memória total identificada.
- used: memória utilizada conforme contabilização do sistema.
- free: memória atualmente não utilizada.
- available: estimativa de memória disponível para aplicações sem necessidade de recorrer à swap.
- swap: espaço utilizado como extensão da memória.

A existência de pouca memória free não significa necessariamente
que o servidor está com falta de memória.

Para avaliar a disponibilidade de memória, observar principalmente
o campo available e o comportamento da swap.

## 4. Diagnóstico de rede

| Comando | Finalidade |
|---|---|
| ip addr | Consultar interfaces e endereços |
| ip -br addr | Consultar interfaces de forma resumida |
| ip route | Consultar tabela de roteamento |
| ping -c 4 127.0.0.1 | Testar loopback |
| ping -c 4 10.0.2.2 | Testar comunicação com o gateway |
| ping -c 4 8.8.8.8 | Testar conectividade com IP externo |
| ping -c 4 google.com | Testar resolução de nomes e conectividade |

### 4.1. Sequência de diagnóstico

1. Identificar a interface de rede.
2. Verificar o endereço IP.
3. Verificar a rota padrão.
4. Testar o loopback.
5. Testar o gateway.
6. Testar um endereço IP externo.
7. Testar um nome de domínio.

Se o teste com IP externo funcionar, mas o teste por nome
apresentar falha de resolução, investigar o DNS.

A ausência de resposta ao ping, isoladamente, não comprova
indisponibilidade, pois o ICMP pode estar bloqueado.

## 5. Gerenciamento de pacotes

| Comando | Finalidade |
|---|---|
| sudo apt update | Atualizar índices dos repositórios |
| sudo apt upgrade | Atualizar pacotes instalados |
| sudo apt install pacote | Instalar pacote |
| apt list --upgradable | Listar atualizações disponíveis |
| sudo apt upgrade --simulate | Simular atualização |

### 5.1. Boas práticas

- Avaliar dependências antes de atualizar servidores.
- Verificar compatibilidade com aplicações.
- Respeitar janelas de manutenção.
- Não executar atualizações indiscriminadamente em produção.
- Uma simulação não garante compatibilidade da aplicação.

## 6. Instalação e configuração do SSH

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl start ssh
sudo systemctl enable ssh
```

Alternativa para iniciar e habilitar simultaneamente:

```bash
sudo systemctl enable --now ssh
```

## 7. Gerenciamento de serviços

| Comando | Finalidade |
|---|---|
| systemctl status ssh | Consultar estado detalhado |
| sudo systemctl start ssh | Iniciar serviço |
| sudo systemctl stop ssh | Parar serviço |
| sudo systemctl restart ssh | Reiniciar serviço |
| sudo systemctl enable ssh | Habilitar inicialização automática |
| sudo systemctl disable ssh | Desabilitar inicialização automática |
| systemctl is-active ssh | Verificar se está ativo |
| systemctl is-enabled ssh | Verificar inicialização automática |
| sudo ss -tlnp | Consultar portas TCP em escuta |

### 7.1. Estados importantes

- active: serviço ativo.
- inactive: serviço inativo.
- enabled: inicialização automática habilitada.
- disabled: inicialização automática desabilitada.
- failed: serviço apresentou falha.

Um serviço pode estar ativo e não estar habilitado
para inicialização automática.

## 8. Acesso remoto pelo Windows

Configuração do redirecionamento no VirtualBox:

| Parâmetro | Configuração |
|---|---|
| Protocolo | TCP |
| IP do host | 127.0.0.1 |
| Porta do host | 2222 |
| Porta do convidado | 22 |

Comando executado pelo PowerShell:

```powershell
ssh -p 2222 lab_user@127.0.0.1
```

## 9. Estrutura de diretórios Linux

| Diretório | Finalidade |
|---|---|
| / | Raiz do sistema |
| /home | Diretórios pessoais |
| /root | Diretório pessoal do root |
| /etc | Arquivos de configuração |
| /var/log | Logs do sistema e aplicações |
| /tmp | Arquivos temporários |
| /usr | Programas e recursos do sistema |
| /opt | Aplicações e recursos adicionais |

## 10. Troubleshooting

### 10.1. Comando cat aparentemente travado

**Causa:** execução de cat sem informar um arquivo.
O comando aguarda dados pela entrada padrão.

**Solução:** utilizar Ctrl+C ou Ctrl+D para sair.

### 10.2. Sintaxe incorreta do systemctl

Comando incorreto:

```bash
systemctl ssh status
```

Comando correto:

```bash
systemctl status ssh
```

### 10.3. Dificuldade de acesso remoto

Verificar:

- Instalação do OpenSSH.
- Estado do serviço.
- Porta TCP 22.
- Redirecionamento NAT.
- Porta utilizada pelo cliente SSH.

## 11. Chamados práticos relacionados

Os chamados abaixo representam atividades práticas
associadas aos conhecimentos desenvolvidos nesta aula.

| Chamado | Aula relacionada | Documentação |
|---|---|---|
| 001 | Aula 01 — Fundamentos Linux | [Consultar chamado 001](../chamados/chamado-001.md) |
| 002 | Aula 01 — Fundamentos Linux | [Consultar chamado 002](../chamados/chamado-002.md) |

### 11.1. Objetivos pedagógicos relacionados

- Identificação de ambientes Linux.
- Diagnóstico de infraestrutura.
- Análise de recursos computacionais.
- Diagnóstico de conectividade.
- Gerenciamento de serviços.
- Aplicação de procedimentos de troubleshooting.

Os enunciados originais e as evidências detalhadas
dos chamados ainda precisam ser recuperados.

## 12. Histórico de avaliações

| Avaliação | Nota |
|---|---:|
| Média original da Aula 01 | 9,14 |
| Primeira revisão | 9,00 |
| Segunda revisão | 8,53 |
| Recuperação | 9,75 |
| Revisão de 30/11/2026 | 9,88 |

## 13. Competências desenvolvidas

- Identificação de servidores Linux.
- Consulta de informações do sistema operacional.
- Análise de memória RAM e armazenamento.
- Monitoramento básico de processos.
- Identificação de interfaces de rede.
- Diagnóstico de conectividade.
- Identificação de problemas de resolução DNS.
- Gerenciamento de serviços com systemctl.
- Instalação e gerenciamento de pacotes.
- Configuração de acesso remoto via SSH.
- Troubleshooting básico de infraestrutura.

## 14. Resultado pedagógico

| Indicador | Resultado |
|---|---|
| Status da aula | Concluída |
| Média original | 9,14/10 |
| Última revisão | 9,88/10 |
| Situação | Aprovado |

Os conhecimentos fundamentais de identificação do ambiente,
redes, memória, serviços e gerenciamento de pacotes foram
demonstrados durante as avaliações.

## 15. Observação documental

Conteúdo consolidado a partir do histórico de estudos.

Este documento não representa uma transcrição integral
da aula original.

As evidências dos chamados 001 e 002 permanecem pendentes
de recuperação.

## 16. Navegação

- [Página inicial](../README.md)
- [Chamado 001](../chamados/chamado-001.md)
- [Chamado 002](../chamados/chamado-002.md)
- [Próxima aula — Usuários, grupos e permissões](aula-02-usuarios-permissoes.md)
