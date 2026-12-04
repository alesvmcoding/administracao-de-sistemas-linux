# Chamado 002 — Diagnóstico de conectividade e SSH

## 1. Identificação

- Servidor: LAB-LINUX-01.
- Categoria: Redes e infraestrutura.
- Tipo: Troubleshooting.
- Status documental: Reconstruído.

## 2. Vínculo com a aula

[Aula 01 — Fundamentos Linux](../aulas/aula-01-fundamentos-linux.md)

**Módulos relacionados:**

- Diagnóstico de rede.
- Gerenciamento de pacotes.
- Configuração do SSH.
- Gerenciamento de serviços.
- Acesso remoto.

## 3. Cenário reconstruído

Validar a conectividade de um servidor Linux e configurar o acesso remoto por meio do protocolo SSH.

O cenário busca reproduzir atividades de diagnóstico de rede e configuração de acesso remoto, permitindo identificar possíveis falhas de comunicação e estabelecer uma conexão administrativa com o servidor.

## 4. Requisitos

- Identificar a interface de rede.
- Consultar o endereço IP.
- Identificar o gateway.
- Testar a conectividade local.
- Testar a conectividade externa.
- Validar a resolução DNS.
- Instalar e configurar o OpenSSH.
- Validar o funcionamento do serviço.
- Realizar acesso remoto pelo Windows.

## 5. Procedimento de diagnóstico

### 5.1. Identificação das configurações de rede

```bash
ip -br addr
ip route
```

### 5.2. Teste de comunicação local

```bash
ping -c 4 127.0.0.1
```

### 5.3. Teste de comunicação com o gateway

```bash
ping -c 4 10.0.2.2
```

### 5.4. Teste de conectividade externa

```bash
ping -c 4 8.8.8.8
```

### 5.5. Teste de resolução de nomes

```bash
ping -c 4 google.com
```

### 5.6. Finalidade dos comandos

| Comando | Finalidade |
|---|---|
| `ip -br addr` | Consultar interfaces e endereços IP |
| `ip route` | Consultar rotas e gateway padrão |
| `ping -c 4 127.0.0.1` | Testar a comunicação via loopback |
| `ping -c 4 10.0.2.2` | Testar a comunicação com o gateway |
| `ping -c 4 8.8.8.8` | Avaliar a conectividade com um IP externo |
| `ping -c 4 google.com` | Avaliar a resolução de nomes e a conectividade |
| `cat /etc/resolv.conf` | Consultar o arquivo de resolução DNS utilizado pelo sistema *(referência complementar)* |
| `resolvectl status` | Consultar servidores DNS ativos por interface no Ubuntu Server *(referência complementar)* |
| `resolvectl query google.com` | Testar resolução DNS diretamente pelo resolvedor local *(referência complementar)* |
| `getent hosts google.com` | Testar resolução de nomes pelo sistema sem depender de ICMP *(referência complementar)* |

## 6. Interpretação dos testes

| Teste | Finalidade |
|---|---|
| Loopback | Validar comunicação local |
| Gateway | Validar comunicação com a rede local |
| IP externo | Avaliar conectividade externa |
| Nome de domínio | Avaliar resolução de nomes e conectividade |

Caso o acesso por IP funcione, mas a resolução de nomes apresente falha, investigar a configuração DNS.

Uma falha de ping isolada não comprova indisponibilidade, pois o tráfego ICMP pode estar bloqueado por políticas de segurança ou regras de firewall.

### 6.1. Fluxo de diagnóstico

```mermaid
flowchart TD
    A["Iniciar diagnóstico"] --> B["Verificar interface e endereço IP"]
    B --> C["Consultar tabela de roteamento"]
    C --> D{"Loopback responde?"}
    D -->|Não| E["Investigar configuração local"]
    D -->|Sim| F{"Gateway responde?"}
    F -->|Não| G["Investigar rede local e possíveis bloqueios"]
    F -->|Sim| H{"IP externo responde?"}
    H -->|Não| I["Investigar roteamento e conectividade externa"]
    H -->|Sim| J{"Nome de domínio resolve?"}
    J -->|Não| K["Investigar DNS"]
    J -->|Sim| L["Validar conectividade"]
```

O fluxo representa uma referência para investigação inicial. Os resultados devem ser interpretados em conjunto com outras evidências do ambiente.

## 7. Configuração do SSH

### 7.1. Atualização dos índices de pacotes

```bash
sudo apt update
```

### 7.2. Instalação do OpenSSH

```bash
sudo apt install openssh-server -y
```

### 7.3. Inicialização do serviço

```bash
sudo systemctl start ssh
```

### 7.4. Configuração da inicialização automática

```bash
sudo systemctl enable ssh
```

### 7.5. Finalidade dos comandos

| Comando | Finalidade |
|---|---|
| `apt update` | Atualizar os índices de pacotes |
| `apt install` | Instalar pacotes |
| `systemctl start` | Iniciar um serviço |
| `systemctl enable` | Habilitar a inicialização automática |

A inicialização de um serviço e sua habilitação durante a inicialização do sistema são operações distintas.

## 8. Validação do serviço

```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
sudo ss -tlnp
```

### 8.1. Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Estado do serviço | Active |
| Inicialização automática | Enabled |
| Porta do servidor | TCP 22 em escuta |

## 9. Redirecionamento de portas

Configuração conhecida do laboratório VirtualBox:

| Parâmetro | Valor |
|---|---|
| Modo de rede | NAT |
| Protocolo | TCP |
| IP do host | 127.0.0.1 |
| Porta do host | 2222 |
| Porta do convidado | 22 |

### 9.1. Arquitetura do acesso remoto

```mermaid
flowchart LR
    A["Windows / PowerShell"]
    B["Host - Porta 2222"]
    C["VirtualBox - NAT"]
    D["Ubuntu Server - Porta 22"]
    E["OpenSSH"]

    A --> B
    B --> C
    C --> D
    D --> E
```

### 9.2. Acesso pelo PowerShell

```powershell
ssh -p 2222 lab_user@127.0.0.1
```

A conexão utiliza a porta 2222 do computador host, que é redirecionada pelo VirtualBox para a porta 22 do servidor Linux.

## 10. Troubleshooting

### 10.1. Sintaxe incorreta do systemctl

**Sintoma**

Falha ao consultar o estado do serviço SSH.

**Comando incorreto**

```bash
systemctl ssh status
```

**Comando correto**

```bash
systemctl status ssh
```

**Aprendizado**

Compreender a estrutura de utilização do systemctl:

```text
systemctl OPERAÇÃO SERVIÇO
```

### 10.2. Falha de conexão SSH

**Sintoma**

Não é possível estabelecer uma conexão remota com o servidor Linux.

**Possíveis causas**

- OpenSSH não instalado.
- Serviço SSH inativo.
- Porta incorreta.
- Redirecionamento NAT ausente ou incorreto.
- Problemas de configuração de rede.
- Bloqueios de firewall, quando aplicáveis.

**Procedimento de diagnóstico**

```bash
systemctl status ssh
systemctl is-active ssh
sudo ss -tlnp
ip -br addr
ip route
```

**Verificações complementares**

- Conferir a configuração de rede do VirtualBox.
- Validar o redirecionamento da porta 2222 para a porta 22.
- Confirmar o endereço e a porta utilizados pelo cliente SSH.
- Verificar possíveis restrições de firewall.

**Solução / Ação corretiva conforme a causa identificada**

| Achado no diagnóstico | Ação corretiva de referência |
|---|---|
| `openssh-server` não instalado (`apt policy openssh-server`) | `sudo apt update` e `sudo apt install openssh-server -y` |
| Serviço SSH inativo ou desabilitado | `sudo systemctl enable --now ssh` |
| Serviço SSH em estado `failed` | Ler `journalctl -xeu ssh --no-pager` antes de reiniciar; corrigir erro de configuração, validar com `sudo sshd -t` e executar `sudo systemctl restart ssh` |
| Porta TCP `22` não aparece em `sudo ss -tlnp` | Inspecionar `systemctl status ssh` e `journalctl -xeu ssh --no-pager` para confirmar se o daemon `sshd` iniciou corretamente |
| Tudo ativo no servidor, mas o cliente não conecta | Ajustar o redirecionamento NAT no VirtualBox (`127.0.0.1:2222` → `22`) e testar novamente com `ssh -p 2222 lab_user@127.0.0.1` |

**Aprendizado**

O funcionamento do acesso remoto depende tanto da configuração do serviço no servidor quanto da comunicação entre o cliente e o ambiente virtualizado.

### 10.3. Falha na resolução de nomes (DNS)

**Sintoma**

A conectividade com um endereço IP externo funciona (`ping -c 4 8.8.8.8`), mas a comunicação por nome de domínio falha (`ping -c 4 google.com`).

**Possíveis causas**

- Serviço resolvedor local (`systemd-resolved`) parado ou em falha.
- Interface de rede sem servidor DNS atribuído pelo ambiente NAT/DHCP.
- Arquivo `/etc/resolv.conf` inconsistente ou sem `nameserver` válido.
- Bloqueio de ICMP confundido com falha de DNS (quando o nome resolve, mas o `ping` não responde).

**Procedimento de diagnóstico (referência complementar)**

```bash
cat /etc/resolv.conf
resolvectl status
resolvectl query google.com
getent hosts google.com
systemctl status systemd-resolved
journalctl -u systemd-resolved -n 15 --no-pager
```

**Solução / Orientação técnica**

1. **Se `systemd-resolved` estiver parado ou em falha:** ler os logs com `journalctl -u systemd-resolved -n 15 --no-pager`, corrigir eventual inconsistência apontada e restabelecer o serviço com `sudo systemctl restart systemd-resolved` (garantindo `sudo systemctl enable systemd-resolved`).
2. **Se `resolvectl status` não listar servidores DNS para a interface (`enp0s3`):** verificar a conectividade e a configuração NAT/rede do VirtualBox e do computador host; consultar em modo leitura os arquivos de rede em `/etc/netplan/` (`ls -l /etc/netplan/` e `cat`) antes de qualquer alteração autorizada.
3. **Se `resolvectl query google.com` e `getent hosts google.com` retornarem endereços IP mesmo com falha no `ping`:** o DNS está operacional e a ausência de resposta no `ping` decorre de filtragem ICMP, não de falha de DNS.

**Validação pós-tratativa**

```bash
resolvectl status
resolvectl query google.com
getent hosts google.com
ping -c 4 google.com
```

**Aprendizado**

Detectar falha de DNS pelo `ping` é apenas o ponto de partida. A resolução prática exige verificar `/etc/resolv.conf`, os servidores DNS ativos por interface (`resolvectl status`), o estado do serviço `systemd-resolved` e confirmar a tradução de nomes por comandos dedicados (`resolvectl query` / `getent hosts`).

## 11. Critérios de validação técnica

| Requisito | Resultado esperado |
|---|---|
| Interface e IP | Interface `enp0s3` e endereço `10.0.2.15` identificados |
| Gateway e conectividade | Comunicação com loopback, gateway e IP externo validada |
| Resolução de nomes | Teste de domínio (`google.com`) validado |
| Instalação OpenSSH | Pacote `openssh-server` instalado |
| Serviço SSH | Serviço ativo (`active`) e habilitado (`enabled`) |
| Porta em escuta | Porta TCP 22 em escuta no servidor |
| Acesso remoto | Conexão via porta redirecionada `2222` funcional |

## 12. Conhecimentos relacionados

- Diagnóstico de redes.
- Endereçamento IP.
- Interfaces de rede.
- Gateway e DNS.
- Testes de conectividade.
- Protocolo SSH.
- Instalação de pacotes.
- Gerenciamento de serviços.
- Redirecionamento de portas.
- Virtualização e redes NAT.
- Troubleshooting de conectividade.

## 13. Aprendizados técnicos

O cenário contribui para o desenvolvimento de uma abordagem estruturada de diagnóstico de conectividade em servidores Linux.

A realização de testes progressivos permite investigar diferentes pontos da comunicação, desde a configuração local até o acesso a redes externas e a resolução de nomes.

A configuração do OpenSSH também estabelece uma base para atividades de administração remota de servidores.

### 13.1. Conceitos trabalhados

| Conceito | Aprendizado |
|---|---|
| Interface de rede | Identificação das interfaces e endereços configurados |
| Gateway | Compreensão do encaminhamento de tráfego |
| DNS | Diferenciação entre conectividade por IP e resolução de nomes |
| SSH | Administração remota por meio de conexão segura |
| Systemd | Gerenciamento e validação de serviços |
| NAT | Compreensão do redirecionamento de portas |
| Troubleshooting | Investigação progressiva de possíveis causas |

### 13.2. Aplicação em ambientes corporativos

- Diagnóstico progressivo de indisponibilidade de rede em servidores.
- Provisionamento e validação de acesso administrativo remoto via SSH.
- Validação de serviços e portas em escuta após implantação.

### 13.3. Boas práticas

- Seguir sequência progressiva nos testes de conectividade (loopback, gateway, IP externo, DNS).
- Confirmar tanto o estado atual (`is-active`) quanto a inicialização automática (`is-enabled`) de serviços.
- Atualizar índices com `apt update` antes da instalação de pacotes.

## 14. Observação documental

Este chamado foi reconstruído com base nos conteúdos estudados durante a Aula 01.

A configuração do laboratório foi recuperada do histórico geral de estudos.

As evidências originais deste chamado não foram recuperadas integralmente.

Os procedimentos, fluxogramas e resultados esperados possuem finalidade educacional e não representam novas evidências de execução.

Todos os cenários são desenvolvidos em ambiente de laboratório.

---

## 15. Navegação

- [Página inicial](../index.md)
- [Aula 01 — Fundamentos Linux](../aulas/aula-01-fundamentos-linux.md)
- [Catálogo de chamados](README.md)
- [Chamado anterior — 001](chamado-001.md)
- [Próximo chamado — 003](chamado-003.md)
