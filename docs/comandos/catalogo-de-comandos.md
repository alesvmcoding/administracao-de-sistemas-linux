# Catálogo de comandos

Lista consolidada dos comandos estudados e referenciados nas Aulas 01 e 02 e nos Chamados 001 a 007. A presença no catálogo indica que o comando foi estudado ou utilizado como referência técnica, não necessariamente que cada execução possui saída de terminal arquivada.

## 1. Identificação e recursos do sistema

| Comando | Finalidade registrada |
|---|---|
| `hostname` | Identificar o nome do servidor |
| `whoami` | Identificar o usuário conectado |
| `id [usuario]` | Consultar UID, GID e grupos do usuário |
| `cat /etc/os-release` | Identificar a distribuição Linux |
| `uptime` | Consultar tempo de atividade e carga média |
| `free -h` | Consultar utilização de memória RAM e swap |
| `df -h /` | Consultar utilização do sistema de arquivos raiz |
| `top` | Monitorar processos e consumo de recursos em tempo real |
| `pwd` | Consultar o diretório de trabalho atual |

## 2. Redes e conectividade

| Comando | Finalidade registrada |
|---|---|
| `ip addr` / `ip -br addr` | Consultar interfaces e endereços IP |
| `ip route` | Consultar tabela de roteamento e gateway padrão |
| `ping -c 4 destino` | Testar conectividade local, gateway, IP externo ou DNS |
| `sudo ss -tlnp` | Consultar portas TCP em escuta e processos associados |
| `ssh -p 2222 usuario@127.0.0.1` | Conectar ao servidor Linux via porta redirecionada no host |

## 3. Pacotes e serviços

| Comando | Finalidade registrada |
|---|---|
| `sudo apt update` | Atualizar índices dos repositórios |
| `apt list --upgradable` | Listar pacotes com atualizações disponíveis |
| `sudo apt upgrade [--simulate]` | Atualizar pacotes instalados (ou simular atualização) |
| `sudo apt install pacote` | Instalar um pacote |
| `systemctl status servico` | Consultar estado detalhado do serviço |
| `systemctl is-active servico` | Verificar se o serviço está ativo |
| `systemctl is-enabled servico` | Verificar se a inicialização automática está habilitada |
| `sudo systemctl start\|stop\|restart servico` | Iniciar, parar ou reiniciar um serviço |
| `sudo systemctl enable [--now] servico` | Habilitar inicialização automática (e opcionalmente iniciar) |
| `sudo systemctl disable servico` | Desabilitar inicialização automática |

## 4. Identidade, usuários, grupos e revogação

| Comando | Finalidade registrada |
|---|---|
| `groups usuario` | Consultar grupos do usuário |
| `getent passwd usuario` | Consultar informações cadastrais da conta |
| `getent group grupo` | Consultar informações de um grupo |
| `sudo adduser usuario` | Criar conta de usuário |
| `sudo groupadd grupo` | Criar grupo no sistema |
| `sudo usermod -aG grupo usuario` | Acrescentar grupo suplementar preservando associações existentes |
| `sudo usermod -G grupo usuario` | Substituir lista de grupos suplementares (conferir antes de usar) |
| `sudo usermod -g grupo usuario` | Alterar grupo principal |
| `sudo usermod --expiredate 1 usuario` | Definir expiração da conta |
| `sudo gpasswd -d usuario grupo` | Remover usuário de um grupo suplementar |
| `su - usuario` | Iniciar sessão como outro usuário |
| `sudo passwd -l usuario` | Bloquear a senha da conta do usuário |
| `sudo passwd -S usuario` | Consultar estado da senha (`P`, `L`, `NP`) |
| `sudo chage -l usuario` | Consultar informações de expiração da conta |
| `who` / `who \| grep -w usuario` | Consultar sessões registradas |
| `pgrep -a -u usuario` | Consultar processos ativos associados ao usuário |
| `ps -u usuario -o pid,user,stat,cmd` | Listar processos do usuário com estado e comando |
| `sudo userdel [-r] usuario` | Remover conta (e, com `-r`, o diretório pessoal e spool) |

## 5. Arquivos, diretórios e permissões

| Comando | Finalidade registrada |
|---|---|
| `mkdir [-p]` | Criar diretório (e pais necessários com `-p`) |
| `touch` | Criar arquivo vazio ou atualizar timestamps |
| `echo` | Exibir texto ou redirecionar conteúdo (`>`, `>>`) |
| `tee [-a]` | Escrever em arquivo (com `sudo`) e na saída padrão |
| `chmod` | Alterar permissões numéricas ou simbólicas |
| `chown` | Alterar proprietário e/ou grupo proprietário |
| `chgrp` | Alterar grupo proprietário |
| `ls -l` / `ls -la` / `ls -ld` | Listar detalhes, arquivos ocultos e propriedades do diretório |
| `cat` | Exibir conteúdo de arquivos |
| `mv` | Mover ou renomear arquivos e diretórios |
| `rm` | Excluir arquivos (conferir o alvo antes da execução) |

## 6. Privilégios administrativos (`sudo`)

| Comando | Finalidade registrada |
|---|---|
| `sudo -l [-U usuario]` | Consultar privilégios `sudo` disponíveis |
| `sudo -k` | Invalidar autenticação `sudo` armazenada |
| `sudo -v` | Validar autenticação `sudo` |

---

## 7. Navegação

- [Página inicial](../index.md)
- [Aula 01 — Fundamentos Linux](../aulas/aula-01-fundamentos-linux.md)
- [Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)
- [Catálogo de chamados](../chamados/README.md)
- [Troubleshooting](../troubleshooting/README.md)
