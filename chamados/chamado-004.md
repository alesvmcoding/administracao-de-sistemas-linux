
# Chamado 004 — Configuração de proprietários e permissões

## 1. Identificação

- Servidor: LAB-LINUX-01.
- Categoria: Administração Linux.
- Tipo: Configuração de acesso.
- Status documental: Reconstruído.

## 2. Vínculo com a aula

[Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-permissoes.md)

Módulos relacionados:

- Permissões Linux.
- Proprietários e grupos.

## 3. Cenário reconstruído

Configurar um diretório de monitoramento, permitindo
que os integrantes do grupo consultem relatórios,
sem autorização para modificar ou excluir os arquivos.

## 4. Requisitos

- Utilizar o usuário analista01.
- Utilizar o grupo monitoramento.
- Criar o diretório /opt/lab_monitoramento.
- Criar o arquivo relatorio.txt.
- Definir lab_user como proprietário.
- Definir monitoramento como grupo proprietário.
- Aplicar permissão 750 ao diretório.
- Aplicar permissão 640 ao arquivo.
- Validar as restrições de acesso.

## 5. Procedimento técnico de referência

    sudo mkdir -p /opt/lab_monitoramento
    sudo touch /opt/lab_monitoramento/relatorio.txt

    sudo chown lab_user:monitoramento /opt/lab_monitoramento

    sudo chown lab_user:monitoramento \
      /opt/lab_monitoramento/relatorio.txt

    sudo chmod 750 /opt/lab_monitoramento
    sudo chmod 640 /opt/lab_monitoramento/relatorio.txt

## 6. Validação da configuração

    ls -ld /opt/lab_monitoramento
    ls -l /opt/lab_monitoramento/relatorio.txt
    id analista01

Configuração esperada:

| Recurso | Proprietário | Grupo | Permissão |
|---|---|---|---|
| lab_monitoramento | lab_user | monitoramento | 750 |
| relatorio.txt | lab_user | monitoramento | 640 |

## 7. Testes de acesso

Executar como analista01:

    su - analista01
    whoami
    cd /opt/lab_monitoramento
    ls
    cat relatorio.txt

Teste de escrita:

    echo "Novo registro" >> relatorio.txt

Teste de criação:

    touch novo.txt

Teste de renomeação:

    mv relatorio.txt relatorio_novo.txt

Teste de exclusão:

    rm relatorio.txt

Os testes de alteração e exclusão devem ser realizados
somente em arquivos de laboratório descartáveis.

## 8. Resultados esperados

| Operação | Resultado esperado |
|---|---|
| Listar diretório | Permitido |
| Atravessar diretório | Permitido |
| Ler arquivo | Permitido |
| Modificar arquivo | Negado |
| Criar arquivo | Negado |
| Renomear arquivo | Negado |
| Excluir arquivo | Negado |
| Executar diretamente o arquivo | Negado |

## 9. Fundamentação técnica

### Diretório 750

- Proprietário: leitura, escrita e travessia.
- Grupo: leitura e travessia.
- Outros: sem acesso.

### Arquivo 640

- Proprietário: leitura e escrita.
- Grupo: leitura.
- Outros: sem acesso.

### Diferença entre comandos

| Comando | Finalidade |
|---|---|
| chmod | Alterar permissões |
| chown | Alterar proprietário e grupo |
| chgrp | Alterar grupo proprietário |

## 10. Troubleshooting

Caso o usuário não consiga ler o arquivo, verificar:

    id analista01
    ls -ld /opt/lab_monitoramento
    ls -l /opt/lab_monitoramento/relatorio.txt

Verificar:

- Associação ao grupo correto.
- Grupo proprietário do diretório.
- Grupo proprietário do arquivo.
- Permissão de travessia.
- Permissão de leitura.
- Necessidade de iniciar uma nova sessão após
  alterações nos grupos suplementares.

## 11. Conhecimentos relacionados

- Permissões numéricas.
- Permissões simbólicas.
- Proprietários de arquivos.
- Grupos proprietários.
- Controle de acesso.
- Validação de permissões.
- Princípio do menor privilégio.

## 12. Avaliação

Nota individual: não recuperada.

## 13. Observação documental

Este chamado foi reconstruído com base nos conteúdos
estudados durante a Aula 02.

O ambiente lab_monitoramento e o arquivo relatorio.txt
constam no histórico geral do laboratório.

A associação desse cenário ao Chamado 004 é provisória.

Os resultados apresentados são resultados esperados,
não evidências recuperadas do chamado original.

## 14. Navegação

- [Página inicial](../README.md)
- [Aula 02](../aulas/aula-02-usuarios-permissoes.md)
- [Chamado anterior](chamado-003.md)
- [Próximo chamado](chamado-005.md)
