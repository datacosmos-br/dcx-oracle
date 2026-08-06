# Triagem Semgrep — datacosmos-br/dcx-oracle

Gerado do dump da plataforma Semgrep (deployment `datacosmos`, 2026-08-06).

Bead de rastreio: `ai-hub-t2m8.11`

## Resumo

**1 findings** — high 0, medium 1, low 0
Confiança: high 0, medium 0, low 1

| regra | achados |
|---|---|
| `bash.curl.security.curl-pipe-bash.curl-pipe-bash` | 1 |

## Findings

Coluna **Decisão** a preencher: `corrigir` / `falso-positivo` / `risco-aceito`.

| # | sev | conf | regra | arquivo | linha | Decisão |
|---|---|---|---|---|---|---|
| 1 | medium | low | `curl-pipe-bash` | `install.sh` | 166 | |

## Como triar

1. Abrir `arquivo:linha` e seguir o fluxo até o sink.
2. Classificar: **corrigir** (entrada externa alcança o sink), **falso-positivo** (registrar via `nosemgrep` ou `.semgrepignore` com justificativa), **risco-aceito** (com prazo de revisão).
3. Priorizar findings high com confidence=high.

Dados brutos: `~/semgrep-violations/by-repo/datacosmos-br__dcx-oracle.json`

