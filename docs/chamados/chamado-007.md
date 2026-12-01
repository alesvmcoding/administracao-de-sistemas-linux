
## Vínculo com a aula

- Aula: 02 — Usuários, grupos e permissões.
- Tipo de atividade: Laboratório prático de consolidação e validação técnica.
- Data: 30/11/2026.
- Material de referência: [Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md).
- Atividade anterior: [Chamado 006 — Provisionamento de ambiente de suporte](chamado-006.md).

### Módulos relacionados

- Módulo 01 — Identidade e privilégios.
- Módulo 02 — Usuários e grupos.
- Módulo 03 — Permissões Linux.
- Módulo 04 — Proprietários e grupos.
- Módulo 05 — Revogação de acessos.

### Objetivos técnicos

- Consolidar a diferença entre permissões de arquivos e diretórios.
- Comprovar na prática o comportamento das permissões.
- Desenvolver autonomia na execução de comandos administrativos.
- Aprimorar a capacidade de troubleshooting.
- Identificar e corrigir inconsistências nas configurações de acesso.
- Executar e validar procedimentos de revogação de acessos.
- Aprimorar o registro de evidências técnicas.
- Aplicar o princípio do menor privilégio.

### Competências desenvolvidas

- Administração de usuários e grupos.
- Autenticação e privilégios administrativos.
- Configuração de permissões.
- Configuração de proprietários.
- Manipulação de arquivos.
- Diagnóstico e correção de erros.
- Bloqueio de senhas.
- Expiração de contas.
- Revogação de grupos.
- Consulta de sessões e processos.
- Preservação de diretórios pessoais.
- Documentação de procedimentos técnicos.

### Resultados técnicos

| Etapa | Resultado observado |
|---|---|
| Provisionamento | Usuário, grupo e recursos configurados |
| Configuração de permissões | Diretório com permissão 770 e arquivo com permissão 640 |
| Teste de leitura | Permitido |
| Alteração direta do conteúdo | Negada |
| Criação de arquivos | Permitida |
| Renomeação de arquivos | Permitida |
| Exclusão de arquivos | Permitida |
| Bloqueio da senha | Realizado |
| Expiração da conta | Realizada |
| Revogação do grupo suplementar | Realizada |
| Consulta de sessões e processos | Realizada, sem registros correspondentes identificados |
| Autenticação via su | Negada |
| Diretório pessoal | Preservado |

Os resultados apresentados correspondem às verificações realizadas no ambiente de laboratório.

A negativa de autenticação via `su` não comprova, isoladamente, a revogação de todos os mecanismos de acesso.

### Consolidação dos conhecimentos

O laboratório permitiu consolidar a compreensão das permissões Linux e sua aplicação em cenários de administração de infraestrutura.

Os testes realizados demonstraram que as permissões de um arquivo e as permissões do diretório que o contém possuem responsabilidades distintas.

Foi possível observar que um usuário pode estar impedido de modificar diretamente o conteúdo de um arquivo, mas possuir autorização para renomeá-lo ou excluí-lo, dependendo das permissões atribuídas ao diretório.

Também foram trabalhados procedimentos de diagnóstico, correção de configurações, revogação de acessos e preservação de dados.

### Aplicação profissional

Os conhecimentos desenvolvidos neste laboratório podem ser aplicados em atividades como:

- Administração de servidores Linux.
- Provisionamento de acessos.
- Configuração de ambientes compartilhados.
- Investigação de incidentes relacionados a permissões.
- Troubleshooting de autenticação e autorização.
- Revogação de acessos de colaboradores.
- Segurança de infraestrutura.
- Preservação de informações para auditoria.
- Documentação de procedimentos operacionais.

### Continuidade dos estudos

Os próximos estudos serão direcionados ao gerenciamento de arquivos e diretórios, aprofundando os conhecimentos relacionados à manipulação de recursos, localização de informações e utilização de comandos administrativos.

**Próxima aula:** Aula 03 — Gerenciamento de arquivos e diretórios.
