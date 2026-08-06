# Triagem SonarCloud — datacosmos-br/dcx-oracle

Gerado do dump da plataforma SonarCloud (2026-08-06).

Bead de rastreio: `ai-hub-31k0.3`

## Resumo

**339 issues** — BLOCKER 0, CRITICAL 9, MAJOR 296, MINOR 34
Tipos: VULNERABILITY 4, BUG 0, CODE_SMELL 335

| regra | issues |
|---|---|
| `shelldre:S7682` | 213 |
| `shelldre:S7679` | 50 |
| `shelldre:S1192` | 26 |
| `shelldre:S1066` | 17 |
| `shelldre:S131` | 9 |
| `shelldre:S1481` | 8 |
| `shelldre:S7684` | 6 |
| `shelldre:S7677` | 6 |

## Issues

Coluna **Decisão**: `corrigir` / `falso-positivo` / `risco-aceito`.

| # | sev | tipo | regra | componente | linha | Decisão |
|---|---|---|---|---|---|---|
| 1 | CRITICAL | CODE_SMELL | `shelldre:S131` | `commands/keyring.sh` | 153 | |
| 2 | CRITICAL | CODE_SMELL | `shelldre:S131` | `commands/keyring.sh` | 178 | |
| 3 | CRITICAL | CODE_SMELL | `shelldre:S131` | `commands/keyring.sh` | 197 | |
| 4 | CRITICAL | CODE_SMELL | `shelldre:S131` | `commands/keyring.sh` | 220 | |
| 5 | CRITICAL | CODE_SMELL | `shelldre:S131` | `lib/oracle_datapump.sh` | 1352 | |
| 6 | CRITICAL | CODE_SMELL | `shelldre:S131` | `lib/oracle_rman.sh` | 194 | |
| 7 | CRITICAL | CODE_SMELL | `shelldre:S131` | `lib/oracle_rman.sh` | 270 | |
| 8 | CRITICAL | CODE_SMELL | `shelldre:S131` | `lib/oracle_rman.sh` | 532 | |
| 9 | CRITICAL | CODE_SMELL | `shelldre:S131` | `lib/oracle_rman.sh` | 593 | |
| 10 | MAJOR | CODE_SMELL | `shelldre:S7679` | `commands/migrate.sh` | 151 | |
| 11 | MAJOR | CODE_SMELL | `shelldre:S7679` | `commands/migrate.sh` | 173 | |
| 12 | MAJOR | CODE_SMELL | `shelldre:S7679` | `commands/migrate.sh` | 178 | |
| 13 | MAJOR | CODE_SMELL | `shelldre:S7679` | `commands/migrate.sh` | 203 | |
| 14 | MAJOR | CODE_SMELL | `shelldre:S7679` | `commands/restore.sh` | 799 | |
| 15 | MAJOR | CODE_SMELL | `shelldre:S7679` | `commands/restore.sh` | 885 | |
| 16 | MAJOR | CODE_SMELL | `shelldre:S1066` | `init.sh` | 50 | |
| 17 | MAJOR | CODE_SMELL | `shelldre:S7682` | `init.sh` | 60 | |
| 18 | MAJOR | CODE_SMELL | `shelldre:S7682` | `init.sh` | 70 | |
| 19 | MAJOR | VULNERABILITY | `shell:S6506` | `install.sh` | 132 | |
| 20 | MAJOR | VULNERABILITY | `shell:S6506` | `install.sh` | 134 | |
| 21 | MAJOR | VULNERABILITY | `shell:S6506` | `install.sh` | 166 | |
| 22 | MAJOR | VULNERABILITY | `shell:S6506` | `install.sh` | 168 | |
| 23 | MAJOR | CODE_SMELL | `shelldre:S1066` | `install.sh` | 257 | |
| 24 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 64 | |
| 25 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 99 | |
| 26 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 116 | |
| 27 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 125 | |
| 28 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 137 | |
| 29 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 229 | |
| 30 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 251 | |
| 31 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 361 | |
| 32 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 376 | |
| 33 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 390 | |
| 34 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 403 | |
| 35 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 433 | |
| 36 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 457 | |
| 37 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/config.sh` | 492 | |
| 38 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/config.sh` | 506 | |
| 39 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/config.sh` | 513 | |
| 40 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/config.sh` | 514 | |
| 41 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config_precedence.sh` | 167 | |
| 42 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config_precedence.sh` | 228 | |
| 43 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config_precedence.sh` | 268 | |
| 44 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/keyring.sh` | 87 | |
| 45 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/keyring.sh` | 96 | |
| 46 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/keyring.sh` | 104 | |
| 47 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/keyring.sh` | 112 | |
| 48 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/keyring.sh` | 120 | |
| 49 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/keyring.sh` | 256 | |
| 50 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/keyring.sh` | 266 | |
| 51 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/keyring.sh` | 450 | |
| 52 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/keyring.sh` | 489 | |
| 53 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/keyring.sh` | 504 | |
| 54 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/keyring.sh` | 549 | |
| 55 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/keyring.sh` | 553 | |
| 56 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/keyring.sh` | 557 | |
| 57 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 59 | |
| 58 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 63 | |
| 59 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 64 | |
| 60 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 65 | |
| 61 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 66 | |
| 62 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 67 | |
| 63 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 68 | |
| 64 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 80 | |
| 65 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 135 | |
| 66 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 152 | |
| 67 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 186 | |
| 68 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 219 | |
| 69 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 228 | |
| 70 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle.sh` | 233 | |
| 71 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 242 | |
| 72 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle.sh` | 256 | |
| 73 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_cluster.sh` | 143 | |
| 74 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_cluster.sh` | 149 | |
| 75 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_cluster.sh` | 155 | |
| 76 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/oracle_cluster.sh` | 197 | |
| 77 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/oracle_cluster.sh` | 198 | |
| 78 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/oracle_cluster.sh` | 212 | |
| 79 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_cluster.sh` | 237 | |
| 80 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/oracle_cluster.sh` | 259 | |
| 81 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/oracle_cluster.sh` | 270 | |
| 82 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/oracle_cluster.sh` | 363 | |
| 83 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_cluster.sh` | 388 | |
| 84 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_cluster.sh` | 423 | |
| 85 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_cluster.sh` | 461 | |
| 86 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_cluster.sh` | 494 | |
| 87 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_cluster.sh` | 543 | |
| 88 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 84 | |
| 89 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 93 | |
| 90 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 108 | |
| 91 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 203 | |
| 92 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 301 | |
| 93 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 317 | |
| 94 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 388 | |
| 95 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 393 | |
| 96 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 429 | |
| 97 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 446 | |
| 98 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 452 | |
| 99 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 453 | |
| 100 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 465 | |
| 101 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_config.sh` | 473 | |
| 102 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_config.sh` | 477 | |
| 103 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 517 | |
| 104 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 549 | |
| 105 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_config.sh` | 562 | |
| 106 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_config.sh` | 571 | |
| 107 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 685 | |
| 108 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 693 | |
| 109 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_config.sh` | 705 | |
| 110 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 109 | |
| 111 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 128 | |
| 112 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 152 | |
| 113 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 163 | |
| 114 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 172 | |
| 115 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 188 | |
| 116 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 201 | |
| 117 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 222 | |
| 118 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 235 | |
| 119 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 249 | |
| 120 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 258 | |
| 121 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 271 | |
| 122 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_core.sh` | 278 | |
| 123 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_core.sh` | 283 | |
| 124 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 321 | |
| 125 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 331 | |
| 126 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 401 | |
| 127 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_core.sh` | 407 | |
| 128 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 156 | |
| 129 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 212 | |
| 130 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 219 | |
| 131 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 235 | |
| 132 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 254 | |
| 133 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 311 | |
| 134 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 396 | |
| 135 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 428 | |
| 136 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 460 | |
| 137 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 470 | |
| 138 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 477 | |
| 139 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 512 | |
| 140 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 521 | |
| 141 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 563 | |
| 142 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/oracle_datapump.sh` | 576 | |
| 143 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_datapump.sh` | 1036 | |
| 144 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_datapump.sh` | 1063 | |
| 145 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 1094 | |
| 146 | MAJOR | CODE_SMELL | `shelldre:S7684` | `lib/oracle_datapump.sh` | 1112 | |
| 147 | MAJOR | CODE_SMELL | `shelldre:S7684` | `lib/oracle_datapump.sh` | 1112 | |
| 148 | MAJOR | CODE_SMELL | `shelldre:S7684` | `lib/oracle_datapump.sh` | 1112 | |
| 149 | MAJOR | CODE_SMELL | `shelldre:S7684` | `lib/oracle_datapump.sh` | 1112 | |
| 150 | MAJOR | CODE_SMELL | `shelldre:S7684` | `lib/oracle_datapump.sh` | 1112 | |
| 151 | MAJOR | CODE_SMELL | `shelldre:S7684` | `lib/oracle_datapump.sh` | 1112 | |
| 152 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_datapump.sh` | 1151 | |
| 153 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 1280 | |
| 154 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_datapump.sh` | 1506 | |
| 155 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 79 | |
| 156 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 103 | |
| 157 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 121 | |
| 158 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 148 | |
| 159 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 164 | |
| 160 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 174 | |
| 161 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 188 | |
| 162 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 194 | |
| 163 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 212 | |
| 164 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_env.sh` | 219 | |
| 165 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_env.sh` | 233 | |
| 166 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_env.sh` | 237 | |
| 167 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 294 | |
| 168 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_env.sh` | 300 | |
| 169 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_env.sh` | 303 | |
| 170 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_env.sh` | 303 | |
| 171 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_env.sh` | 307 | |
| 172 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_env.sh` | 332 | |
| 173 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 369 | |
| 174 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 383 | |
| 175 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 406 | |
| 176 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 423 | |
| 177 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_env.sh` | 450 | |
| 178 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_instance.sh` | 83 | |
| 179 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_instance.sh` | 105 | |
| 180 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_instance.sh` | 119 | |
| 181 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_instance.sh` | 178 | |
| 182 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_instance.sh` | 186 | |
| 183 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_instance.sh` | 227 | |
| 184 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_instance.sh` | 255 | |
| 185 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_instance.sh` | 280 | |
| 186 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_instance.sh` | 286 | |
| 187 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_instance.sh` | 338 | |
| 188 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_instance.sh` | 360 | |
| 189 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_instance.sh` | 365 | |
| 190 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_instance.sh` | 432 | |
| 191 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_instance.sh` | 436 | |
| 192 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/oracle_instance.sh` | 517 | |
| 193 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_instance.sh` | 554 | |
| 194 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_oci.sh` | 89 | |
| 195 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_oci.sh` | 105 | |
| 196 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_oci.sh` | 119 | |
| 197 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_oci.sh` | 132 | |
| 198 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_oci.sh` | 144 | |
| 199 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_oci.sh` | 173 | |
| 200 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_oci.sh` | 190 | |
| 201 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_oci.sh` | 245 | |
| 202 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/oracle_preflight.sh` | 258 | |
| 203 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 48 | |
| 204 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 56 | |
| 205 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 62 | |
| 206 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 80 | |
| 207 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 91 | |
| 208 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 97 | |
| 209 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 131 | |
| 210 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 178 | |
| 211 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 245 | |
| 212 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 334 | |
| 213 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 345 | |
| 214 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 353 | |
| 215 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 366 | |
| 216 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 506 | |
| 217 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 527 | |
| 218 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 555 | |
| 219 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 714 | |
| 220 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 770 | |
| 221 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 797 | |
| 222 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 849 | |
| 223 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 913 | |
| 224 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 956 | |
| 225 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_rman.sh` | 991 | |
| 226 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/oracle_rman.sh` | 1058 | |
| 227 | MAJOR | CODE_SMELL | `shelldre:S1066` | `lib/oracle_rman.sh` | 1068 | |
| 228 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/oracle_wallet.sh` | 86 | |
| 229 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 43 | |
| 230 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 53 | |
| 231 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 66 | |
| 232 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 75 | |
| 233 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 81 | |
| 234 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 95 | |
| 235 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 121 | |
| 236 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 131 | |
| 237 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 137 | |
| 238 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 144 | |
| 239 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 155 | |
| 240 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 220 | |
| 241 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 240 | |
| 242 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 255 | |
| 243 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/queue.sh` | 271 | |
| 244 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 52 | |
| 245 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 64 | |
| 246 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 72 | |
| 247 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/runtime.sh` | 73 | |
| 248 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/runtime.sh` | 73 | |
| 249 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 78 | |
| 250 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 86 | |
| 251 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/runtime.sh` | 87 | |
| 252 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 96 | |
| 253 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 102 | |
| 254 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 108 | |
| 255 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 114 | |
| 256 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 131 | |
| 257 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 137 | |
| 258 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 143 | |
| 259 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 149 | |
| 260 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 180 | |
| 261 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 198 | |
| 262 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/runtime.sh` | 199 | |
| 263 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 227 | |
| 264 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 239 | |
| 265 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/runtime.sh` | 240 | |
| 266 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 245 | |
| 267 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/runtime.sh` | 246 | |
| 268 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 251 | |
| 269 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/runtime.sh` | 252 | |
| 270 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/runtime.sh` | 252 | |
| 271 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 258 | |
| 272 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/runtime.sh` | 259 | |
| 273 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/runtime.sh` | 259 | |
| 274 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/runtime.sh` | 259 | |
| 275 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 268 | |
| 276 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 284 | |
| 277 | MAJOR | CODE_SMELL | `shelldre:S7679` | `lib/runtime.sh` | 285 | |
| 278 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 395 | |
| 279 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 412 | |
| 280 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 427 | |
| 281 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 438 | |
| 282 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/session.sh` | 61 | |
| 283 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/session.sh` | 74 | |
| 284 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/session.sh` | 102 | |
| 285 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/session.sh` | 137 | |
| 286 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/session.sh` | 144 | |
| 287 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/session.sh` | 151 | |
| 288 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/session.sh` | 158 | |
| 289 | MAJOR | CODE_SMELL | `shelldre:S7677` | `tests/lib/test_helpers.sh` | 63 | |
| 290 | MAJOR | CODE_SMELL | `shelldre:S7677` | `tests/run_all_tests.sh` | 80 | |
| 291 | MAJOR | CODE_SMELL | `shelldre:S7677` | `tests/run_all_tests.sh` | 97 | |
| 292 | MAJOR | CODE_SMELL | `shelldre:S7677` | `tests/run_all_tests.sh` | 115 | |
| 293 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_oracle_datapump_opt.sh` | 12 | |
| 294 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_oracle_datapump_opt.sh` | 13 | |
| 295 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_oracle_datapump_opt.sh` | 14 | |
| 296 | MAJOR | CODE_SMELL | `shelldre:S7677` | `tests/test_oracle_datapump_opt.sh` | 14 | |
| 297 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_oracle_datapump_opt.sh` | 15 | |
| 298 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_oracle_datapump_opt.sh` | 23 | |
| 299 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_oracle_datapump_opt.sh` | 52 | |
| 300 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_oracle_datapump_opt.sh` | 67 | |
| 301 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_oracle_wallet.sh` | 12 | |
| 302 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_oracle_wallet.sh` | 13 | |
| 303 | MAJOR | CODE_SMELL | `shelldre:S7677` | `tests/test_oracle_wallet.sh` | 13 | |
| 304 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_oracle_wallet.sh` | 20 | |
| 305 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_oracle_wallet.sh` | 45 | |
| 306 | MINOR | CODE_SMELL | `shelldre:S1192` | `commands/migrate.sh` | 796 | |
| 307 | MINOR | CODE_SMELL | `shelldre:S1192` | `commands/restore.sh` | 1031 | |
| 308 | MINOR | CODE_SMELL | `shelldre:S1192` | `commands/restore.sh` | 1049 | |
| 309 | MINOR | CODE_SMELL | `shelldre:S1192` | `commands/restore.sh` | 1049 | |
| 310 | MINOR | CODE_SMELL | `shelldre:S1192` | `commands/restore.sh` | 1103 | |
| 311 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/config.sh` | 560 | |
| 312 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/config_defaults.sh` | 147 | |
| 313 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/keyring.sh` | 425 | |
| 314 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/keyring.sh` | 446 | |
| 315 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/keyring.sh` | 457 | |
| 316 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/oracle_cluster.sh` | 229 | |
| 317 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/oracle_cluster.sh` | 231 | |
| 318 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/oracle_cluster.sh` | 500 | |
| 319 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/oracle_cluster.sh` | 503 | |
| 320 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/oracle_cluster.sh` | 511 | |
| 321 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/oracle_core.sh` | 238 | |
| 322 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/oracle_datapump.sh` | 782 | |
| 323 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/oracle_datapump.sh` | 1086 | |
| 324 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/oracle_datapump.sh` | 1177 | |
| 325 | MINOR | CODE_SMELL | `shelldre:S1481` | `lib/oracle_datapump.sh` | 1458 | |
| 326 | MINOR | CODE_SMELL | `shelldre:S1481` | `lib/oracle_datapump.sh` | 1460 | |
| 327 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/oracle_env.sh` | 400 | |
| 328 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/oracle_env.sh` | 455 | |
| 329 | MINOR | CODE_SMELL | `shelldre:S1481` | `lib/oracle_instance.sh` | 512 | |
| 330 | MINOR | CODE_SMELL | `shelldre:S1481` | `lib/oracle_preflight.sh` | 164 | |
| 331 | MINOR | CODE_SMELL | `shelldre:S1481` | `lib/oracle_rman.sh` | 405 | |
| 332 | MINOR | CODE_SMELL | `shelldre:S1481` | `lib/oracle_rman.sh` | 405 | |
| 333 | MINOR | CODE_SMELL | `shelldre:S1481` | `lib/oracle_rman.sh` | 582 | |
| 334 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/oracle_rman.sh` | 623 | |
| 335 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/oracle_rman.sh` | 625 | |
| 336 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/oracle_rman.sh` | 763 | |
| 337 | MINOR | CODE_SMELL | `shelldre:S1481` | `lib/runtime.sh` | 150 | |
| 338 | MINOR | CODE_SMELL | `shelldre:S1192` | `tests/run_all_tests.sh` | 292 | |
| 339 | MINOR | CODE_SMELL | `shelldre:S1192` | `tests/test_oracle.sh` | 274 | |

## Como triar

1. **BLOCKER e CRITICAL primeiro**, e todo VULNERABILITY independente de severidade.
2. Classificar: **corrigir**, **falso-positivo** (marcar na plataforma SonarCloud com justificativa), **risco-aceito** (com prazo).
3. CODE_SMELL em volume alto sugere padrão — corrigir a causa raiz, não issue a issue.

Dados brutos: `~/sonarqube-violations/by-repo/datacosmos-br__dcx-oracle.json`

