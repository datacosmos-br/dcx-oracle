# Triagem Semgrep — datacosmos-br/dcx-oracle

Gerado do dump da plataforma Semgrep (deployment `datacosmos`, 2026-08-06).

Bead: `ai-hub-t2m8.11`

## Resumo

**1 findings** — high 0, medium 1, low 0
Confiança: high 0, medium 0, low 1

| regra | achados |
|---|---|
| `bash.curl.security.curl-pipe-bash.curl-pipe-bash` | 1 |

## Como usar

Cada finding traz a **mensagem completa da regra** (o Semgrep descreve o problema e frequentemente o fix), o **código real** (linha `>>>`), classe de vulnerabilidade, CWE/OWASP.
**Decisão**: `corrigir` / `falso-positivo` (`nosemgrep` ou `.semgrepignore` com justificativa) / `risco-aceito`. Priorizar high com confidence=high.

## Findings

### 1 · 🟡 MEDIUM · conf low · `bash.curl.security.curl-pipe-bash.curl-pipe-bash`
**Classe**: Code Injection · **Local**: `install.sh:166`

> Data is being piped into `bash` from a `curl` command. An attacker with control of the server in the `curl` command could inject malicious code into the pipe, resulting in a system compromise. Avoid piping untrusted data into `bash` or any other shell if you can. If you must do this, consider checking the SHA sum of the content returned by the server to verify its integrity.

```bash
      162          _info "dcx not found, installing dcx first..."
      163          echo ""
      164  
      165          if command -v curl &>/dev/null; then
>>>   166              curl -fsSL "$DCX_INSTALL_URL" | bash
      167          elif command -v wget &>/dev/null; then
      168              wget -qO- "$DCX_INSTALL_URL" | bash
      169          fi
      170  
```

**Decisão**: 

