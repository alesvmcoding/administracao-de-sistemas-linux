
# Chamado 002 — Diagnóstico de conectividade e SSH

## 1. Identificação

- Servidor: LAB-LINUX-01.
- Categoria: Redes e infraestrutura.
- Tipo: Troubleshooting.
- Status documental: Reconstruído.

## 2. Vínculo com a aula

[Aula 01 — Fundamentos Linux](../aulas/aula-01-fundamentos.md)

## 3. Cenário reconstruído

Validar a conectividade de um servidor Linux e configurar
o acesso remoto por meio do protocolo SSH.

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

    ip -br addr
    ip route
    ping -c 4 127.0.0.1
    ping -c 4 10.0.2.2
    ping -c 4 8.8.8.8
    ping -c 4 google.com

## 6. Interpretação dos testes

| Teste | Finalidade |
|---|---|
| Loopback | Validar comunicação local |
| Gateway | Validar comunicação com a rede local |
| IP externo | Avaliar conectividade externa |
| Nome de domínio | Avaliar resolução de nomes e conectividade |

Caso o acesso por IP funcione, mas a resolução de nomes
apresente falha, investigar a configuração DNS.

Uma falha de ping isolada não comprova indisponibilidade.

## 7. Configuração do SSH

    sudo apt update
    sudo apt install openssh-server -y
    sudo systemctl start ssh
    sudo systemctl enable ssh

## 8. Validação do serviço

    systemctl status ssh
    systemctl is-active ssh
    systemctl is-enabled ssh
    sudo ss -tlnp

Resultados esperados:

- Serviço ativo.
- Inicialização automática habilitada.
- Porta TCP 22 em escuta.

## 9. Redirecionamento de portas

Configuração conhecida do laboratório VirtualBox:

| Parâmetro | Valor |
|---|---|
| Modo de rede | NAT |
| Protocolo | TCP |
| IP do host | 127.0.0.1 |
| Porta do host | 2222 |
| Porta do convidado | 22 |

Acesso pelo PowerShell:

    ssh -p 2222 lab_user@127.0.0.1

## 10. Troubleshooting relacionado à aula

### Sintaxe incorreta do systemctl

Comando incorreto:

    systemctl ssh status

Comando correto:

    systemctl status ssh

### Falha de conexão SSH

Verificar:

- Instalação do OpenSSH.
- Estado do serviço.
- Porta utilizada.
- Redirecionamento NAT.
- Configuração de rede.
- Regras de firewall, quando aplicáveis.

## 11. Conhecimentos relacionados

- Diagnóstico de redes.
- Endereçamento IP.
- Gateway e DNS.
- Protocolo SSH.
- Gerenciamento de serviços.
- Redirecionamento de portas.
- Troubleshooting de conectividade.

## 12. Avaliação

Nota individual: não recuperada.

## 13. Observação documental

Este chamado foi reconstruído com base nos conteúdos
estudados durante a Aula 01.

A configuração do laboratório foi recuperada do histórico
geral de estudos.

As evidências originais deste chamado não foram recuperadas.

Os resultados esperados não representam novas evidências
de execução.

## 14. Navegação

- [Página inicial](../README.md)
- [Aula 01](../aulas/aula-01-fundamentos.md)
- [Chamado anterior](chamado-001.md)
- [Próximo chamado](chamado-003.md)
