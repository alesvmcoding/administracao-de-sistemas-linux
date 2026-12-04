# Padrões e Templates Documentais

Este documento define a estrutura canônica de todos os arquivos Markdown do repositório **Administração de Sistemas Linux**, garantindo consistência visual, navegação funcional no MkDocs Material e integridade documental.

---

## 1. Regras gerais de formatação

1. **Nomenclatura de arquivos e diretórios:**
   - Tudo em `kebab-case`, minúsculas e sem acentos ou espaços.
   - Aulas: `docs/aulas/aula-XX-tema-em-kebab-case.md` (ex.: `aula-03-arquivos-e-diretorios.md`).
   - Chamados: `docs/chamados/chamado-XXX.md` (3 dígitos com zero à esquerda, ex.: `chamado-008.md`).
2. **Início e fim de arquivo:**
   - Não iniciar arquivos com linha em branco; começar na linha 1 com `# Título` (ou chave YAML em arquivos de configuração).
   - Terminar com uma única quebra de linha final.
3. **Títulos e numeração:**
   - Título principal H1 com travessão (`—`): `# Aula XX — Título` ou `# Chamado XXX — Título`.
   - Seções principais numeradas sequencialmente (`## 1.`, `## 2.`, ...) e subseções (`### 2.1.`, `### 2.2.`, ...).
4. **Caminhos e links internos:**
   - Dentro de `docs/`, o link para a página inicial deve ser sempre `../index.md` (nunca `../README.md`).
   - No `README.md` da raiz, links apontam para `docs/...`.
   - Todos os títulos no `nav:` do `mkdocs.yml` devem corresponder aos títulos dos documentos.
5. **Formatação técnica e diagramas:**
   - Comandos, parâmetros (`-aG`), nomes de arquivos/diretórios (`/opt/lab_suporte`), permissões citadas como código (`chmod 750`) e usuários/grupos em texto corrido devem usar crases (`` ` ``).
   - Blocos de código devem sempre especificar a linguagem (`bash`, `powershell`, `text`, `mermaid`).
   - Nós Mermaid que contenham espaços, barras (`/`) ou travessões/hífens (`-`, `—`) devem usar aspas duplas: `A["Ubuntu Server — LAB-LINUX-01"]`.
6. **Integridade documental e privacidade:**
   - Nunca fabricar ou simular saídas de terminal como se fossem evidências reais.
   - Nunca publicar notas, pontuações ou resultados de avaliações pessoais na documentação pública do repositório ou do portal MkDocs (esses registros pertencem exclusivamente ao ambiente privado de estudos).
   - Diferenciar explicitamente **informações recuperadas/evidências reais** de **procedimentos técnicos de referência**.
   - Classificação única de `Status documental` para chamados:
     - `Em andamento` — atividade em execução.
     - `Documentado com evidências` — enunciado, comandos e saídas reais registrados na conclusão.
     - `Parcialmente recuperado` — parte das informações ou resultados foi recuperada, completada com procedimentos de referência.
     - `Reconstruído` — cenário e referência técnica reconstruídos retrospectivamente a partir do histórico de estudos.

---

## 2. Template de Aula (`docs/aulas/aula-XX-tema.md`)

```markdown
# Aula XX — Título da Aula

> Trilha de aprendizado: Administração de Sistemas Linux  
> Ambiente: Ubuntu Server (LAB-LINUX-01)  
> Metodologia: teoria, laboratório e simulação de chamados  
> Status: Em andamento | Concluída | Planejada

## Índice

- [1. Objetivo](#1-objetivo)
- [2. Módulo 01 — Tema](#2-módulo-01--tema)
- [3. Troubleshooting](#3-troubleshooting)
- [4. Atividades práticas](#4-atividades-práticas)
- [5. Competências desenvolvidas](#5-competências-desenvolvidas)
- [6. Evolução do aprendizado](#6-evolução-do-aprendizado)
- [7. Consolidação do aprendizado](#7-consolidação-do-aprendizado)
- [8. Observação documental](#8-observação-documental)
- [9. Próxima aula](#9-próxima-aula)
- [10. Navegação](#10-navegação)

---

## 1. Objetivo

Descrição dos objetivos da aula e lista de tópicos contemplados.

## 2. Módulo 01 — Tema

### 2.1. Conceitos

| Conceito | Descrição |
|---|---|
| Exemplo | Descrição |

### 2.2. Comandos estudados

| Comando | Finalidade |
|---|---|
| `comando` | Descrição da finalidade |

### 2.3. Exemplos práticos

```bash
comando --exemplo
```

## 3. Troubleshooting

### 3.1. Título do problema

**Sintoma**

Descrição do sintoma observado.

**Causa**

Descrição da causa.

**Diagnóstico**

```bash
comando_diagnostico
```

**Solução**

Descrição ou comando corretivo.

**Aprendizado**

Resumo da lição aprendida.

**Referência:** [Chamado XXX](../chamados/chamado-XXX.md).

## 4. Atividades práticas

| Chamado | Cenário técnico | Documentação |
|---|---|---|
| XXX | Descrição resumida | [Consultar](../chamados/chamado-XXX.md) |

### 4.1. Chamado XXX — Título

Resumo do cenário e conhecimentos relacionados.

## 5. Competências desenvolvidas

- [x] Competência 1.
- [x] Competência 2.

## 6. Evolução do aprendizado

### 6.1. Conhecimentos iniciais
### 6.2. Dificuldades identificadas
### 6.3. Ações de desenvolvimento
### 6.4. Evolução observada

| Conhecimento | Evolução |
|---|---|
| Tema | Evolução observada |

## 7. Consolidação do aprendizado

Síntese final dos conceitos consolidados.

## 8. Observação documental

Registro sobre origem das informações e integridade documental.

## 9. Próxima aula

Descrição da transição para a etapa seguinte.

**Próxima aula:** [Aula YY — Título](aula-YY-tema.md)

---

## 10. Navegação

- [Página inicial](../index.md)
- [Aula anterior — Título](aula-WW-tema.md)
- [Chamado XXX](../chamados/chamado-XXX.md)
- [Próxima aula — Título](aula-YY-tema.md)
```

---

## 3. Template de Chamado (`docs/chamados/chamado-XXX.md`)

```markdown
# Chamado XXX — Título do Chamado

## 1. Identificação

- Servidor: LAB-LINUX-01.
- Categoria: Administração Linux.
- Tipo: Tipo da atividade.
- Data: DD/MM/AAAA (quando disponível).
- Status documental: Documentado com evidências | Parcialmente recuperado | Reconstruído.

## 2. Vínculo com a aula

[Aula XX — Título](../aulas/aula-XX-tema.md)

**Módulos relacionados:**

- Módulo XX — Nome do módulo.

## 3. Cenário

Descrição do contexto da solicitação ou incidente.

## 4. Requisitos

- Requisito 1.
- Requisito 2.

## 5. Procedimento técnico de referência

### 5.1. Etapa 1

```bash
comando
```

### 5.2. Finalidade dos comandos

| Comando | Finalidade |
|---|---|
| `comando` | Descrição |

### 5.3. Fluxo do atendimento

```mermaid
flowchart TD
    A["Início"] --> B["Execução"]
    B --> C["Validação"]
```

## 6. Validação

Comandos e resultados esperados para validar a entrega.

## 7. Informações recuperadas

| Informação | Registro |
|---|---|
| Item | Valor observado/recuperado |

*(Em chamados novos documentados na conclusão, substituir ou complementar com seção de **Evidências técnicas** contendo saídas reais sanitizadas, sem credenciais.)*

## 8. Troubleshooting

### 8.1. Situação ou erro encontrado

**Sintoma**

Descrição.

**Diagnóstico**

```bash
comando
```

**Solução / Orientação técnica**

Descrição.

**Aprendizado**

Descrição.

## 9. Critérios de validação técnica

| Requisito | Resultado esperado |
|---|---|
| Item verificado | Resultado esperado |

## 10. Conhecimentos relacionados

- Tópico 1.
- Tópico 2.

## 11. Aprendizados técnicos

### 11.1. Evolução do conhecimento

| Conhecimento | Aprendizado |
|---|---|
| Tema | Aprendizado |

### 11.2. Aplicação em ambientes corporativos

- Aplicação 1.

### 11.3. Boas práticas

- Boa prática 1.

## 12. Observação documental

Registro sobre origem dos dados (evidências reais, recuperação parcial ou reconstrução educacional).

---

## 13. Navegação

- [Página inicial](../index.md)
- [Aula XX — Título](../aulas/aula-XX-tema.md)
- [Catálogo de chamados](README.md)
- [Chamado anterior — WWW](chamado-WWW.md)
- [Próximo chamado — YYY](chamado-YYY.md)
```

---

## 4. Template de Troubleshooting (`docs/troubleshooting/README.md`)

1. **Sintoma e impacto observado.**
2. **Ambiente relevante** (sem segredos/credenciais).
3. **Evidências coletadas** (comandos e saídas reais ou referência documental).
4. **Hipóteses verificadas e resultados.**
5. **Causa identificada.**
6. **Correção aplicada e validação posterior.**
7. **Aprendizado e referências.**
