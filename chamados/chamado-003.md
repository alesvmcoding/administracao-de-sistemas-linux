
# Chamado 003 — Provisionamento de usuários e grupos

## 1. Identificação

- Servidor: LAB-LINUX-01.
- Categoria: Administração Linux.
- Tipo: Provisionamento de acesso.
- Status documental: Parcialmente recuperado e reconstruído.

## 2. Vínculo com a aula

[Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-permissoes.md)

Módulo relacionado: Usuários e grupos.

## 3. Cenário reconstruído

Provisionar uma conta de usuário para atividades de
monitoramento, sem conceder privilégios administrativos.

## 4. Requisitos

- Criar o usuário analista01.
- Criar o grupo monitoramento.
- Adicionar o usuário ao grupo suplementar.
- Preservar os grupos existentes.
- Não conceder privilégios sudo.
- Validar a identidade do usuário.
- Validar o diretório pessoal.
- Validar os grupos atribuídos.

## 5. Procedimento técnico de referência

    sudo adduser analista01
    sudo groupadd monitoramento
    sudo usermod -aG monitoramento analista01

## 6. Validação

    id analista01
    groups analista01
    getent passwd analista01
    getent group monitoramento

Para validar os privilégios atribuídos:

    sudo -l -U analista01

Para testar a autenticação:

    su - analista01
    whoami
    id
    pwd
    exit

## 7. Informações recuperadas do laboratório

| Informação | Resultado |
|---|---|
| Usuário | analista01 |
| UID | 1001 |
| GID principal | 1001 |
| Grupo principal | analista01 |
| Grupos suplementares | users, monitoramento |
| Diretório pessoal | /home/analista01 |
| Privilégios administrativos | Não concedidos |

## 8. Correções conceituais

### Criação de grupos

O comando groupadd cria um grupo no sistema.

Ele não adiciona automaticamente um usuário ao grupo.

### Associação de grupos

    sudo usermod -aG monitoramento analista01

O parâmetro -aG acrescenta grupos suplementares,
preservando as associações existentes.

### Diferença entre parâmetros

| Parâmetro | Finalidade |
|---|---|
| -g | Alterar grupo principal |
| -G | Definir grupos suplementares |
| -aG | Acrescentar grupos suplementares |

A utilização de -G sem -a substitui a lista de grupos
suplementares existentes.

## 9. Critérios de validação

- Usuário criado corretamente.
- Grupo criado corretamente.
- Associação ao grupo suplementar.
- Diretório pessoal disponível.
- Ausência de privilégios administrativos.
- Identidade validada.

## 10. Conhecimentos relacionados

- Administração de usuários.
- Administração de grupos.
- Identificação de UID e GID.
- Grupos principais e suplementares.
- Controle de privilégios.
- Validação de autenticação.

## 11. Avaliação

Nota do módulo de usuários e grupos: 8,50/10.

Nota individual do chamado: não recuperada.

## 12. Observação documental

Este documento foi consolidado utilizando informações
parcialmente recuperadas do laboratório da Aula 02.

A associação dessas informações ao Chamado 003 não foi
confirmada pelo enunciado original.

Os comandos representam um procedimento técnico
de referência, não uma transcrição integral do terminal.

## 13. Navegação

- [Página inicial](../README.md)
- [Aula 02](../aulas/aula-02-usuarios-permissoes.md)
- [Chamado anterior](chamado-002.md)
- [Próximo chamado](chamado-004.md)
