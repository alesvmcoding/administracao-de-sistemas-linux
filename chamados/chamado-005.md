
# Chamado 005 — Revogação de acessos de usuário

## 1. Identificação

- Servidor: LAB-LINUX-01.
- Categoria: Administração de acessos.
- Tipo: Desprovisionamento de usuário.
- Status documental: Reconstruído.

## 2. Vínculo com a aula

[Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-permissoes.md)

Módulo relacionado: Revogação de acessos.

## 3. Cenário reconstruído

Revogar os acessos do usuário analista01 ao servidor
Linux, preservando seus arquivos para possíveis auditorias
e continuidade das atividades operacionais.

## 4. Requisitos

- Bloquear a senha do usuário.
- Expirar a conta.
- Remover o grupo suplementar monitoramento.
- Validar o bloqueio da senha.
- Validar a expiração da conta.
- Validar a remoção do grupo.
- Verificar sessões registradas.
- Verificar processos ativos.
- Testar a autenticação.
- Preservar o diretório pessoal.

## 5. Levantamento inicial

    id analista01
    groups analista01
    sudo passwd -S analista01
    sudo chage -l analista01
    who
    pgrep -a -u analista01

## 6. Bloqueio da senha

    sudo passwd -l analista01

Validação:

    sudo passwd -S analista01

Estados possíveis:

| Estado | Significado |
|---|---|
| P | Senha configurada |
| L | Senha bloqueada |
| NP | Sem senha |

Resultado esperado: L.

## 7. Expiração da conta

    sudo usermod --expiredate 1 analista01

Validação:

    sudo chage -l analista01

Resultado esperado: conta expirada em 02/01/1970.

O bloqueio da senha e a expiração da conta são
procedimentos diferentes.

## 8. Revogação de grupos

    sudo gpasswd -d analista01 monitoramento

Validação:

    groups analista01
    id analista01

Resultado esperado: ausência do grupo monitoramento.

## 9. Verificação de sessões

    who
    who | grep -w analista01

A ausência de resultados indica que não foram encontradas
sessões correspondentes nos registros consultados.

Essa verificação não garante a inexistência de todos
os tipos de sessão ou conexão.

## 10. Verificação de processos

    pgrep -a -u analista01

Caso sejam encontrados processos, avaliar sua finalidade
e impacto antes de qualquer encerramento.

Não finalizar processos indiscriminadamente.

## 11. Validação de autenticação

Executar a partir de um usuário não privilegiado:

    su - analista01

Resultado esperado:

    su: Authentication failure

O teste não comprova isoladamente a revogação de todos
os mecanismos de autenticação.

## 12. Preservação de dados

    ls -ld /home/analista01

O diretório pessoal deve permanecer disponível para
preservação dos dados.

Não executar:

    sudo userdel -r analista01

Esse comando solicita a remoção da conta e de seu
diretório pessoal.

## 13. Cuidados adicionais

O bloqueio da senha não garante a revogação de todos
os mecanismos de acesso.

Em ambientes corporativos, avaliar também:

- Chaves SSH.
- Sessões existentes.
- Processos ativos.
- Credenciais externas.
- Grupos adicionais.
- Integrações com aplicações.
- Contas em serviços externos.
- Políticas de retenção de dados.

## 14. Checklist de validação

| Verificação | Resultado esperado |
|---|---|
| Senha | Bloqueada |
| Conta | Expirada |
| Grupo monitoramento | Removido |
| Sessões registradas | Verificadas |
| Processos | Verificados |
| Autenticação via su | Negada |
| Diretório pessoal | Preservado |

## 15. Informações recuperadas

O histórico geral da Aula 02 registra atividades
de bloqueio e expiração da conta analista01.

Também registra uma tentativa de autenticação via su
sem sucesso após o bloqueio.

Não foi recuperada a transcrição integral do chamado.

## 16. Conhecimentos relacionados

- Gestão do ciclo de vida de usuários.
- Revogação de acessos.
- Bloqueio de senhas.
- Expiração de contas.
- Remoção de grupos.
- Validação de autenticação.
- Consulta de sessões e processos.
- Preservação de dados.
- Boas práticas de offboarding.

## 17. Avaliação

Nota individual: não recuperada.

## 18. Observação documental

Este chamado foi reconstruído retrospectivamente com base
nos conteúdos estudados durante a Aula 02.

A associação desse cenário ao Chamado 005 é provisória.

Os procedimentos apresentados possuem finalidade
educacional e não representam uma transcrição literal
das atividades executadas.

Não foram atribuídas notas individuais nem inseridas
evidências de terminal sem comprovação.

## 19. Navegação

- [Página inicial](../README.md)
- [Aula 02](../aulas/aula-02-usuarios-permissoes.md)
- [Chamado anterior](chamado-004.md)
- [Próximo chamado](chamado-006.md)
