# Base de Troubleshooting

Esta seção centraliza os cenários de diagnóstico documentados nos laboratórios e define o modelo padrão para registro de novos incidentes.

## 1. Situação documental

Nenhum incidente histórico completo (com transcrição integral de terminal do início ao fim) foi recuperado dos primeiros laboratórios. Os cenários abaixo representam problemas e correções documentados como referência técnica a partir das aulas e chamados reconstruídos ou parcialmente recuperados.

## 2. Casos documentados por tema

### 2.1. Fundamentos, rede e serviços (Aula 01)

| Problema | Causa principal | Referência |
|---|---|---|
| Comando `cat` aparentemente travado | Executado sem argumento, aguardando entrada padrão (`Ctrl+C`/`Ctrl+D`) | [Aula 01](../aulas/aula-01-fundamentos-linux.md#101-comando-cat-aparentemente-travado) |
| Sintaxe incorreta do `systemctl` | Ordem invertida (`systemctl ssh status` vs `systemctl status ssh`) | [Aula 01](../aulas/aula-01-fundamentos-linux.md#102-sintaxe-incorreta-do-systemctl) |
| Falha de acesso remoto via SSH | Serviço, porta TCP 22, rede NAT ou redirecionamento 2222→22 | [Chamado 002](../chamados/chamado-002.md#102-falha-de-conexão-ssh) |

### 2.2. Usuários, grupos e permissões (Aula 02)

| Problema | Causa principal | Referência |
|---|---|---|
| Falha de autenticação `sudo` | Diferenciar falha de credencial da ausência de privilégios | [Chamado 007](../chamados/chamado-007.md#71-falha-de-autenticação-sudo) |
| Usuário não consegue ler arquivo | Grupo proprietário incorreto apesar do usuário estar no grupo | [Chamado 006](../chamados/chamado-006.md#81-usuário-não-consegue-ler-arquivo) |
| `Permission denied` em redirecionamento | Redirecionamento `>`/`>>` no shell não herda `sudo` (usar `sudo tee`) | [Chamado 007](../chamados/chamado-007.md#72-permission-denied-durante-redirecionamento) |
| Arquivo incorreto no teste de escrita | Uso de caminho relativo em diretório diferente do esperado | [Chamado 006](../chamados/chamado-006.md#82-arquivo-incorreto-durante-teste-de-escrita) |
| Alteração de grupos não refletida | Sessão iniciada antes da alteração dos grupos suplementares | [Chamado 004](../chamados/chamado-004.md#104-alteração-de-grupos-não-reconhecida-na-sessão) |
| Parâmetro de expiração incorreto | Uso de `passwd --expiredate` no lugar de `usermod --expiredate` | [Chamado 007](../chamados/chamado-007.md#74-parâmetro-de-expiração-incorreto) |
| Consulta incorreta de sessões | Uso de `who usuario` no lugar de `who \| grep -w usuario` | [Chamado 007](../chamados/chamado-007.md#75-consulta-incorreta-de-sessões) |

## 3. Modelo padrão para novos registros

A partir do Chamado 008, todo novo caso de troubleshooting deve registrar:

1. **Sintoma e impacto observado.**
2. **Ambiente relevante** (sem segredos ou credenciais).
3. **Evidências coletadas** (comandos executados e saídas reais).
4. **Hipóteses verificadas e resultados.**
5. **Causa identificada.**
6. **Correção aplicada e validação posterior.**
7. **Aprendizado e referências.**

---

## 4. Navegação

- [Página inicial](../index.md)
- [Aula 01 — Fundamentos Linux](../aulas/aula-01-fundamentos-linux.md)
- [Aula 02 — Usuários, grupos e permissões](../aulas/aula-02-usuarios-grupos-permissoes.md)
- [Catálogo de chamados](../chamados/README.md)
- [Catálogo de comandos](../comandos/catalogo-de-comandos.md)
