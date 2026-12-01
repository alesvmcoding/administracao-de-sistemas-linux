# Catálogo de comandos

Lista consolidada a partir do resumo da conversa de 30/11/2026. A presença na lista indica que o comando foi citado ou revisado, não necessariamente que cada execução foi comprovada por saída de terminal.

## Identidade, usuários e grupos

| Comando | Finalidade registrada |
|---|---|
| `id usuario` | Consultar UID, GID e grupos. |
| `groups usuario` | Consultar grupos do usuário. |
| `getent group grupo` | Consultar informações de um grupo. |
| `sudo adduser usuario` | Criar usuário. |
| `sudo groupadd grupo` | Criar grupo. |
| `sudo usermod -aG grupo usuario` | Adicionar grupo suplementar. |
| `sudo usermod -G grupo usuario` | Substituir grupos suplementares. Confirmar a lista desejada antes de usar, pois grupos omitidos podem ser removidos. |
| `sudo usermod -g grupo usuario` | Alterar grupo principal. |
| `sudo gpasswd -d usuario grupo` | Remover usuário de um grupo. |
| `su - usuario` | Iniciar sessão como outro usuário. |
| `sudo passwd -l usuario` | Bloquear a senha da conta do usuário. |

## Arquivos, diretórios e permissões

| Comando | Finalidade registrada |
|---|---|
| `mkdir` | Criar diretório. |
| `touch` | Criar arquivo vazio ou atualizar timestamps. |
| `echo` | Exibir texto. |
| `tee` | Escrever em arquivo e na saída padrão. |
| `chmod` | Alterar permissões. |
| `chown` | Alterar proprietário e grupo. |
| `ls -l` | Listar informações detalhadas. |
| `ls -la` | Listar incluindo arquivos ocultos. |
| `ls -ld` | Consultar o próprio diretório. |
| `cat` | Exibir conteúdo de arquivos. |
| `mv` | Mover ou renomear. |
| `rm` | Excluir arquivos; conferir o alvo antes da execução. |

## Sudo

| Comando | Finalidade registrada |
|---|---|
| `sudo -k` | Invalidar autenticação sudo armazenada. |
| `sudo -v` | Validar autenticação sudo. |
