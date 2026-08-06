# Triagem SonarCloud — datacosmos-br/dcx-oracle

Gerado do dump da plataforma SonarCloud (2026-08-06).

Bead: `ai-hub-31k0.3`

## Resumo

**339 issues** — BLOCKER 0, CRITICAL 9, MAJOR 296, MINOR 34
Tipos: VULNERABILITY 4, BUG 0, CODE_SMELL 335 · **Debt total: 1130min**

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
| `shell:S6506` | 4 |

## Como usar

Cada issue traz a **mensagem do SonarQube** (descreve o problema e o impacto), o **código real** (linha `>>>`), o tipo e o effort estimado.
**Decisão**: `corrigir` / `falso-positivo` (marcar na plataforma com justificativa) / `risco-aceito`. Ordem: BLOCKER → CRITICAL → VULNERABILITY → MAJOR. CODE_SMELL em volume pede correção de padrão.

## Issues

### 1 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `commands/keyring.sh:153` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      149          read -rs value
      150          echo
      151      fi
      152  
>>>   153      case "$BACKEND" in
      154          secret-tool)
      155              echo -n "$value" | secret-tool store --label="$key" service "$SERVICE_NAME" username "$key"
      156              ;;
      157          keyring)
```

**Decisão**: 

### 2 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `commands/keyring.sh:178` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      174  
      175  keyring_get() {
      176      local key="$1"
      177  
>>>   178      case "$BACKEND" in
      179          secret-tool)
      180              secret-tool lookup service "$SERVICE_NAME" username "$key" 2>/dev/null
      181              ;;
      182          keyring)
```

**Decisão**: 

### 3 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `commands/keyring.sh:197` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      193  
      194  keyring_delete() {
      195      local key="$1"
      196  
>>>   197      case "$BACKEND" in
      198          secret-tool)
      199              secret-tool clear service "$SERVICE_NAME" username "$key" 2>/dev/null || true
      200              ;;
      201          keyring)
```

**Decisão**: 

### 4 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `commands/keyring.sh:220` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      216  keyring_list() {
      217      echo "Stored credentials (service: $SERVICE_NAME, backend: $BACKEND):"
      218      echo
      219  
>>>   220      case "$BACKEND" in
      221          secret-tool)
      222              # secret-tool doesn't have a list command, so we show a note
      223              echo "  (secret-tool does not support listing - use GNOME Keyring app)"
      224              ;;
```

**Decisão**: 

### 5 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `lib/oracle_datapump.sh:1352` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
     1348  		# Skip comments and empty lines
     1349  		[[ "$key" =~ ^# ]] && continue
     1350  		[[ -z "$key" ]] && continue
     1351  
>>>  1352  		case "$key" in
     1353  		TABLES)
     1354  			echo "TABLES=${value}"
     1355  			;;
     1356  		CONTENT)
```

**Decisão**: 

### 6 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `lib/oracle_rman.sh:194` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      190  
      191      local backupset_count=0 datafile_copy_count=0 archivelog_count=0 backup_redolog_count=0
      192  
      193      while IFS='|' read -r label count; do
>>>   194          case "${label}" in
      195              BACKUPSET_COUNT)      backupset_count="${count//[^0-9]/}" ;;
      196              DATAFILE_COPY_COUNT)  datafile_copy_count="${count//[^0-9]/}" ;;
      197              ARCHIVELOG_COUNT)     archivelog_count="${count//[^0-9]/}" ;;
      198              BACKUP_REDOLOG_COUNT) backup_redolog_count="${count//[^0-9]/}" ;;
```

**Decisão**: 

### 7 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `lib/oracle_rman.sh:270` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      266  
      267      local df_count=0 tf_count=0 rl_count=0
      268  
      269      while IFS='|' read -r id path thread || [[ -n "${id}" ]]; do
>>>   270          case "${id}" in
      271              "--DATAFILES--") section="DF"; continue ;;
      272              "--TEMPFILES--") section="TF"; continue ;;
      273              "--REDO--")      section="RL"; continue ;;
      274          esac
```

**Decisão**: 

### 8 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `lib/oracle_rman.sh:532` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      528      if [[ ${#_RMAN_TRANS_KEYS[@]} -eq 0 ]]; then oracle_rman_init_transformation; fi
      529      
      530      local df=0 tf=0 rl=0
      531      for key in "${_RMAN_TRANS_KEYS[@]}"; do
>>>   532          case "${_RMAN_TRANS_TYPE[$key]}" in
      533              "DF") ((df++)) || true ;;
      534              "TF") ((tf++)) || true ;;
      535              "RL") ((rl++)) || true ;;
      536          esac
```

**Decisão**: 

### 9 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `lib/oracle_rman.sh:593` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      589      window_data=$(echo "${window_data}" | grep -E '^(BKP_WINDOW|ARCH_WINDOW)\|' || true)
      590  
      591      local bkp_min="" bkp_max="" arch_min="" arch_max=""
      592      while IFS='|' read -r label min_time max_time; do
>>>   593          case "${label}" in
      594              BKP_WINDOW)  bkp_min="${min_time}"; bkp_max="${max_time}" ;;
      595              ARCH_WINDOW) arch_min="${min_time}"; arch_max="${max_time}" ;;
      596          esac
      597      done <<< "${window_data}"
```

**Decisão**: 

### 10 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `commands/migrate.sh:151` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      147  }
      148  
      149  mig_parse_arguments() {
      150  	while [[ $# -gt 0 ]]; do
>>>   151  		case $1 in
      152  		--no-scn)
      153  			USE_FLASHBACK_SCN=0
      154  			shift
      155  			;;
```

**Decisão**: 

### 11 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `commands/migrate.sh:173` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      169  			OPTIMIZE=1
      170  			shift
      171  			;;
      172  		--max-concurrent)
>>>   173  			[[ $# -lt 2 ]] && die "Option $1 requires an argument"
      174  			MAX_CONCURRENT_PROCESSES="${2?ERROR: --max-concurrent requires value}"
      175  			shift 2
      176  			;;
      177  		--parallel)
```

**Decisão**: 

### 12 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `commands/migrate.sh:178` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      174  			MAX_CONCURRENT_PROCESSES="${2?ERROR: --max-concurrent requires value}"
      175  			shift 2
      176  			;;
      177  		--parallel)
>>>   178  			[[ $# -lt 2 ]] && die "Option $1 requires an argument"
      179  			DP_PARALLEL_DEGREE="${2?ERROR: --parallel requires value}"
      180  			shift 2
      181  			;;
      182  		--keep-dumpfiles)
```

**Decisão**: 

### 13 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `commands/migrate.sh:203` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      199  		--help | -h)
      200  			mig_show_help
      201  			;;
      202  		*)
>>>   203  			die "Unknown parameter: $1. Use --help for options."
      204  			;;
      205  		esac
      206  	done
      207  }
```

**Decisão**: 

### 14 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `commands/restore.sh:799` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      795  # ARGUMENT PARSING
      796  #===============================================================================
      797  parse_args() {
      798      while [[ $# -gt 0 ]]; do
>>>   799          case "$1" in
      800              --continue|-c)
      801                  CONTINUE_MODE=1
      802                  shift
      803                  ;;
```

**Decisão**: 

### 15 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `commands/restore.sh:885` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      881  EOF
      882                  exit 0
      883                  ;;
      884              *)
>>>   885                  die "Unknown option: $1. Use --help for usage."
      886                  ;;
      887          esac
      888      done
      889  }
```

**Decisão**: 

### 16 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `init.sh:50` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
       46  
       47  # Load plugin defaults if available
       48  if [[ -f "${DCX_ORACLE_ETC_DIR}/defaults.yaml" ]]; then
       49      # Use DCX's yq if available for YAML parsing
>>>    50      if command -v yq &>/dev/null || [[ -x "${DC_BIN_DIR:-}/yq" ]]; then
       51          : # Config will be loaded via oracle_env module
       52      fi
       53  fi
       54  
```

**Decisão**: 

### 17 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `init.sh:60` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       56  # PLUGIN INFO
       57  #===============================================================================
       58  
       59  # Plugin version (for dcx plugin list)
>>>    60  dcx_oracle_version() {
       61      local version_file="${DCX_ORACLE_PLUGIN_DIR}/VERSION"
       62      if [[ -f "$version_file" ]]; then
       63          cat "$version_file"
       64      else
```

**Decisão**: 

### 18 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `init.sh:70` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       66      fi
       67  }
       68  
       69  # Plugin info (for dcx plugin info oracle)
>>>    70  dcx_oracle_info() {
       71      echo "DCX Oracle Plugin v$(dcx_oracle_version)"
       72      echo ""
       73      echo "Commands:"
       74      echo "  dcx oracle restore     RMAN restore/clone from backup"
```

**Decisão**: 

### 19 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `install.sh:132` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      128      local api_url="https://api.github.com/repos/${REPO}/releases/latest"
      129      local response=""
      130  
      131      if command -v curl &>/dev/null; then
>>>   132          response=$(curl -fsSL "$api_url" 2>/dev/null) || true
      133      elif command -v wget &>/dev/null; then
      134          response=$(wget -qO- "$api_url" 2>/dev/null) || true
      135      fi
      136  
```

**Decisão**: 

### 20 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `install.sh:134` · **Effort**: 30min

> Not disabling redirects might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      130  
      131      if command -v curl &>/dev/null; then
      132          response=$(curl -fsSL "$api_url" 2>/dev/null) || true
      133      elif command -v wget &>/dev/null; then
>>>   134          response=$(wget -qO- "$api_url" 2>/dev/null) || true
      135      fi
      136  
      137      if [[ -n "$response" ]]; then
      138          echo "$response" | grep '"tag_name"' | sed 's/.*"v\([^"]*\)".*/\1/' || true
```

**Decisão**: 

### 21 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `install.sh:166` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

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

### 22 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `install.sh:168` · **Effort**: 30min

> Not disabling redirects might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      164  
      165          if command -v curl &>/dev/null; then
      166              curl -fsSL "$DCX_INSTALL_URL" | bash
      167          elif command -v wget &>/dev/null; then
>>>   168              wget -qO- "$DCX_INSTALL_URL" | bash
      169          fi
      170  
      171          echo ""
      172          _info "Continuing with oracle plugin installation..."
```

**Decisão**: 

### 23 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `install.sh:257` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      253  echo ""
      254  
      255  # Verify dcx can see the plugin
      256  if command -v dcx &>/dev/null; then
>>>   257      if dcx plugin list 2>/dev/null | grep -q oracle; then
      258          _log "Plugin registered with dcx"
      259      fi
      260  fi
```

**Decisão**: 

### 24 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:64` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       60  #===============================================================================
       61  
       62  # config_load - Load key=value configuration file
       63  # Usage: config_load "/etc/myapp/config.conf"
>>>    64  config_load() {
       65      local config_file="$1"
       66      local respect_env="${2:-0}"  # If 1, don't override existing env vars
       67      [[ -f "${config_file}" ]] || die "Config not found: ${config_file}"
       68  
```

**Decisão**: 

### 25 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:99` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       95  }
       96  
       97  # config_load_with_defaults - Load config with defaults validation
       98  # Usage: config_load_with_defaults "/path/config.conf" "VAR1=default1" "VAR2=default2"
>>>    99  config_load_with_defaults() {
      100      local config_file="$1"; shift
      101  
      102      # Set defaults first
      103      local kv key val
```

**Decisão**: 

### 26 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:116` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      112  }
      113  
      114  # runtime_require_vars - Validate required variables are set
      115  # Usage: runtime_require_vars "DB_USER" "DB_PASSWORD" "DB_HOST"
>>>   116  runtime_require_vars() {
      117      local var
      118      for var in "$@"; do
      119          [[ -n "${!var:-}" ]] || die "Required variable not set: ${var}"
      120      done
```

**Decisão**: 

### 27 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:125` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      121  }
      122  
      123  # runtime_set_default - Set variable if not already set
      124  # Usage: runtime_set_default "VAR" "default_value"
>>>   125  runtime_set_default() {
      126      local var="$1" default="$2"
      127      [[ -z "${!var:-}" ]] && export "${var}=${default}" || true
      128  }
      129  
```

**Decisão**: 

### 28 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:137` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      133  
      134  # config_load_hierarchical - Load configuration hierarchically
      135  # Usage: config_load_hierarchical "app_name" ["/etc/app.conf"] ["./config/app.conf"]
      136  # Order: defaults -> global -> local -> env vars (env vars have final precedence)
>>>   137  config_load_hierarchical() {
      138      local app_name="$1"
      139      local global_config="${2:-/etc/${app_name}.conf}"
      140      local local_config="${3:-./config/${app_name}.conf}"
      141      
```

**Decisão**: 

### 29 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:229` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      225  }
      226  
      227  # config_load_with_profile - Load config with automatic profile detection
      228  # Usage: config_load_with_profile "app_name" "/path/to/config"
>>>   229  config_load_with_profile() {
      230      local app_name="$1"
      231      local config_base="${2:-./config}"
      232      
      233      # Detect profile
```

**Decisão**: 

### 30 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:251` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      247  
      248  # config_register_schema - Register schema for a configuration variable
      249  # Usage: config_register_schema "VAR_NAME" "type" "required" "default" "allowed_values"
      250  # Types: string, int, uint, bool, enum, path, url
>>>   251  config_register_schema() {
      252      local _schema_var="$1"
      253      local _schema_type="$2"
      254      local _schema_required="${3:-0}"
      255      local _schema_default="${4:-}"
```

**Decisão**: 

### 31 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:361` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      357  #===============================================================================
      358  
      359  # config_print - Print configuration variables
      360  # Usage: config_print "DB_USER" "DB_HOST" "DB_PORT"
>>>   361  config_print() {
      362      echo
      363      echo "==================== Configuration ===================="
      364      local var
      365      for var in "$@"; do
```

**Decisão**: 

### 32 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:376` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      372  }
      373  
      374  # config_log_loaded - Log all loaded configuration files
      375  # Usage: config_log_loaded
>>>   376  config_log_loaded() {
      377      if [[ ${#CONFIG_LOADED_FILES[@]} -gt 0 ]]; then
      378          log "Configuration files loaded:"
      379          local file
      380          for file in "${CONFIG_LOADED_FILES[@]}"; do
```

**Decisão**: 

### 33 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:390` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      386  }
      387  
      388  # config_print_sources - Print source of each configuration variable
      389  # Usage: config_print_sources "VAR1" "VAR2"
>>>   390  config_print_sources() {
      391      echo
      392      echo "==================== Config Sources ===================="
      393      local var
      394      for var in "$@"; do
```

**Decisão**: 

### 34 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:403` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      399  }
      400  
      401  # config_print_schema - Print registered schema
      402  # Usage: config_print_schema
>>>   403  config_print_schema() {
      404      echo
      405      echo "==================== Config Schema ===================="
      406      local var
      407      for var in "${!CONFIG_SCHEMA[@]}"; do
```

**Decisão**: 

### 35 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:433` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      429  # SECTION 6: Environment Detection (Backward Compatible)
      430  #===============================================================================
      431  
      432  # runtime_detect_script_dir - Get directory of calling script
>>>   433  runtime_detect_script_dir() {
      434      cd "$(dirname "${BASH_SOURCE[1]}")" && pwd
      435  }
      436  
      437  # runtime_detect_project_root - Find project root (looks for marker files)
```

**Decisão**: 

### 36 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:457` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      453  # SECTION 7: Legacy Functions (Backward Compatible)
      454  #===============================================================================
      455  
      456  # runtime_export_vars - Export variables to environment
>>>   457  runtime_export_vars() {
      458      local kv key val
      459      for kv in "$@"; do
      460          key="${kv%%=*}"
      461          val="${kv#*=}"
```

**Decisão**: 

### 37 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/config.sh:492` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      488  
      489      # 1. Check for Oracle Wallet
      490      local wallet_dir="${WALLET_BASE:-$HOME/.wallets}/${env}"
      491      if type -t oracle_sql_wallet_exists &>/dev/null && oracle_sql_wallet_exists "${wallet_dir}"; then
>>>   492          if type -t oracle_sql_set_wallet_connection &>/dev/null; then
      493              local tns="${DB_TNS_ALIAS:-${env}}"
      494              oracle_sql_set_wallet_connection "${tns}" "${wallet_dir}"
      495              source="wallet"
      496              log_success "Credentials loaded from wallet: ${wallet_dir}"
```

**Decisão**: 

### 38 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/config.sh:506` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      502      # 2. Try keyring
      503      if type -t keyring_is_open &>/dev/null; then
      504          # Try to open keyring if not already open
      505          if ! keyring_is_open; then
>>>   506              if type -t keyring_open &>/dev/null; then
      507                  log_debug "Attempting to open keyring..."
      508                  keyring_open 2>/dev/null || true
      509              fi
      510          fi
```

**Decisão**: 

### 39 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/config.sh:513` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      509              fi
      510          fi
      511  
      512          if keyring_is_open; then
>>>   513              if type -t keyring_env_export &>/dev/null; then
      514                  if keyring_env_export "${env}" 2>/dev/null; then
      515                      source="keyring"
      516                      log_success "Credentials loaded from keyring: ${env}"
      517                      report_track_item "ok" "Credentials" "keyring (${env})"
```

**Decisão**: 

### 40 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/config.sh:514` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      510          fi
      511  
      512          if keyring_is_open; then
      513              if type -t keyring_env_export &>/dev/null; then
>>>   514                  if keyring_env_export "${env}" 2>/dev/null; then
      515                      source="keyring"
      516                      log_success "Credentials loaded from keyring: ${env}"
      517                      report_track_item "ok" "Credentials" "keyring (${env})"
      518                      return 0
```

**Decisão**: 

### 41 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config_precedence.sh:167` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      163  # FUNCTION: config_get_or_die
      164  # PURPOSE: Wrapper around config_resolve that dies on missing value
      165  # USAGE: ORACLE_PASSWORD=$(config_get_or_die ORACLE_PASSWORD)
      166  #===============================================================================
>>>   167  config_get_or_die() {
      168  	local varname="$1"
      169  	local result
      170  
      171  	result=$(config_resolve "$varname") || {
```

**Decisão**: 

### 42 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config_precedence.sh:228` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      224  # FUNCTION: config_load_precedence_chain
      225  # PURPOSE: Initialize all configuration caches from precedence chain
      226  # MUST be called once at startup before accessing config
      227  #===============================================================================
>>>   228  config_load_precedence_chain() {
      229  	log_debug "Loading configuration from precedence chain..."
      230  
      231  	declare -gA _DEFAULTS_CONFIG_CACHE
      232  	declare -gA _GLOBAL_CONFIG_CACHE
```

**Decisão**: 

### 43 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config_precedence.sh:268` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      264  # FUNCTION: config_debug_sources
      265  # PURPOSE: Print where each configuration variable came from
      266  # Useful for debugging configuration issues
      267  #===============================================================================
>>>   268  config_debug_sources() {
      269  	log_info "Configuration Sources (for debugging):"
      270  	local var source
      271  	for var in "${!CONFIG_SOURCE_MAP[@]}"; do
      272  		source="${CONFIG_SOURCE_MAP[$var]}"
```

**Decisão**: 

### 44 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:87` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       83  
       84  # _keyring_derive_key - Derive encryption key from master password
       85  # Usage: _keyring_derive_key "password" "salt"
       86  # Returns: Base64 encoded key via stdout
>>>    87  _keyring_derive_key() {
       88      local password="$1" salt="$2"
       89      # Use PBKDF2-like derivation via openssl
       90      echo -n "${password}${salt}" | openssl dgst -sha256 -binary | base64
       91  }
```

**Decisão**: 

### 45 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:96` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       92  
       93  # _keyring_encrypt - Encrypt data with AES-256-CBC
       94  # Usage: echo "data" | _keyring_encrypt "key"
       95  # Returns: Base64 encoded encrypted data via stdout
>>>    96  _keyring_encrypt() {
       97      local key="$1"
       98      openssl enc -aes-256-cbc -pbkdf2 -iter 100000 -salt -base64 -pass "pass:${key}"
       99  }
      100  
```

**Decisão**: 

### 46 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:104` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      100  
      101  # _keyring_decrypt - Decrypt data with AES-256-CBC
      102  # Usage: echo "encrypted_base64" | _keyring_decrypt "key"
      103  # Returns: Decrypted data via stdout
>>>   104  _keyring_decrypt() {
      105      local key="$1"
      106      openssl enc -aes-256-cbc -pbkdf2 -iter 100000 -d -base64 -pass "pass:${key}" 2>/dev/null
      107  }
      108  
```

**Decisão**: 

### 47 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:112` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      108  
      109  # _keyring_encrypt_value - Encrypt a single value
      110  # Usage: _keyring_encrypt_value "value"
      111  # Returns: Base64 encoded encrypted value
>>>   112  _keyring_encrypt_value() {
      113      local value="$1"
      114      echo -n "${value}" | _keyring_encrypt "${_KEYRING_MASTER_KEY}"
      115  }
      116  
```

**Decisão**: 

### 48 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:120` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      116  
      117  # _keyring_decrypt_value - Decrypt a single value
      118  # Usage: _keyring_decrypt_value "encrypted_base64"
      119  # Returns: Decrypted value
>>>   120  _keyring_decrypt_value() {
      121      local encrypted="$1"
      122      echo "${encrypted}" | _keyring_decrypt "${_KEYRING_MASTER_KEY}"
      123  }
      124  
```

**Decisão**: 

### 49 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:256` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      252  }
      253  
      254  # keyring_close - Close keyring and clear from memory
      255  # Usage: keyring_close
>>>   256  keyring_close() {
      257      _KEYRING_DATA=""
      258      _KEYRING_MASTER_KEY=""
      259      _KEYRING_OPEN=0
      260      log_debug "Keyring closed"
```

**Decisão**: 

### 50 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:266` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      262  
      263  # keyring_is_open - Check if keyring is open
      264  # Usage: keyring_is_open && echo "open"
      265  # Returns: 0 if open, 1 if closed
>>>   266  keyring_is_open() {
      267      [[ ${_KEYRING_OPEN} -eq 1 ]]
      268  }
      269  
      270  # keyring_save - Save keyring to file
```

**Decisão**: 

### 51 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/keyring.sh:450` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      446      rt_assert_nonempty "env_name" "${env_name}"
      447  
      448      if ! keyring_is_open; then
      449          # Try to open
>>>   450          if ! keyring_open; then
      451              return 1
      452          fi
      453      fi
      454  
```

**Decisão**: 

### 52 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:489` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      485  
      486  # keyring_prompt_secret - Prompt for secret (does not echo, ignores AUTO_YES)
      487  # Usage: keyring_prompt_secret "varname" "prompt"
      488  # Returns: Sets variable with name $varname
>>>   489  keyring_prompt_secret() {
      490      local varname="$1" prompt="$2"
      491  
      492      # ALWAYS prompt for secrets, even with AUTO_YES
      493      echo -n "${prompt}: " >&2
```

**Decisão**: 

### 53 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:504` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      500  
      501  # keyring_prompt_value - Prompt for value with default
      502  # Usage: keyring_prompt_value "varname" "prompt" ["default"]
      503  # Returns: Sets variable with name $varname
>>>   504  keyring_prompt_value() {
      505      local varname="$1" prompt="$2" default="${3:-}"
      506  
      507      if [[ -n "${default}" ]]; then
      508          echo -n "${prompt} [${default}]: " >&2
```

**Decisão**: 

### 54 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:549` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      545  # SECTION 5: Report Integration (Graceful NO-OP)
      546  #===============================================================================
      547  
      548  # Wrapper functions that gracefully handle missing report.sh
>>>   549  report_track_step() {
      550      type -t report_step &>/dev/null && report_step "$@" || true
      551  }
      552  
      553  report_track_item() {
```

**Decisão**: 

### 55 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:553` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      549  report_track_step() {
      550      type -t report_step &>/dev/null && report_step "$@" || true
      551  }
      552  
>>>   553  report_track_item() {
      554      type -t report_item &>/dev/null && report_item "$@" || true
      555  }
      556  
      557  report_track_metric() {
```

**Decisão**: 

### 56 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:557` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      553  report_track_item() {
      554      type -t report_item &>/dev/null && report_item "$@" || true
      555  }
      556  
>>>   557  report_track_metric() {
      558      type -t report_metric &>/dev/null && report_metric "$@" || true
      559  }
      560  
      561  #===============================================================================
```

**Decisão**: 

### 57 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:59` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       55  # dcx INFRASTRUCTURE CHECK
       56  #===============================================================================
       57  
       58  # Verify dcx functions are available (inherited from dcx)
>>>    59  _oracle_check_dcx() {
       60      # Check for essential dcx functions
       61      if ! type -t log_info &>/dev/null; then
       62          # dcx not loaded - define minimal fallbacks
       63          log_info() { echo "[INFO] $*"; }
```

**Decisão**: 

### 58 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:63` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       59  _oracle_check_dcx() {
       60      # Check for essential dcx functions
       61      if ! type -t log_info &>/dev/null; then
       62          # dcx not loaded - define minimal fallbacks
>>>    63          log_info() { echo "[INFO] $*"; }
       64          log_error() { echo "[ERROR] $*" >&2; }
       65          log_warn() { echo "[WARN] $*" >&2; }
       66          log_debug() { [[ "${LOG_LEVEL:-1}" -ge 3 ]] && echo "[DEBUG] $*"; }
       67          warn() { echo "[WARN] $*" >&2; }
```

**Decisão**: 

### 59 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:64` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       60      # Check for essential dcx functions
       61      if ! type -t log_info &>/dev/null; then
       62          # dcx not loaded - define minimal fallbacks
       63          log_info() { echo "[INFO] $*"; }
>>>    64          log_error() { echo "[ERROR] $*" >&2; }
       65          log_warn() { echo "[WARN] $*" >&2; }
       66          log_debug() { [[ "${LOG_LEVEL:-1}" -ge 3 ]] && echo "[DEBUG] $*"; }
       67          warn() { echo "[WARN] $*" >&2; }
       68          die() { echo "[FATAL] $*" >&2; exit 1; }
```

**Decisão**: 

### 60 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:65` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       61      if ! type -t log_info &>/dev/null; then
       62          # dcx not loaded - define minimal fallbacks
       63          log_info() { echo "[INFO] $*"; }
       64          log_error() { echo "[ERROR] $*" >&2; }
>>>    65          log_warn() { echo "[WARN] $*" >&2; }
       66          log_debug() { [[ "${LOG_LEVEL:-1}" -ge 3 ]] && echo "[DEBUG] $*"; }
       67          warn() { echo "[WARN] $*" >&2; }
       68          die() { echo "[FATAL] $*" >&2; exit 1; }
       69      fi
```

**Decisão**: 

### 61 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:66` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       62          # dcx not loaded - define minimal fallbacks
       63          log_info() { echo "[INFO] $*"; }
       64          log_error() { echo "[ERROR] $*" >&2; }
       65          log_warn() { echo "[WARN] $*" >&2; }
>>>    66          log_debug() { [[ "${LOG_LEVEL:-1}" -ge 3 ]] && echo "[DEBUG] $*"; }
       67          warn() { echo "[WARN] $*" >&2; }
       68          die() { echo "[FATAL] $*" >&2; exit 1; }
       69      fi
       70  }
```

**Decisão**: 

### 62 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:67` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       63          log_info() { echo "[INFO] $*"; }
       64          log_error() { echo "[ERROR] $*" >&2; }
       65          log_warn() { echo "[WARN] $*" >&2; }
       66          log_debug() { [[ "${LOG_LEVEL:-1}" -ge 3 ]] && echo "[DEBUG] $*"; }
>>>    67          warn() { echo "[WARN] $*" >&2; }
       68          die() { echo "[FATAL] $*" >&2; exit 1; }
       69      fi
       70  }
       71  _oracle_check_dcx
```

**Decisão**: 

### 63 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:68` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       64          log_error() { echo "[ERROR] $*" >&2; }
       65          log_warn() { echo "[WARN] $*" >&2; }
       66          log_debug() { [[ "${LOG_LEVEL:-1}" -ge 3 ]] && echo "[DEBUG] $*"; }
       67          warn() { echo "[WARN] $*" >&2; }
>>>    68          die() { echo "[FATAL] $*" >&2; exit 1; }
       69      fi
       70  }
       71  _oracle_check_dcx
       72  
```

**Decisão**: 

### 64 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:80` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       76  
       77  # Load all core Oracle modules in dependency order
       78  # Note: Each module handles its own guard against double-sourcing
       79  
>>>    80  _oracle_load_core_modules() {
       81      local module_file
       82  
       83      # 1. oracle_core.sh - Base Oracle functionality (no dependencies)
       84      module_file="${_ORACLE_LIB_DIR}/oracle_core.sh"
```

**Decisão**: 

### 65 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:135` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      131  #===============================================================================
      132  
      133  # oracle_load_module - Load additional Oracle module(s)
      134  # Usage: oracle_load_module "datapump" "rman" "oci"
>>>   135  oracle_load_module() {
      136      local module
      137      for module in "$@"; do
      138          local module_file="${_ORACLE_LIB_DIR}/oracle_${module}.sh"
      139  
```

**Decisão**: 

### 66 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:152` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      148  }
      149  
      150  # oracle_require - Ensure Oracle module(s) are loaded
      151  # Usage: oracle_require "datapump" "rman"
>>>   152  oracle_require() {
      153      oracle_load_module "$@"
      154  }
      155  
      156  #===============================================================================
```

**Decisão**: 

### 67 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:186` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      182  # ENVIRONMENT INFORMATION
      183  #===============================================================================
      184  
      185  # oracle_print_info - Print comprehensive Oracle environment information
>>>   186  oracle_print_info() {
      187      echo
      188      echo "========================================================================"
      189      echo "                    ORACLE ENVIRONMENT INFORMATION"
      190      echo "========================================================================"
```

**Decisão**: 

### 68 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:219` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      215  # CONVENIENCE FUNCTIONS
      216  #===============================================================================
      217  
      218  # oracle_validate - Validate Oracle environment
>>>   219  oracle_validate() {
      220      if type -t oracle_env_validate &>/dev/null; then
      221          oracle_env_validate "$@"
      222      else
      223          oracle_core_validate_oracle_home
```

**Decisão**: 

### 69 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:228` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      224      fi
      225  }
      226  
      227  # oracle_switch_sid - Switch to different SID
>>>   228  oracle_switch_sid() {
      229      if type -t oracle_env_switch_sid &>/dev/null; then
      230          oracle_env_switch_sid "$@"
      231      else
      232          export ORACLE_SID="$1"
```

**Decisão**: 

### 70 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle.sh:233` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      229      if type -t oracle_env_switch_sid &>/dev/null; then
      230          oracle_env_switch_sid "$@"
      231      else
      232          export ORACLE_SID="$1"
>>>   233          log_info "Switched to ORACLE_SID=$1"
      234      fi
      235  }
      236  
      237  #===============================================================================
```

**Decisão**: 

### 71 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:242` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      238  # MODULE INFORMATION
      239  #===============================================================================
      240  
      241  # oracle_list_loaded - List all loaded Oracle modules
>>>   242  oracle_list_loaded() {
      243      echo "Loaded Oracle modules:"
      244      [[ -n "${__ORACLE_CORE_LOADED:-}" ]] && echo "  - oracle_core"
      245      [[ -n "${__ORACLE_ENV_LOADED:-}" ]] && echo "  - oracle_env"
      246      [[ -n "${__ORACLE_CONFIG_LOADED:-}" ]] && echo "  - oracle_config"
```

**Decisão**: 

### 72 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:256` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      252      [[ -n "${__ORACLE_OCI_LOADED:-}" ]] && echo "  - oracle_oci"
      253  }
      254  
      255  # oracle_version - Print Oracle module versions
>>>   256  oracle_version() {
      257      echo "dcx Oracle Plugin v2.0.0"
      258      echo "  oracle.sh         : 2.0.0 (Unified loader)"
      259      echo "  oracle_core.sh    : 1.0.0 (Base functionality)"
      260      echo "  oracle_env.sh     : 1.0.0 (Environment management)"
```

**Decisão**: 

### 73 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_cluster.sh:143` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      139  }
      140  
      141  # oracle_cluster_is_available - Check if cluster commands are available
      142  # Usage: if oracle_cluster_is_available; then ...
>>>   143  oracle_cluster_is_available() {
      144      oracle_cluster_detect
      145  }
      146  
      147  # oracle_cluster_get_srvctl - Get path to srvctl binary
```

**Decisão**: 

### 74 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_cluster.sh:149` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      145  }
      146  
      147  # oracle_cluster_get_srvctl - Get path to srvctl binary
      148  # Usage: SRVCTL=$(oracle_cluster_get_srvctl)
>>>   149  oracle_cluster_get_srvctl() {
      150      oracle_core_get_binary srvctl
      151  }
      152  
      153  # oracle_cluster_get_crsctl - Get path to crsctl binary
```

**Decisão**: 

### 75 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_cluster.sh:155` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      151  }
      152  
      153  # oracle_cluster_get_crsctl - Get path to crsctl binary
      154  # Usage: CRSCTL=$(oracle_cluster_get_crsctl)
>>>   155  oracle_cluster_get_crsctl() {
      156      oracle_core_get_binary crsctl
      157  }
      158  
      159  #===============================================================================
```

**Decisão**: 

### 76 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_cluster.sh:197` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      193          local srvctl_path output
      194          srvctl_path="$(oracle_cluster_get_srvctl)"
      195  
      196          if [[ -n "${srvctl_path}" ]]; then
>>>   197              if runtime_capture output "${srvctl_path}" config database -d "${db_unique_name}" 2>/dev/null; then
      198                  if [[ "${output}" == *"Instance"* ]] && [[ "${output}" == *","* ]]; then
      199                      _ORACLE_CLUSTER_IS_RAC="1"
      200                      log_debug "[RAC] Database ${db_unique_name} is RAC (multiple instances)"
      201                      report_track_item "ok" "RAC Detection" "Multiple instances via srvctl"
```

**Decisão**: 

### 77 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_cluster.sh:198` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      194          srvctl_path="$(oracle_cluster_get_srvctl)"
      195  
      196          if [[ -n "${srvctl_path}" ]]; then
      197              if runtime_capture output "${srvctl_path}" config database -d "${db_unique_name}" 2>/dev/null; then
>>>   198                  if [[ "${output}" == *"Instance"* ]] && [[ "${output}" == *","* ]]; then
      199                      _ORACLE_CLUSTER_IS_RAC="1"
      200                      log_debug "[RAC] Database ${db_unique_name} is RAC (multiple instances)"
      201                      report_track_item "ok" "RAC Detection" "Multiple instances via srvctl"
      202                      report_track_step_done 0 "RAC database detected"
```

**Decisão**: 

### 78 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_cluster.sh:212` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      208      fi
      209  
      210      # Try to query v$instance if oracle_sql is available
      211      if declare -f oracle_sql_sysdba_query >/dev/null 2>&1; then
>>>   212          if ! oracle_core_skip_oracle_cmds; then
      213              local cluster_db
      214              cluster_db="$(oracle_sql_sysdba_query "SELECT VALUE FROM V\$PARAMETER WHERE NAME='cluster_database';" 2>/dev/null | tr -d '[:space:]')"
      215  
      216              if [[ "${cluster_db}" == "TRUE" ]]; then
```

**Decisão**: 

### 79 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_cluster.sh:237` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      233  }
      234  
      235  # oracle_cluster_clear_cache - Clear detection cache
      236  # Usage: oracle_cluster_clear_cache
>>>   237  oracle_cluster_clear_cache() {
      238      _ORACLE_CLUSTER_DETECTED=""
      239      _ORACLE_CLUSTER_IS_RAC=""
      240      log_debug "[CLUSTER] Cache cleared"
      241  }
```

**Decisão**: 

### 80 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_cluster.sh:259` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      255      local olsnodes_path output
      256      olsnodes_path="$(oracle_core_find_binary olsnodes)"
      257      
      258      if [[ -n "${olsnodes_path}" ]]; then
>>>   259          if runtime_capture output "${olsnodes_path}" 2>/dev/null; then
      260              echo "${output}"
      261              return 0
      262          fi
      263      fi
```

**Decisão**: 

### 81 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_cluster.sh:270` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      266      local crsctl_path
      267      crsctl_path="$(oracle_cluster_get_crsctl)"
      268      
      269      if [[ -n "${crsctl_path}" ]]; then
>>>   270          if runtime_capture output "${crsctl_path}" stat res -t 2>/dev/null; then
      271              echo "${output}" | awk '/^ora\.[^.]+\.vip$/ {gsub(/^ora\./,""); gsub(/\.vip$/,""); print}'
      272              return 0
      273          fi
      274      fi
```

**Decisão**: 

### 82 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_cluster.sh:363` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      359      local srvctl_path output
      360      srvctl_path="$(oracle_cluster_get_srvctl)"
      361      
      362      if [[ -n "${srvctl_path}" ]]; then
>>>   363          if runtime_capture output "${srvctl_path}" config database -d "${db_name}" 2>/dev/null; then
      364              # Extract instance names from "Database instances:" line
      365              echo "${output}" | awk '/^Database instances:/ {gsub(/^Database instances: /,""); gsub(/,/,"\n"); print}'
      366              return 0
      367          fi
```

**Decisão**: 

### 83 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_cluster.sh:388` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      384      shift 2
      385      local start_option="open"
      386      
      387      while [[ $# -gt 0 ]]; do
>>>   388          case "$1" in
      389              -o|--option) start_option="$2"; shift 2 ;;
      390              *) shift ;;
      391          esac
      392      done
```

**Decisão**: 

### 84 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_cluster.sh:423` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      419      shift 2
      420      local stop_option="immediate"
      421      
      422      while [[ $# -gt 0 ]]; do
>>>   423          case "$1" in
      424              -o|--option) stop_option="$2"; shift 2 ;;
      425              *) shift ;;
      426          esac
      427      done
```

**Decisão**: 

### 85 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_cluster.sh:461` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      457      shift
      458      local start_option="open"
      459      
      460      while [[ $# -gt 0 ]]; do
>>>   461          case "$1" in
      462              -o|--option) start_option="$2"; shift 2 ;;
      463              *) shift ;;
      464          esac
      465      done
```

**Decisão**: 

### 86 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_cluster.sh:494` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      490      shift
      491      local stop_option="immediate"
      492      
      493      while [[ $# -gt 0 ]]; do
>>>   494          case "$1" in
      495              -o|--option) stop_option="$2"; shift 2 ;;
      496              *) shift ;;
      497          esac
      498      done
```

**Decisão**: 

### 87 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_cluster.sh:543` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      539  }
      540  
      541  # oracle_cluster_print_info - Print cluster information
      542  # Usage: oracle_cluster_print_info
>>>   543  oracle_cluster_print_info() {
      544      echo
      545      echo "==================== Cluster Information ===================="
      546      
      547      if oracle_cluster_detect; then
```

**Decisão**: 

### 88 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:84` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       80  
       81  # oracle_config_validate_mem_value - Validate memory value format
       82  # Usage: oracle_config_validate_mem_value "4G"
       83  # Valid formats: 4G, 4096M, 4194304K, 4294967296 (bytes)
>>>    84  oracle_config_validate_mem_value() {
       85      local val="$1"
       86      if [[ ! "${val}" =~ ^[0-9]+[GMKgmk]?$ ]]; then
       87          die "Formato de memoria invalido: ${val} (use: 4G, 4096M, 4294967296)"
       88      fi
```

**Decisão**: 

### 89 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:93` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       89  }
       90  
       91  # oracle_config_mem_to_bytes - Convert memory value to bytes
       92  # Usage: bytes=$(oracle_config_mem_to_bytes "4G")
>>>    93  oracle_config_mem_to_bytes() {
       94      local val="$1"
       95      local num="${val%[GMKgmk]}"
       96      local unit="${val: -1}"
       97      
```

**Decisão**: 

### 90 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:108` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      104  }
      105  
      106  # oracle_config_bytes_to_human - Convert bytes to human readable
      107  # Usage: human=$(oracle_config_bytes_to_human 4294967296)
>>>   108  oracle_config_bytes_to_human() {
      109      local bytes="$1"
      110      local gb=$((bytes / 1024 / 1024 / 1024))
      111      local mb=$((bytes / 1024 / 1024))
      112      
```

**Decisão**: 

### 91 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:203` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      199      printf "%sG %sG\n" "${sga_gb}" "${pga_gb}"
      200  }
      201  
      202  # Alias for backward compatibility
>>>   203  calc_sga_pga() { oracle_config_calc_memory "$@"; }
      204  
      205  #===============================================================================
      206  # SECTION 3: Filesystem Operations
      207  #===============================================================================
```

**Decisão**: 

### 92 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:301` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      297      fi
      298  }
      299  
      300  # Alias for backward compatibility
>>>   301  oracle_space_check() { oracle_config_space_check "$@"; }
      302  
      303  #===============================================================================
      304  # SECTION 4: Path Management
      305  #===============================================================================
```

**Decisão**: 

### 93 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:317` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      313  #   data_dg        - Data diskgroup (for ASM) or data directory path (for FS) (default: "+DATA" for ASM)
      314  #   fra_dg         - FRA diskgroup (for ASM) or FRA directory path (for FS) (default: "+RECO" for ASM)
      315  #   output_prefix  - Optional prefix for output variables (default: "" - sets ADMIN_DIR, DATA_DIR, etc.)
      316  # Sets (or exports with prefix): ADMIN_DIR, DATA_DIR, FRA_DIR, CONTROL_DIR
>>>   317  oracle_config_resolve_paths() {
      318      local dest_type="$1" dest_base="$2" db_unique_name="$3"
      319      local data_dg="${4:-+DATA}" fra_dg="${5:-+RECO}"
      320      local prefix="${6:-}"
      321  
```

**Decisão**: 

### 94 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:388` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      384      report_track_metric "config_paths_resolved" "1" "set"
      385  }
      386  
      387  # Alias for backward compatibility
>>>   388  oracle_resolve_dest_paths() { oracle_config_resolve_paths "$@"; }
      389  
      390  # oracle_config_create_dirs - Create required directories for database
      391  # Usage: oracle_config_create_dirs [admin_dir] [data_dir] [fra_dir] [control_dir]
      392  # Note: Uses global variables if parameters not provided
```

**Decisão**: 

### 95 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:393` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      389  
      390  # oracle_config_create_dirs - Create required directories for database
      391  # Usage: oracle_config_create_dirs [admin_dir] [data_dir] [fra_dir] [control_dir]
      392  # Note: Uses global variables if parameters not provided
>>>   393  oracle_config_create_dirs() {
      394      local admin_dir="${1:-${ADMIN_DIR:-}}"
      395      local data_dir="${2:-${DATA_DIR:-}}"
      396      local fra_dir="${3:-${FRA_DIR:-}}"
      397      local control_dir="${4:-${CONTROL_DIR:-}}"
```

**Decisão**: 

### 96 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:429` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      425  
      426  # oracle_config_pfile_parse_param - Extract any parameter from PFILE
      427  # Usage: value=$(oracle_config_pfile_parse_param "/tmp/init.ora" "sga_target")
      428  # Note: All log output goes to stderr to keep stdout clean for return value
>>>   429  oracle_config_pfile_parse_param() {
      430      local pfile="$1" param="$2"
      431      
      432      rt_assert_file_exists "pfile" "${pfile}"
      433      rt_assert_nonempty "param" "${param}"
```

**Decisão**: 

### 97 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:446` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      442  }
      443  
      444  # oracle_config_pfile_parse_db_name - Extract db_name from PFILE
      445  # Usage: db_name=$(oracle_config_pfile_parse_db_name "/tmp/init.ora")
>>>   446  oracle_config_pfile_parse_db_name() {
      447      local pfile="$1"
      448      oracle_config_pfile_parse_param "${pfile}" "db_name"
      449  }
      450  
```

**Decisão**: 

### 98 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:452` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      448      oracle_config_pfile_parse_param "${pfile}" "db_name"
      449  }
      450  
      451  # Aliases for backward compatibility
>>>   452  oracle_parse_param_from_pfile() { oracle_config_pfile_parse_param "$@"; }
      453  oracle_parse_db_name_from_pfile() { oracle_config_pfile_parse_db_name "$@"; }
      454  
      455  #===============================================================================
      456  # SECTION 6: PFILE Writing
```

**Decisão**: 

### 99 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:453` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      449  }
      450  
      451  # Aliases for backward compatibility
      452  oracle_parse_param_from_pfile() { oracle_config_pfile_parse_param "$@"; }
>>>   453  oracle_parse_db_name_from_pfile() { oracle_config_pfile_parse_db_name "$@"; }
      454  
      455  #===============================================================================
      456  # SECTION 6: PFILE Writing
      457  #===============================================================================
```

**Decisão**: 

### 100 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:465` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      461  # Options:
      462  #   --cluster-db TRUE|FALSE  - cluster_database setting (default: FALSE)
      463  #   --processes N            - processes setting (default: 1500)
      464  #   --local-listener STR     - local_listener setting (default: '')
>>>   465  oracle_config_pfile_write_bootstrap() {
      466      local outfile="$1" sga="$2" pga="$3"
      467      local db_unique_name="$4" dest_base="$5" admin_dir="$6" control_dir="$7"
      468      shift 7
      469      
```

**Decisão**: 

### 101 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_config.sh:473` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      469      
      470      # Parse options
      471      local cluster_db="FALSE" processes="1500" local_listener=""
      472      while [[ $# -gt 0 ]]; do
>>>   473          case "$1" in
      474              --cluster-db)     cluster_db="$2"; shift 2 ;;
      475              --processes)      processes="$2"; shift 2 ;;
      476              --local-listener) local_listener="$2"; shift 2 ;;
      477              *) warn "Unknown option: $1"; shift ;;
```

**Decisão**: 

### 102 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_config.sh:477` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      473          case "$1" in
      474              --cluster-db)     cluster_db="$2"; shift 2 ;;
      475              --processes)      processes="$2"; shift 2 ;;
      476              --local-listener) local_listener="$2"; shift 2 ;;
>>>   477              *) warn "Unknown option: $1"; shift ;;
      478          esac
      479      done
      480  
      481      rt_assert_nonempty "outfile" "${outfile}"
```

**Decisão**: 

### 103 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:517` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      513      log "[OK] Bootstrap PFILE created ($(wc -l < "${outfile}") lines)"
      514  }
      515  
      516  # Alias for backward compatibility
>>>   517  oracle_write_bootstrap_pfile() { oracle_config_pfile_write_bootstrap "$@"; }
      518  
      519  #===============================================================================
      520  # SECTION 7: PFILE Sanitization
      521  #===============================================================================
```

**Decisão**: 

### 104 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:549` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      545  #   --undo-tablespace TS  - undo_tablespace setting (default: UNDOTBS1)
      546  #   --processes N         - processes setting (default: 1500)
      547  #   --local-listener STR  - local_listener setting (default: '')
      548  #   --fra-size SIZE       - db_recovery_file_dest_size (default: 1500G)
>>>   549  oracle_config_pfile_sanitize() {
      550      local src="$1" dst="$2"
      551      local db="$3" unq="$4"
      552      local sga="$5" pga="$6"
      553      local dtype="$7" dbase="$8"
```

**Decisão**: 

### 105 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_config.sh:562` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      558      # Parse options
      559      local drop_hidden="0" cluster_db="FALSE" instance_num="1" thread="1"
      560      local undo_ts="UNDOTBS1" processes="1500" local_listener="" fra_size="1500G"
      561      while [[ $# -gt 0 ]]; do
>>>   562          case "$1" in
      563              --drop-hidden)      drop_hidden="1"; shift ;;
      564              --cluster-db)       cluster_db="$2"; shift 2 ;;
      565              --instance-number)  instance_num="$2"; shift 2 ;;
      566              --thread)           thread="$2"; shift 2 ;;
```

**Decisão**: 

### 106 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_config.sh:571` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      567              --undo-tablespace)  undo_ts="$2"; shift 2 ;;
      568              --processes)        processes="$2"; shift 2 ;;
      569              --local-listener)   local_listener="$2"; shift 2 ;;
      570              --fra-size)         fra_size="$2"; shift 2 ;;
>>>   571              *) warn "Unknown option: $1"; shift ;;
      572          esac
      573      done
      574  
      575      # Validate required parameters
```

**Decisão**: 

### 107 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:685` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      681      report_track_step_done 0 "PFILE sanitized: ${src_lines} -> ${dst_lines} lines"
      682  }
      683  
      684  # Alias for backward compatibility
>>>   685  oracle_sanitize_pfile() { oracle_config_pfile_sanitize "$@"; }
      686  
      687  #===============================================================================
      688  # SECTION 8: Configuration Utilities
      689  #===============================================================================
```

**Decisão**: 

### 108 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:693` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      689  #===============================================================================
      690  
      691  # oracle_config_print_paths - Print resolved paths
      692  # Usage: oracle_config_print_paths
>>>   693  oracle_config_print_paths() {
      694      echo
      695      echo "==================== Database Paths ===================="
      696      runtime_print_kv "ADMIN_DIR" "${ADMIN_DIR:-<not set>}"
      697      runtime_print_kv "DATA_DIR" "${DATA_DIR:-<not set>}"
```

**Decisão**: 

### 109 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:705` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      701  }
      702  
      703  # oracle_config_host_report_callback - Callback for runtime_write_host_report
      704  # Usage: runtime_write_host_report "/tmp/host.txt" "oracle_config_host_report_callback"
>>>   705  oracle_config_host_report_callback() {
      706      echo "ORACLE_HOME=${ORACLE_HOME:-}"
      707      echo "ORACLE_SID=${ORACLE_SID:-}"
      708      echo "TARGET_SID=${TARGET_SID:-}"
      709      echo "ADMIN_DIR=${ADMIN_DIR:-}"
```

**Decisão**: 

### 110 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:109` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      105  
      106  # oracle_core_find_binary - Find Oracle binary in ORACLE_HOME or PATH
      107  # Usage: path=$(oracle_core_find_binary "sqlplus")
      108  # Returns: Full path to binary, or empty string if not found
>>>   109  oracle_core_find_binary() {
      110      local binary="$1"
      111      local path=""
      112      
      113      # First try ORACLE_HOME/bin
```

**Decisão**: 

### 111 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:128` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      124  
      125  # oracle_core_discover_binaries - Discover all Oracle binaries
      126  # Usage: oracle_core_discover_binaries
      127  # Sets global variables for binary paths
>>>   128  oracle_core_discover_binaries() {
      129      log_debug "Discovering Oracle binaries..."
      130      
      131      _ORACLE_SQLPLUS_PATH="$(oracle_core_find_binary "sqlplus")"
      132      _ORACLE_RMAN_PATH="$(oracle_core_find_binary "rman")"
```

**Decisão**: 

### 112 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:152` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      148  
      149  # oracle_core_require_binary - Ensure required binary is available
      150  # Usage: oracle_core_require_binary "sqlplus"
      151  # Dies if binary not found
>>>   152  oracle_core_require_binary() {
      153      local binary="$1"
      154      local path
      155      path="$(oracle_core_find_binary "${binary}")"
      156      
```

**Decisão**: 

### 113 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:163` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      159  }
      160  
      161  # oracle_core_require_binaries - Ensure multiple binaries are available
      162  # Usage: oracle_core_require_binaries sqlplus rman
>>>   163  oracle_core_require_binaries() {
      164      local binary
      165      for binary in "$@"; do
      166          oracle_core_require_binary "${binary}"
      167      done
```

**Decisão**: 

### 114 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:172` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      168  }
      169  
      170  # oracle_core_get_binary - Get cached binary path
      171  # Usage: SQLPLUS=$(oracle_core_get_binary "sqlplus")
>>>   172  oracle_core_get_binary() {
      173      local binary="$1"
      174      case "${binary}" in
      175          sqlplus) echo "${_ORACLE_SQLPLUS_PATH}" ;;
      176          rman)    echo "${_ORACLE_RMAN_PATH}" ;;
```

**Decisão**: 

### 115 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:188` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      184  }
      185  
      186  # oracle_core_has_binary - Check if binary is available (boolean)
      187  # Usage: if oracle_core_has_binary "srvctl"; then ...
>>>   188  oracle_core_has_binary() {
      189      local binary="$1"
      190      local path
      191      path="$(oracle_core_get_binary "${binary}")"
      192      [[ -n "${path}" ]] && [[ -x "${path}" ]]
```

**Decisão**: 

### 116 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:201` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      197  #===============================================================================
      198  
      199  # oracle_core_set_env - Set Oracle environment variables
      200  # Usage: oracle_core_set_env ORACLE_HOME="/u01/app/oracle" ORACLE_SID="ORCL"
>>>   201  oracle_core_set_env() {
      202      local kv key val
      203      for kv in "$@"; do
      204          key="${kv%%=*}"
      205          val="${kv#*=}"
```

**Decisão**: 

### 117 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:222` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      218  }
      219  
      220  # oracle_core_get_env - Get current Oracle environment as key=value pairs
      221  # Usage: oracle_core_get_env
>>>   222  oracle_core_get_env() {
      223      echo "ORACLE_HOME=${ORACLE_HOME:-}"
      224      echo "ORACLE_BASE=${ORACLE_BASE:-}"
      225      echo "ORACLE_SID=${ORACLE_SID:-}"
      226      echo "ORACLE_UNQNAME=${ORACLE_UNQNAME:-}"
```

**Decisão**: 

### 118 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:235` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      231  }
      232  
      233  # oracle_core_print_env - Print Oracle environment summary
      234  # Usage: oracle_core_print_env
>>>   235  oracle_core_print_env() {
      236      echo
      237      echo "==================== Oracle Environment ===================="
      238      runtime_print_kv "ORACLE_HOME" "${ORACLE_HOME:-<not set>}"
      239      runtime_print_kv "ORACLE_BASE" "${ORACLE_BASE:-<not set>}"
```

**Decisão**: 

### 119 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:249` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      245  }
      246  
      247  # oracle_core_validate_sid - Validate ORACLE_SID format
      248  # Usage: oracle_core_validate_sid "ORCL"
>>>   249  oracle_core_validate_sid() {
      250      local sid="${1:-${ORACLE_SID:-}}"
      251      rt_assert_nonempty "ORACLE_SID" "${sid}"
      252      rt_assert_sid_token "ORACLE_SID" "${sid}"
      253      log_debug "ORACLE_SID validated: ${sid}"
```

**Decisão**: 

### 120 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:258` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      254  }
      255  
      256  # oracle_core_set_sid - Set ORACLE_SID with validation
      257  # Usage: oracle_core_set_sid "ORCL"
>>>   258  oracle_core_set_sid() {
      259      local sid="$1"
      260      oracle_core_validate_sid "${sid}"
      261      export ORACLE_SID="${sid}"
      262      log_debug "ORACLE_SID set to: ${sid}"
```

**Decisão**: 

### 121 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:271` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      267  #===============================================================================
      268  
      269  # oracle_core_validate_env - Full environment validation
      270  # Usage: oracle_core_validate_env [--require-sid] [--require-sqlplus] [--require-rman]
>>>   271  oracle_core_validate_env() {
      272      local require_sid=0
      273      local require_sqlplus=0
      274      local require_rman=0
      275      local require_datapump=0
```

**Decisão**: 

### 122 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_core.sh:278` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      274      local require_rman=0
      275      local require_datapump=0
      276      
      277      while [[ $# -gt 0 ]]; do
>>>   278          case "$1" in
      279              --require-sid)      require_sid=1 ;;
      280              --require-sqlplus)  require_sqlplus=1 ;;
      281              --require-rman)     require_rman=1 ;;
      282              --require-datapump) require_datapump=1 ;;
```

**Decisão**: 

### 123 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_core.sh:283` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      279              --require-sid)      require_sid=1 ;;
      280              --require-sqlplus)  require_sqlplus=1 ;;
      281              --require-rman)     require_rman=1 ;;
      282              --require-datapump) require_datapump=1 ;;
>>>   283              *) warn "Unknown option: $1" ;;
      284          esac
      285          shift
      286      done
      287      
```

**Decisão**: 

### 124 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:321` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      317  }
      318  
      319  # oracle_core_is_validated - Check if environment has been validated
      320  # Usage: if oracle_core_is_validated; then ...
>>>   321  oracle_core_is_validated() {
      322      [[ ${_ORACLE_ENV_VALIDATED} -eq 1 ]]
      323  }
      324  
      325  #===============================================================================
```

**Decisão**: 

### 125 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:331` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      327  #===============================================================================
      328  
      329  # oracle_core_oratab_path - Get path to oratab file
      330  # Usage: ORATAB=$(oracle_core_oratab_path)
>>>   331  oracle_core_oratab_path() {
      332      local oratab=""
      333      
      334      if [[ -f "/etc/oratab" ]]; then
      335          oratab="/etc/oratab"
```

**Decisão**: 

### 126 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:401` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      397  SKIP_ORACLE_CMDS="${SKIP_ORACLE_CMDS:-0}"
      398  
      399  # oracle_core_skip_oracle_cmds - Check if Oracle commands should be skipped
      400  # Usage: if oracle_core_skip_oracle_cmds; then return 0; fi
>>>   401  oracle_core_skip_oracle_cmds() {
      402      [[ "${SKIP_ORACLE_CMDS:-0}" == "1" ]]
      403  }
      404  
      405  # oracle_core_set_test_mode - Enable/disable test mode
```

**Decisão**: 

### 127 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:407` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      403  }
      404  
      405  # oracle_core_set_test_mode - Enable/disable test mode
      406  # Usage: oracle_core_set_test_mode 1
>>>   407  oracle_core_set_test_mode() {
      408      SKIP_ORACLE_CMDS="${1:-1}"
      409      export SKIP_ORACLE_CMDS
      410      log_debug "Test mode: SKIP_ORACLE_CMDS=${SKIP_ORACLE_CMDS}"
      411  }
```

**Decisão**: 

### 128 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:156` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      152  # dp_discover_commands - Find and validate Data Pump executables
      153  # Usage: dp_discover_commands
      154  # Sets: IMPDP_CMD, EXPDP_CMD
      155  # Uses: oracle_core_get_binary from oracle_core.sh
>>>   156  dp_discover_commands() {
      157  	log_debug "Discovering Data Pump commands..."
      158  
      159  	# Try oracle_core discovery first
      160  	local impdp_path expdp_path
```

**Decisão**: 

### 129 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:212` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      208  
      209  # _dp_is_tty - Check if running in terminal (stdout is TTY)
      210  # Usage: if _dp_is_tty; then ...
      211  # Returns: 0 if TTY, 1 if not (piped/redirected)
>>>   212  _dp_is_tty() {
      213  	[[ -t 1 ]]
      214  }
      215  
      216  # _dp_discover_gum - Find gum binary if available
```

**Decisão**: 

### 130 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:219` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      215  
      216  # _dp_discover_gum - Find gum binary if available
      217  # Usage: _dp_discover_gum
      218  # Sets: _DP_GUM_BIN global variable
>>>   219  _dp_discover_gum() {
      220  	# Try to find gum via DCX infrastructure
      221  	if type -t _dc_find_binary &>/dev/null; then
      222  		_DP_GUM_BIN=$(_dc_find_binary gum 2>/dev/null) || _DP_GUM_BIN=""
      223  	elif type -t oracle_core_get_binary &>/dev/null; then
```

**Decisão**: 

### 131 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:235` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      231  # _dp_progress_init - Initialize progress tracking
      232  # Usage: _dp_progress_init "total" "description"
      233  # Args: total - Total items (e.g., 100 for percentage)
      234  #       description - What's being tracked
>>>   235  _dp_progress_init() {
      236  	local total="$1"
      237  	local description="$2"
      238  
      239  	_DP_PROGRESS_TOTAL="${total}"
```

**Decisão**: 

### 132 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:254` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      250  }
      251  
      252  # _dp_format_eta - Format ETA in human-readable format
      253  # Usage: eta_str=$(_dp_format_eta "seconds_remaining")
>>>   254  _dp_format_eta() {
      255  	local seconds="$1"
      256  
      257  	if [[ "${seconds}" -lt 60 ]]; then
      258  		echo "${seconds}s"
```

**Decisão**: 

### 133 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:311` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      307  }
      308  
      309  # _dp_progress_spin - Show indeterminate spinner
      310  # Usage: _dp_progress_spin "title" command [args...]
>>>   311  _dp_progress_spin() {
      312  	local title="$1"
      313  	shift
      314  
      315  	if _dp_is_tty && [[ -n "${_DP_GUM_BIN}" ]]; then
```

**Decisão**: 

### 134 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:396` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      392  
      393  # dp_get_table_sizes - Get sizes of tables in a schema
      394  # Usage: dp_get_table_sizes "connection" "schema" "output_file" ["network_link"]
      395  # Returns: 0 on success, 1 on failure. Output file format: TABLE_NAME|SIZE_MB
>>>   396  dp_get_table_sizes() {
      397  	local connection="$1"
      398  	local schema="$2"
      399  	local output_file="$3"
      400  	local network_link="${4:-}"
```

**Decisão**: 

### 135 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:428` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      424  
      425  # dp_categorize_tables - Categorize tables by size (ants vs elephants)
      426  # Usage: dp_categorize_tables "sizes_file" "ant_threshold_mb" "elephant_threshold_mb"
      427  # Returns: Sets global arrays _DP_ANTS, _DP_ELEPHANTS
>>>   428  dp_categorize_tables() {
      429  	local sizes_file="$1"
      430  	local ant_threshold="${2:-100}"
      431  	local elephant_threshold="${3:-1000}"
      432  
```

**Decisão**: 

### 136 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:460` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      456  #===============================================================================
      457  
      458  # dp_list_parfiles - List all parfiles in directory, sorted
      459  # Usage: mapfile -t parfiles < <(dp_list_parfiles "/path/to/parfiles")
>>>   460  dp_list_parfiles() {
      461  	local parfiles_dir="$1"
      462  
      463  	rt_assert_dir_exists "parfiles_dir" "${parfiles_dir}"
      464  
```

**Decisão**: 

### 137 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:470` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      466  }
      467  
      468  # dp_parfile_has_content - Check if parfile has CONTENT parameter
      469  # Usage: if dp_parfile_has_content "/path/to/file.par"; then ...
>>>   470  dp_parfile_has_content() {
      471  	local parfile="$1"
      472  	grep -q "^CONTENT=" "${parfile}" 2>/dev/null
      473  }
      474  
```

**Decisão**: 

### 138 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:477` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      473  }
      474  
      475  # dp_parfile_has_query - Check if parfile has QUERY parameter
      476  # Usage: if dp_parfile_has_query "/path/to/file.par"; then ...
>>>   477  dp_parfile_has_query() {
      478  	local parfile="$1"
      479  	grep -q "^QUERY=" "${parfile}" 2>/dev/null
      480  }
      481  
```

**Decisão**: 

### 139 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:512` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      508  }
      509  
      510  # dp_cleanup_temp_parfiles - Remove temporary parfiles
      511  # Usage: dp_cleanup_temp_parfiles "/path/to/parfiles"
>>>   512  dp_cleanup_temp_parfiles() {
      513  	local parfiles_dir="$1"
      514  	find "${parfiles_dir}" -name "*.par.tmp" -type f -delete 2>/dev/null || true
      515  }
      516  
```

**Decisão**: 

### 140 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:521` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      517  # dp_prepare_parfile - Prepare parfile for operation (handles METADATA_ONLY, mode)
      518  # Usage: result=$(dp_prepare_parfile "/path/to/file.par" "import" 1)
      519  # Args: parfile, mode (export|import|import-dumpfile|import-networklink), metadata_only
      520  # Returns: "effective_parfile:is_temp" (e.g., "/tmp/file.par.tmp:1")
>>>   521  dp_prepare_parfile() {
      522  	local parfile="$1"
      523  	local mode="$2"
      524  	local metadata_only="${3:-0}"
      525  
```

**Decisão**: 

### 141 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:563` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      559  #===============================================================================
      560  
      561  # dp_build_common_args - Build common Data Pump arguments
      562  # Usage: args=$(dp_build_common_args "parfile" "parallel" "metadata_only")
>>>   563  dp_build_common_args() {
      564  	local parfile="$1"
      565  	local parallel="${2:-${DP_PARALLEL_DEGREE}}"
      566  	local metadata_only="${3:-0}"
      567  
```

**Decisão**: 

### 142 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_datapump.sh:576` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      572  	args+="metrics=${DP_METRICS} "
      573  
      574  	# Add CONTENT=METADATA_ONLY if needed and not in parfile
      575  	if [[ "${metadata_only}" -eq 1 ]]; then
>>>   576  		if ! dp_parfile_has_content "${parfile}"; then
      577  			args+="content=METADATA_ONLY "
      578  		fi
      579  	fi
      580  
```

**Decisão**: 

### 143 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_datapump.sh:1036` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
     1032  	local parfiles=()
     1033  	local log_dir=""
     1034  
     1035  	while [[ $# -gt 0 ]]; do
>>>  1036  		case "$1" in
     1037  		--network-link)
     1038  			network_link="$2"
     1039  			shift 2
     1040  			;;
```

**Decisão**: 

### 144 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_datapump.sh:1063` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
     1059  			shift 2
     1060  			;;
     1061  		*)
     1062  			# Assume it's a parfile
>>>  1063  			parfiles+=("$1")
     1064  			shift
     1065  			;;
     1066  		esac
     1067  	done
```

**Decisão**: 

### 145 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:1094` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
     1090  	# Initialize batch progress tracking
     1091  	_dp_progress_init "${total}" "Batch import (${total} parfiles)"
     1092  
     1093  	# Define callback for queue_run_parallel
>>>  1094  	_dp_import_callback() {
     1095  		local _idx="$1" # Index unused but required by callback signature
     1096  		local parfile="$2"
     1097  		local parfile_name
     1098  		parfile_name="$(basename "${parfile}" .par)"
```

**Decisão**: 

### 146 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7684`
**Local**: `lib/oracle_datapump.sh:1112` · **Effort**: 5min

> Environment variable 'connection' should use ALL_CAPS naming convention.

```bash
     1108  			"${metadata_only}"
     1109  	}
     1110  
     1111  	# Export necessary variables for the callback
>>>  1112  	export connection network_link scn directory log_dir metadata_only
     1113  
     1114  	# Use queue_run_parallel
     1115  	local result
     1116  	result=$(queue_run_parallel "${max_concurrent}" _dp_import_callback "${parfiles[@]}")
```

**Decisão**: 

### 147 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7684`
**Local**: `lib/oracle_datapump.sh:1112` · **Effort**: 5min

> Environment variable 'network_link' should use ALL_CAPS naming convention.

```bash
     1108  			"${metadata_only}"
     1109  	}
     1110  
     1111  	# Export necessary variables for the callback
>>>  1112  	export connection network_link scn directory log_dir metadata_only
     1113  
     1114  	# Use queue_run_parallel
     1115  	local result
     1116  	result=$(queue_run_parallel "${max_concurrent}" _dp_import_callback "${parfiles[@]}")
```

**Decisão**: 

### 148 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7684`
**Local**: `lib/oracle_datapump.sh:1112` · **Effort**: 5min

> Environment variable 'scn' should use ALL_CAPS naming convention.

```bash
     1108  			"${metadata_only}"
     1109  	}
     1110  
     1111  	# Export necessary variables for the callback
>>>  1112  	export connection network_link scn directory log_dir metadata_only
     1113  
     1114  	# Use queue_run_parallel
     1115  	local result
     1116  	result=$(queue_run_parallel "${max_concurrent}" _dp_import_callback "${parfiles[@]}")
```

**Decisão**: 

### 149 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7684`
**Local**: `lib/oracle_datapump.sh:1112` · **Effort**: 5min

> Environment variable 'directory' should use ALL_CAPS naming convention.

```bash
     1108  			"${metadata_only}"
     1109  	}
     1110  
     1111  	# Export necessary variables for the callback
>>>  1112  	export connection network_link scn directory log_dir metadata_only
     1113  
     1114  	# Use queue_run_parallel
     1115  	local result
     1116  	result=$(queue_run_parallel "${max_concurrent}" _dp_import_callback "${parfiles[@]}")
```

**Decisão**: 

### 150 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7684`
**Local**: `lib/oracle_datapump.sh:1112` · **Effort**: 5min

> Environment variable 'log_dir' should use ALL_CAPS naming convention.

```bash
     1108  			"${metadata_only}"
     1109  	}
     1110  
     1111  	# Export necessary variables for the callback
>>>  1112  	export connection network_link scn directory log_dir metadata_only
     1113  
     1114  	# Use queue_run_parallel
     1115  	local result
     1116  	result=$(queue_run_parallel "${max_concurrent}" _dp_import_callback "${parfiles[@]}")
```

**Decisão**: 

### 151 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7684`
**Local**: `lib/oracle_datapump.sh:1112` · **Effort**: 5min

> Environment variable 'metadata_only' should use ALL_CAPS naming convention.

```bash
     1108  			"${metadata_only}"
     1109  	}
     1110  
     1111  	# Export necessary variables for the callback
>>>  1112  	export connection network_link scn directory log_dir metadata_only
     1113  
     1114  	# Use queue_run_parallel
     1115  	local result
     1116  	result=$(queue_run_parallel "${max_concurrent}" _dp_import_callback "${parfiles[@]}")
```

**Decisão**: 

### 152 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_datapump.sh:1151` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
     1147  
     1148  	# Parse remaining args
     1149  	local network_link="" scn="" directory="" max_concurrent=4 metadata_only=0
     1150  	while [[ $# -gt 0 ]]; do
>>>  1151  		case "$1" in
     1152  		--network-link)
     1153  			network_link="$2"
     1154  			shift 2
     1155  			;;
```

**Decisão**: 

### 153 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:1280` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
     1276  
     1277  # dp_analyze_batch_results - Analyze batch import results using report.sh
     1278  # Usage: dp_analyze_batch_results "log_dir" "${parfiles[@]}"
     1279  # Prints summary and returns total rows imported
>>>  1280  dp_analyze_batch_results() {
     1281  	local log_dir="$1"
     1282  	shift
     1283  	local parfiles=("$@")
     1284  
```

**Decisão**: 

### 154 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:1506` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
     1502  #===============================================================================
     1503  
     1504  # dp_print_config - Print Data Pump configuration
     1505  # Usage: dp_print_config
>>>  1506  dp_print_config() {
     1507  	echo
     1508  	echo "==================== Data Pump Configuration ===================="
     1509  	runtime_print_kv "IMPDP_CMD" "${IMPDP_CMD}"
     1510  	runtime_print_kv "EXPDP_CMD" "${EXPDP_CMD}"
```

**Decisão**: 

### 155 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:79` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       75  # Config file format:
       76  #   ORACLE_HOME=/u01/app/oracle/product/19c/dbhome_1
       77  #   ORACLE_SID=ORCL
       78  #   ORACLE_BASE=/u01/app/oracle
>>>    79  oracle_env_load_config() {
       80      local config_file="${1:-}"
       81      
       82      # Set defaults first
       83      oracle_env_set_defaults
```

**Decisão**: 

### 156 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:103` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       99  }
      100  
      101  # oracle_env_load_config_with_defaults - Load config with explicit defaults
      102  # Usage: oracle_env_load_config_with_defaults "/path/to/config" "ORACLE_SID=ORCL"
>>>   103  oracle_env_load_config_with_defaults() {
      104      local config_file="$1"
      105      shift
      106      
      107      # Set standard defaults
```

**Decisão**: 

### 157 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:121` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      117  }
      118  
      119  # oracle_env_set_defaults - Set default Oracle environment values
      120  # Usage: oracle_env_set_defaults
>>>   121  oracle_env_set_defaults() {
      122      local default
      123      for default in "${_ORACLE_ENV_DEFAULTS[@]}"; do
      124          local key="${default%%=*}"
      125          local val="${default#*=}"
```

**Decisão**: 

### 158 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:148` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      144  #===============================================================================
      145  
      146  # oracle_env_validate - Validate Oracle environment is properly configured
      147  # Usage: oracle_env_validate [--require-sid] [--require-sqlplus]
>>>   148  oracle_env_validate() {
      149      log_debug "Validating Oracle environment..."
      150      
      151      # Delegate to oracle_core
      152      oracle_core_validate_env "$@"
```

**Decisão**: 

### 159 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:164` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      160  }
      161  
      162  # oracle_env_require_vars - Require specific Oracle variables
      163  # Usage: oracle_env_require_vars "ORACLE_HOME" "ORACLE_SID"
>>>   164  oracle_env_require_vars() {
      165      runtime_require_vars "$@"
      166  }
      167  
      168  #===============================================================================
```

**Decisão**: 

### 160 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:174` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      170  #===============================================================================
      171  
      172  # oracle_env_init_session - Initialize Oracle session with logging
      173  # Usage: oracle_env_init_session "/var/log/oracle" "restore"
>>>   174  oracle_env_init_session() {
      175      local logs_base="$1"
      176      local prefix="${2:-oracle}"
      177  
      178      # Use session.sh session management
```

**Decisão**: 

### 161 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:188` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      184  }
      185  
      186  # oracle_env_get_session_dir - Get current session directory
      187  # Usage: DIR=$(oracle_env_get_session_dir)
>>>   188  oracle_env_get_session_dir() {
      189      echo "${SESSION_DIR:-}"
      190  }
      191  
      192  # oracle_env_get_session_id - Get current session ID
```

**Decisão**: 

### 162 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:194` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      190  }
      191  
      192  # oracle_env_get_session_id - Get current session ID
      193  # Usage: ID=$(oracle_env_get_session_id)
>>>   194  oracle_env_get_session_id() {
      195      echo "${SESSION_ID:-}"
      196  }
      197  
      198  #===============================================================================
```

**Decisão**: 

### 163 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:212` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      208  #   --require-sid       Require ORACLE_SID to be set
      209  #   --require-sqlplus   Require sqlplus binary
      210  #   --require-rman      Require rman binary
      211  #   --require-datapump  Require impdp/expdp binaries
>>>   212  oracle_env_init() {
      213      local config_file=""
      214      local logs_dir=""
      215      local logs_prefix="oracle"
      216      local require_args=()
```

**Decisão**: 

### 164 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:219` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      215      local logs_prefix="oracle"
      216      local require_args=()
      217      
      218      while [[ $# -gt 0 ]]; do
>>>   219          case "$1" in
      220              --config)
      221                  config_file="$2"
      222                  shift 2
      223                  ;;
```

**Decisão**: 

### 165 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:233` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      229                  logs_prefix="$2"
      230                  shift 2
      231                  ;;
      232              --require-sid|--require-sqlplus|--require-rman|--require-datapump)
>>>   233                  require_args+=("$1")
      234                  shift
      235                  ;;
      236              *)
      237                  warn "Unknown option: $1"
```

**Decisão**: 

### 166 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:237` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      233                  require_args+=("$1")
      234                  shift
      235                  ;;
      236              *)
>>>   237                  warn "Unknown option: $1"
      238                  shift
      239                  ;;
      240          esac
      241      done
```

**Decisão**: 

### 167 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:294` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      290  #   --oracle-config FILE  Load Oracle configuration
      291  #   --oracle-require-sid  Require ORACLE_SID
      292  #   --oracle-require-sql  Require sqlplus
      293  #   --oracle-require-rman Require rman
>>>   294  oracle_env_setup() {
      295      local core_args=()
      296      local oracle_config=""
      297      local oracle_require_args=()
      298      
```

**Decisão**: 

### 168 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:300` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      296      local oracle_config=""
      297      local oracle_require_args=()
      298      
      299      while [[ $# -gt 0 ]]; do
>>>   300          case "$1" in
      301              # Core options
      302              --logdir|--logbase|--session-dir|--session-prefix|--queue-max)
      303                  core_args+=("$1" "$2")
      304                  shift 2
```

**Decisão**: 

### 169 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:303` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      299      while [[ $# -gt 0 ]]; do
      300          case "$1" in
      301              # Core options
      302              --logdir|--logbase|--session-dir|--session-prefix|--queue-max)
>>>   303                  core_args+=("$1" "$2")
      304                  shift 2
      305                  ;;
      306              --enable-err-trap|--no-queue-init|--no-session-init|--no-log-init)
      307                  core_args+=("$1")
```

**Decisão**: 

### 170 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:303` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      299      while [[ $# -gt 0 ]]; do
      300          case "$1" in
      301              # Core options
      302              --logdir|--logbase|--session-dir|--session-prefix|--queue-max)
>>>   303                  core_args+=("$1" "$2")
      304                  shift 2
      305                  ;;
      306              --enable-err-trap|--no-queue-init|--no-session-init|--no-log-init)
      307                  core_args+=("$1")
```

**Decisão**: 

### 171 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:307` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      303                  core_args+=("$1" "$2")
      304                  shift 2
      305                  ;;
      306              --enable-err-trap|--no-queue-init|--no-session-init|--no-log-init)
>>>   307                  core_args+=("$1")
      308                  shift
      309                  ;;
      310              # Oracle options
      311              --oracle-config)
```

**Decisão**: 

### 172 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:332` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      328                  oracle_require_args+=("--require-datapump")
      329                  shift
      330                  ;;
      331              *)
>>>   332                  warn "Unknown option: $1"
      333                  shift
      334                  ;;
      335          esac
      336      done
```

**Decisão**: 

### 173 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:369` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      365  
      366  # oracle_env_get_info - Get Oracle environment information as associative array
      367  # Usage: eval "$(oracle_env_get_info)"
      368  #        echo "${ORACLE_ENV_INFO[ORACLE_HOME]}"
>>>   369  oracle_env_get_info() {
      370      echo "declare -A ORACLE_ENV_INFO"
      371      echo "ORACLE_ENV_INFO[ORACLE_HOME]=\"${ORACLE_HOME:-}\""
      372      echo "ORACLE_ENV_INFO[ORACLE_BASE]=\"${ORACLE_BASE:-}\""
      373      echo "ORACLE_ENV_INFO[ORACLE_SID]=\"${ORACLE_SID:-}\""
```

**Decisão**: 

### 174 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:383` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      379  }
      380  
      381  # oracle_env_print_info - Print Oracle environment information
      382  # Usage: oracle_env_print_info
>>>   383  oracle_env_print_info() {
      384      oracle_core_print_env
      385      
      386      if [[ -n "${SESSION_ID:-}" ]]; then
      387          echo
```

**Decisão**: 

### 175 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:406` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      402  }
      403  
      404  # oracle_env_print_config_vars - Print Oracle configuration variables
      405  # Usage: oracle_env_print_config_vars
>>>   406  oracle_env_print_config_vars() {
      407      config_print \
      408          "ORACLE_HOME" \
      409          "ORACLE_BASE" \
      410          "ORACLE_SID" \
```

**Decisão**: 

### 176 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:423` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      419  #===============================================================================
      420  
      421  # oracle_env_switch_sid - Switch to a different SID
      422  # Usage: oracle_env_switch_sid "NEWORCL"
>>>   423  oracle_env_switch_sid() {
      424      local new_sid="$1"
      425      local old_sid="${ORACLE_SID:-}"
      426      
      427      # Validate new SID
```

**Decisão**: 

### 177 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:450` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      446  }
      447  
      448  # oracle_env_use_home - Set ORACLE_HOME and update PATH
      449  # Usage: oracle_env_use_home "/u01/app/oracle/product/19c/dbhome_1"
>>>   450  oracle_env_use_home() {
      451      local new_home="$1"
      452      
      453      rt_assert_nonempty "ORACLE_HOME" "${new_home}"
      454      rt_assert_abs_path "ORACLE_HOME" "${new_home}"
```

**Decisão**: 

### 178 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_instance.sh:83` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       79  
       80  # oracle_instance_list_sids - List all running Oracle instances (from PMON)
       81  # Usage: oracle_instance_list_sids | while read sid; do ...; done
       82  # Note: Uses ps -eo args= to get full process name with correct case
>>>    83  oracle_instance_list_sids() {
       84      log_debug "[CHECK] Listing active PMON processes" >&2
       85      ps -eo args= | awk '/^ora_pmon_[A-Za-z0-9_]+$/ {sub(/^ora_pmon_/,""); print}' | sort -u
       86  }
       87  
```

**Decisão**: 

### 179 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_instance.sh:105` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      101  }
      102  
      103  # oracle_instance_is_pmon_running - Check if PMON is running for SID
      104  # Usage: oracle_instance_is_pmon_running [sid] && echo "Running"
>>>   105  oracle_instance_is_pmon_running() {
      106      local sid="${1:-${ORACLE_SID:-}}"
      107      [[ -n "$(oracle_instance_get_pmon "${sid}")" ]]
      108  }
      109  
```

**Decisão**: 

### 180 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_instance.sh:119` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      115  # Usage: oracle_instance_ping [sid]
      116  # Returns: 0=UP, 10=NOT_STARTED, 11=OTHER_ERROR
      117  # Note: All log output goes to stderr
      118  # Uses: oracle_sql_sysdba_ping_sid from oracle_sql.sh
>>>   119  oracle_instance_ping() {
      120      local sid="${1:-${ORACLE_SID:-}}"
      121  
      122      rt_assert_nonempty "sid" "${sid}"
      123  
```

**Decisão**: 

### 181 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:178` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      174      local db_name="${ORACLE_UNQNAME:-}" use_srvctl=0
      175      local retry=1 retry_delay=5
      176      
      177      while [[ $# -gt 0 ]]; do
>>>   178          case "$1" in
      179              --mode)       mode="$2"; shift 2 ;;
      180              --pfile)      pfile="$2"; shift 2 ;;
      181              --sid)        sid="$2"; shift 2 ;;
      182              --db-name)    db_name="$2"; shift 2 ;;
```

**Decisão**: 

### 182 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:186` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      182              --db-name)    db_name="$2"; shift 2 ;;
      183              --use-srvctl) use_srvctl=1; shift ;;
      184              --retry)      retry="$2"; shift 2 ;;
      185              --retry-delay) retry_delay="$2"; shift 2 ;;
>>>   186              *) warn "Unknown option: $1"; shift ;;
      187          esac
      188      done
      189  
      190      rt_assert_nonempty "sid" "${sid}"
```

**Decisão**: 

### 183 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_instance.sh:227` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      223  
      224      local out rc start duration
      225      start=$(date +%s)
      226  
>>>   227      _oracle_instance_startup_exec() {
      228          local _sid="$1" _sql_cmd="$2"
      229          oracle_sql_sysdba_exec_sid_capture out "${_sid}" "whenever sqlerror exit 1
      230  ${_sql_cmd}"
      231      }
```

**Decisão**: 

### 184 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_instance.sh:255` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      251  }
      252  
      253  # oracle_instance_startup_nomount - Start instance in NOMOUNT mode with PFILE
      254  # Usage: oracle_instance_startup_nomount <pfile> [sid]
>>>   255  oracle_instance_startup_nomount() {
      256      local pfile="$1"
      257      local sid="${2:-${ORACLE_SID:-}}"
      258      
      259      oracle_instance_startup --mode nomount --pfile "${pfile}" --sid "${sid}"
```

**Decisão**: 

### 185 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:280` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      276      local db_name="${ORACLE_UNQNAME:-}" use_srvctl=0
      277      local timeout=300
      278      
      279      while [[ $# -gt 0 ]]; do
>>>   280          case "$1" in
      281              --mode)       mode="$2"; shift 2 ;;
      282              --sid)        sid="$2"; shift 2 ;;
      283              --db-name)    db_name="$2"; shift 2 ;;
      284              --use-srvctl) use_srvctl=1; shift ;;
```

**Decisão**: 

### 186 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:286` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      282              --sid)        sid="$2"; shift 2 ;;
      283              --db-name)    db_name="$2"; shift 2 ;;
      284              --use-srvctl) use_srvctl=1; shift ;;
      285              --timeout)    timeout="$2"; shift 2 ;;
>>>   286              *) warn "Unknown option: $1"; shift ;;
      287          esac
      288      done
      289  
      290      rt_assert_nonempty "sid" "${sid}"
```

**Decisão**: 

### 187 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_instance.sh:338` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      334  }
      335  
      336  # oracle_instance_shutdown_abort - Shutdown instance with ABORT
      337  # Usage: oracle_instance_shutdown_abort [sid]
>>>   338  oracle_instance_shutdown_abort() {
      339      local sid="${1:-${ORACLE_SID:-}}"
      340      oracle_instance_shutdown --mode abort --sid "${sid}"
      341  }
      342  
```

**Decisão**: 

### 188 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:360` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      356      local allow_cleanup=0 auto_yes=0
      357      local shutdown_mode="abort"
      358      
      359      while [[ $# -gt 0 ]]; do
>>>   360          case "$1" in
      361              --sid)            sid="$2"; shift 2 ;;
      362              --allow-cleanup)  allow_cleanup=1; shift ;;
      363              --auto-yes)       auto_yes=1; shift ;;
      364              --shutdown-mode)  shutdown_mode="$2"; shift 2 ;;
```

**Decisão**: 

### 189 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:365` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      361              --sid)            sid="$2"; shift 2 ;;
      362              --allow-cleanup)  allow_cleanup=1; shift ;;
      363              --auto-yes)       auto_yes=1; shift ;;
      364              --shutdown-mode)  shutdown_mode="$2"; shift 2 ;;
>>>   365              *) warn "Unknown option: $1"; shift ;;
      366          esac
      367      done
      368  
      369      rt_assert_nonempty "sid" "${sid}"
```

**Decisão**: 

### 190 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:432` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      428      local sid="${ORACLE_SID:-}"
      429      local mode="open" pfile=""
      430      
      431      while [[ $# -gt 0 ]]; do
>>>   432          case "$1" in
      433              --sid)   sid="$2"; shift 2 ;;
      434              --mode)  mode="$2"; shift 2 ;;
      435              --pfile) pfile="$2"; shift 2 ;;
      436              *) warn "Unknown option: $1"; shift ;;
```

**Decisão**: 

### 191 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:436` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      432          case "$1" in
      433              --sid)   sid="$2"; shift 2 ;;
      434              --mode)  mode="$2"; shift 2 ;;
      435              --pfile) pfile="$2"; shift 2 ;;
>>>   436              *) warn "Unknown option: $1"; shift ;;
      437          esac
      438      done
      439  
      440      rt_assert_nonempty "sid" "${sid}"
```

**Decisão**: 

### 192 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_instance.sh:517` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      513      
      514      # Check if RAC
      515      if oracle_cluster_is_rac; then
      516          # Query from database
>>>   517          if ! oracle_core_skip_oracle_cmds && declare -f oracle_sql_sysdba_query >/dev/null 2>&1; then
      518              local thread
      519              thread="$(oracle_sql_sysdba_query "SELECT thread# FROM v\$instance;" 2>/dev/null | tr -d '[:space:]' || echo "")"
      520              if [[ -n "${thread}" ]]; then
      521                  echo "${thread}"
```

**Decisão**: 

### 193 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_instance.sh:554` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      550  #===============================================================================
      551  
      552  # oracle_instance_print_info - Print instance information
      553  # Usage: oracle_instance_print_info [sid]
>>>   554  oracle_instance_print_info() {
      555      local sid="${1:-${ORACLE_SID:-}}"
      556      
      557      echo
      558      echo "==================== Instance Information ===================="
```

**Decisão**: 

### 194 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:89` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       85  #===============================================================================
       86  
       87  # oracle_oci_validate_config - Validate required OCI configuration
       88  # Usage: oracle_oci_validate_config
>>>    89  oracle_oci_validate_config() {
       90      rt_assert_nonempty "OCI_NAMESPACE" "${OCI_NAMESPACE}"
       91      rt_assert_nonempty "OCI_BUCKET_NAME" "${OCI_BUCKET_NAME}"
       92      rt_assert_nonempty "OCI_EXPORT_CREDENTIAL" "${OCI_EXPORT_CREDENTIAL}"
       93      rt_assert_nonempty "OCI_IMPORT_CREDENTIAL" "${OCI_IMPORT_CREDENTIAL}"
```

**Decisão**: 

### 195 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:105` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      101  
      102  # oracle_oci_generate_path - Generate unique migration path with timestamp
      103  # Usage: path=$(oracle_oci_generate_path)
      104  # Returns: Path like "migrate_20260113_143052" or "base/migrate_20260113_143052"
>>>   105  oracle_oci_generate_path() {
      106      local timestamp
      107      timestamp=$(date +%Y%m%d_%H%M%S)
      108  
      109      if [[ -n "${OCI_BASE_PATH}" ]]; then
```

**Decisão**: 

### 196 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:119` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      115  
      116  # oracle_oci_build_url - Build full OCI dumpfile URL
      117  # Usage: url=$(oracle_oci_build_url "migrate_20260113" "parfile_name")
      118  # Returns: Full URL with %L placeholder for Data Pump parallel files
>>>   119  oracle_oci_build_url() {
      120      local oci_path="$1"
      121      local parfile_name="$2"
      122  
      123      rt_assert_nonempty "oci_path" "${oci_path}"
```

**Decisão**: 

### 197 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:132` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      128  }
      129  
      130  # oracle_oci_build_object_path - Build object path (without URL prefix)
      131  # Usage: path=$(oracle_oci_build_object_path "migrate_20260113" "file.dmp")
>>>   132  oracle_oci_build_object_path() {
      133      local oci_path="$1"
      134      local filename="$2"
      135      echo "${oci_path}/${filename}"
      136  }
```

**Decisão**: 

### 198 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:144` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      140  #===============================================================================
      141  
      142  # oracle_oci_mark_ready - Mark export as complete (for import coordination)
      143  # Usage: oracle_oci_mark_ready "log_dir" "parfile_name" "exit_code"
>>>   144  oracle_oci_mark_ready() {
      145      local log_dir="$1"
      146      local parfile_name="$2"
      147      local exit_code="${3:-0}"
      148      
```

**Decisão**: 

### 199 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:173` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      169  }
      170  
      171  # oracle_oci_get_status - Get export status from ready file
      172  # Usage: status=$(oracle_oci_get_status "log_dir" "parfile_name")
>>>   173  oracle_oci_get_status() {
      174      local log_dir="$1"
      175      local parfile_name="$2"
      176      
      177      if queue_is_ready "${log_dir}/exports" "${parfile_name}"; then
```

**Decisão**: 

### 200 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:190` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      186  #===============================================================================
      187  
      188  # oracle_oci_cli_available - Check if OCI CLI is available
      189  # Usage: if oracle_oci_cli_available; then ...
>>>   190  oracle_oci_cli_available() {
      191      has_cmd oci
      192  }
      193  
      194  # oracle_oci_list_objects - List objects in bucket path (requires OCI CLI)
```

**Decisão**: 

### 201 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:245` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      241  #===============================================================================
      242  
      243  # oracle_oci_print_config - Print OCI configuration summary
      244  # Usage: oracle_oci_print_config
>>>   245  oracle_oci_print_config() {
      246      echo
      247      echo "==================== OCI Configuration ===================="
      248      runtime_print_kv "OCI_BASE_URL" "${OCI_BASE_URL}"
      249      runtime_print_kv "OCI_NAMESPACE" "${OCI_NAMESPACE}"
```

**Decisão**: 

### 202 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_preflight.sh:258` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      254  	local target_db=$(config_resolve TARGET_DB_UNIQUE_NAME "")
      255  
      256  	# Prevent migration to same database
      257  	if [[ -n "$source_db" ]] && [[ -n "$target_db" ]]; then
>>>   258  		if [[ "$source_db" == "$target_db" ]]; then
      259  			log_error "[PREFLIGHT] Source and target databases are identical!"
      260  			log_error "[PREFLIGHT] This would cause data loss (safety check failed)"
      261  			return 1
      262  		fi
```

**Decisão**: 

### 203 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:48` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       44  #===============================================================================
       45  # SECTION 1: Internal Helpers & Fail Early
       46  #===============================================================================
       47  
>>>    48  _rman_ensure_mounted() {
       49      # Query actual database state from v$instance.status (STARTED/MOUNTED/OPEN)
       50      local state
       51      state=$(oracle_sql_sysdba_query "select status from v\$instance;" 2>/dev/null | tr -d '[:space:]')
       52      [[ "${state}" == "MOUNTED" || "${state}" == "OPEN" ]] || \
```

**Decisão**: 

### 204 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:56` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       52      [[ "${state}" == "MOUNTED" || "${state}" == "OPEN" ]] || \
       53          die "Banco de dados precisa estar em MOUNT ou OPEN para esta operacao (Atual: ${state})"
       54  }
       55  
>>>    56  _rman_validate_discovery() {
       57      local disc="${1:-${DISC:-}}"
       58      [[ -n "${disc}" ]] || die "Variavel DISC nao definida"
       59      [[ -f "${disc}" ]] || die "Arquivo de descoberta nao encontrado: ${disc}"
       60  }
```

**Decisão**: 

### 205 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:62` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       58      [[ -n "${disc}" ]] || die "Variavel DISC nao definida"
       59      [[ -f "${disc}" ]] || die "Arquivo de descoberta nao encontrado: ${disc}"
       60  }
       61  
>>>    62  _rman_clean_name() {
       63      local path="${1?ERROR: Missing required parameter: path}"
       64      local ftype="${2:-dbf}"
       65      local fname="${path##*/}"
       66  
```

**Decisão**: 

### 206 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:80` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       76  #===============================================================================
       77  # SECTION 2: Channel Management
       78  #===============================================================================
       79  
>>>    80  oracle_rman_auto_channels() {
       81      local n; n="$(nproc 2>/dev/null || echo 4)"
       82      if [[ -z "${RMAN_CHANNELS_OVERRIDE:-}" ]]; then
       83          RMAN_CHANNELS=$(( n >= 8 ? 8 : (n >= 4 ? 4 : n) ))
       84          log "[AUTO] RMAN_CHANNELS=${RMAN_CHANNELS} (CPUs: ${n})"
```

**Decisão**: 

### 207 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:91` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       87          log "[CONFIG] RMAN_CHANNELS=${RMAN_CHANNELS} (Manual)"
       88      fi
       89  }
       90  
>>>    91  oracle_rman_channels_alloc() {
       92      local i; for i in $(seq 1 "${RMAN_CHANNELS:-4}"); do
       93          echo "  allocate channel c${i} device type disk;"
       94      done
       95  }
```

**Decisão**: 

### 208 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:97` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       93          echo "  allocate channel c${i} device type disk;"
       94      done
       95  }
       96  
>>>    97  oracle_rman_channels_release() {
       98      local i; for i in $(seq 1 "${RMAN_CHANNELS:-4}"); do
       99          echo "  release channel c${i};"
      100      done
      101  }
```

**Decisão**: 

### 209 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:131` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      127      fi
      128      return 1
      129  }
      130  
>>>   131  oracle_rman_backup_discover() {
      132      local root="${1?ERROR: Missing required parameter: root}"
      133      local max_depth="${2:-10}"
      134  
      135      # Track operation
```

**Decisão**: 

### 210 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:178` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      174  # Detect what's in the RMAN catalog after cataloging
      175  # Must be called AFTER catalog phase when database is MOUNTED
      176  # Sets BACKUP_TYPE based on actual catalog contents
      177  #-------------------------------------------------------------------------------
>>>   178  oracle_rman_detect_catalog_contents() {
      179      _rman_ensure_mounted
      180  
      181      log "[CATALOG-DETECT] Querying catalog for available backup types..."
      182  
```

**Decisão**: 

### 211 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:245` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      241  #===============================================================================
      242  # SECTION 4: Unified Transformation Engine
      243  #===============================================================================
      244  
>>>   245  oracle_rman_init_transformation() {
      246      local disc="${1:-${DISC:-}}"
      247      _rman_validate_discovery "${disc}"
      248  
      249      # Track operation
```

**Decisão**: 

### 212 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:334` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      330  
      331      report_track_step_done 0 "Built ${total_trans} transformations (${df_count} DF, ${tf_count} TF, ${rl_count} RL)"
      332  }
      333  
>>>   334  oracle_rman_build_newname_lines() {
      335      if [[ ${#_RMAN_TRANS_KEYS[@]} -eq 0 ]]; then oracle_rman_init_transformation; fi
      336      for key in "${_RMAN_TRANS_KEYS[@]}"; do
      337          local id="${key%|*}" type="${_RMAN_TRANS_TYPE[$key]}"
      338          [[ "${type}" == "RL" ]] && continue || true
```

**Decisão**: 

### 213 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:345` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      341          printf "  set newname for %s %s to '%s';\n" "${cmd}" "${id}" "${_RMAN_TRANS_DST[$key]}"
      342      done
      343  }
      344  
>>>   345  oracle_rman_build_redo_rename() {
      346      if [[ ${#_RMAN_TRANS_KEYS[@]} -eq 0 ]]; then oracle_rman_init_transformation; fi
      347      for key in "${_RMAN_TRANS_KEYS[@]}"; do
      348          [[ "${_RMAN_TRANS_TYPE[$key]}" == "RL" ]] || continue
      349          printf "alter database rename file '%s' to '%s';\n" "${_RMAN_TRANS_SRC[$key]}" "${_RMAN_TRANS_DST[$key]}"
```

**Decisão**: 

### 214 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:353` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      349          printf "alter database rename file '%s' to '%s';\n" "${_RMAN_TRANS_SRC[$key]}" "${_RMAN_TRANS_DST[$key]}"
      350      done
      351  }
      352  
>>>   353  oracle_rman_build_tempfile_rename() {
      354      if [[ ${#_RMAN_TRANS_KEYS[@]} -eq 0 ]]; then oracle_rman_init_transformation; fi
      355      for key in "${_RMAN_TRANS_KEYS[@]}"; do
      356          [[ "${_RMAN_TRANS_TYPE[$key]}" == "TF" ]] || continue
      357          # Rename tempfile path in controlfile (same as redo logs)
```

**Decisão**: 

### 215 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:366` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      362  #===============================================================================
      363  # SECTION 5: RMAN Operations
      364  #===============================================================================
      365  
>>>   366  oracle_rman_generate_discovery_map() {
      367      local output="${1:-${DISC:-/tmp/discovery_map.txt}}"
      368  
      369      # Track operation
      370      report_track_step "Generate RMAN discovery map"
```

**Decisão**: 

### 216 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:506` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      502  
      503      return "${rc}"
      504  }
      505  
>>>   506  oracle_rman_write_cmdfile_run() {
      507      local file="$1"
      508      local dbid="${2:-}"
      509      local post="${3:-}"
      510      local body; body="$(cat)"
```

**Decisão**: 

### 217 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:527` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      523  #===============================================================================
      524  # SECTION 6: Summary & Previews
      525  #===============================================================================
      526  
>>>   527  oracle_rman_print_discovery_summary() {
      528      if [[ ${#_RMAN_TRANS_KEYS[@]} -eq 0 ]]; then oracle_rman_init_transformation; fi
      529      
      530      local df=0 tf=0 rl=0
      531      for key in "${_RMAN_TRANS_KEYS[@]}"; do
```

**Decisão**: 

### 218 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:555` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      551  _RMAN_PITR_MAX=""
      552  _RMAN_PITR_MIN_SCN=""
      553  _RMAN_PITR_MAX_SCN=""
      554  
>>>   555  oracle_rman_print_restore_options() {
      556      echo
      557      echo "================================================================"
      558      echo "  RESTORE OPTIONS"
      559      echo "================================================================"
```

**Decisão**: 

### 219 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:714` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      710      sed -n "1,${max_lines}p" "${cmdfile}" | cat -n
      711      echo "─────────────────────────────────────────────────────────────"
      712  }
      713  
>>>   714  oracle_rman_generate_post_restore_sql() {
      715      local file="$1"
      716      {
      717          echo "-- Post-Restore SQL (Auto-generated)"
      718          echo "-- Order: Rename files (MOUNT) -> OPEN RESETLOGS"
```

**Decisão**: 

### 220 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:770` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      766  #===============================================================================
      767  # SECTION 7: Reports & Window
      768  #===============================================================================
      769  
>>>   770  oracle_rman_get_restore_window() {
      771      _rman_ensure_mounted
      772      # Query restore window from multiple sources to handle both:
      773      # 1. RMAN backup sets (V$BACKUP_SET, V$BACKUP_REDOLOG)
      774      # 2. Image copies / cataloged files (V$DATAFILE_COPY, V$ARCHIVED_LOG)
```

**Decisão**: 

### 221 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:797` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      793          );
      794      "
      795  }
      796  
>>>   797  oracle_rman_print_transformation_plan() {
      798      if [[ ${#_RMAN_TRANS_KEYS[@]} -eq 0 ]]; then oracle_rman_init_transformation; fi
      799      log_block_start "TRANSFORMATION PLAN"
      800      printf "  %-4s | %-10s | %-40s -> %s\n" "ID" "TYPE" "SOURCE" "DESTINATION"
      801      echo "  ------------------------------------------------------------------------------------------------"
```

**Decisão**: 

### 222 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:849` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      845  # Notes:
      846  #   - Uses LOGDIR if defined (from session_init)
      847  #   - Falls back to /tmp if LOGDIR not set
      848  #   - File format: bash source-able (key="value" per line)
>>>   849  _rman_state_file() {
      850      # State no diretório pai (por SID) se LOGDIR tem subdir de sessão
      851      local base="${LOGDIR:-/tmp}"
      852      # Se LOGDIR termina com /YYYYMMDD_HHMMSS, usa o pai
      853      if [[ "${base}" =~ /[0-9]{8}_[0-9]{6}$ ]]; then
```

**Decisão**: 

### 223 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:913` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      909  # Notes:
      910  #   - Empty values are allowed
      911  #   - Values are double-quoted in file (bash source-safe)
      912  #   - Old value is completely replaced (not merged)
>>>   913  _rman_state_set() {
      914      local key="${1?ERROR: _rman_state_set requires key}"
      915      local value="${2:-}"
      916      local state_file
      917      state_file=$(_rman_state_file)
```

**Decisão**: 

### 224 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:956` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      952  #   - Uses grep + head -1 (first match if duplicates)
      953  #   - Extracts value between double quotes (cut -d'"' -f2)
      954  #   - Tolerates missing state file (returns default)
      955  #   - Performance: O(n) where n = lines in state file
>>>   956  _rman_state_get() {
      957      local key="${1?ERROR: _rman_state_get requires key}"
      958      local default="${2:-}"
      959      local state_file
      960      state_file=$(_rman_state_file)
```

**Decisão**: 

### 225 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:991` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      987  # Notes:
      988  #   - Checks {STEP}_COMPLETED variable
      989  #   - Value "1" means success, any other value means incomplete
      990  #   - Used by oracle_rman_exec_with_state for skip logic
>>>   991  _rman_state_step_completed() {
      992      local step="${1?ERROR: _rman_state_step_completed requires step name}"
      993      local completed
      994      completed=$(_rman_state_get "${step}_COMPLETED" "0")
      995      [[ "${completed}" == "1" ]]
```

**Decisão**: 

### 226 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_rman.sh:1058` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
     1054      shift 4
     1055  
     1056      local skip_if_done=1 force=0
     1057      while [[ $# -gt 0 ]]; do
>>>  1058          case "$1" in
     1059              --skip-if-done) skip_if_done=1 ;;
     1060              --force) force=1; skip_if_done=0 ;;
     1061              *) break ;;
     1062          esac
```

**Decisão**: 

### 227 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_rman.sh:1068` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
     1064      done
     1065  
     1066      # Check if already completed (unless --force)
     1067      if [[ ${skip_if_done} -eq 1 && ${force} -eq 0 ]]; then
>>>  1068          if _rman_state_step_completed "${step_name}"; then
     1069              local prev_log
     1070              prev_log=$(_rman_state_get "${step_name}_LOG")
     1071              log_info "[SKIP] ${desc}: Already completed (log: ${prev_log})"
     1072              report_item "skip" "${desc}" "Already completed in previous run" 2>/dev/null || true
```

**Decisão**: 

### 228 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_wallet.sh:86` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       82  }
       83  
       84  # wallet_set_location - Set global wallet location preference
       85  # Usage: wallet_set_location "/path/to/wallet"
>>>    86  wallet_set_location() {
       87  	local wallet_dir="$1"
       88  	# Just a wrapper for now, might store in config later
       89  	wallet_configure_env "${wallet_dir}"
       90  }
```

**Decisão**: 

### 229 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:43` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       39  #===============================================================================
       40  
       41  # queue_init - Initialize queue state
       42  # Usage: queue_init [max_concurrent]
>>>    43  queue_init() {
       44      QUEUE_MAX_CONCURRENT="${1:-4}"
       45      QUEUE_ACTIVE_COUNT=0
       46      QUEUE_PID_TO_TYPE=()
       47      QUEUE_PID_TO_INDEX=()
```

**Decisão**: 

### 230 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:53` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       49  }
       50  
       51  # queue_add - Register a deferred queue item and return its id.
       52  # Usage: queue_add "command" ["name"]
>>>    53  queue_add() {
       54      local command="${1?ERROR: queue_add requires command parameter}"
       55      local name="${2:-job}"
       56      local job_id
       57      job_id="$(date +%s%N)_${name//[^a-zA-Z0-9_]/_}"
```

**Decisão**: 

### 231 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:66` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       62  }
       63  
       64  # queue_status - Print current queue state.
       65  # Usage: queue_status
>>>    66  queue_status() {
       67      printf 'active=%s max=%s queued=%s\n' \
       68          "${QUEUE_ACTIVE_COUNT}" \
       69          "${QUEUE_MAX_CONCURRENT}" \
       70          "${#QUEUE_PID_TO_TYPE[@]}"
```

**Decisão**: 

### 232 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:75` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       71  }
       72  
       73  # queue_can_start - Check if queue has capacity
       74  # Usage: if queue_can_start; then ...
>>>    75  queue_can_start() {
       76      [[ ${QUEUE_ACTIVE_COUNT} -lt ${QUEUE_MAX_CONCURRENT} ]]
       77  }
       78  
       79  # queue_register_job - Register a background job
```

**Decisão**: 

### 233 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:81` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       77  }
       78  
       79  # queue_register_job - Register a background job
       80  # Usage: queue_register_job "$!" "export" "0" "parfile_name"
>>>    81  queue_register_job() {
       82      local pid="$1"
       83      local job_type="$2"
       84      local index="$3"
       85      local name="${4:-job_${index}}"
```

**Decisão**: 

### 234 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:95` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       91  }
       92  
       93  # queue_unregister_job - Remove job from tracking
       94  # Usage: queue_unregister_job "$pid"
>>>    95  queue_unregister_job() {
       96      local pid="$1"
       97      unset "QUEUE_PID_TO_TYPE[${pid}]"
       98      unset "QUEUE_PID_TO_INDEX[${pid}]"
       99      unset "QUEUE_PID_TO_NAME[${pid}]"
```

**Decisão**: 

### 235 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:121` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      117  }
      118  
      119  # queue_wait_all - Wait for all jobs to complete
      120  # Usage: queue_wait_all
>>>   121  queue_wait_all() {
      122      while [[ ${QUEUE_ACTIVE_COUNT} -gt 0 ]]; do
      123          local completed_pid
      124          completed_pid=$(queue_wait_any)
      125          [[ -n "${completed_pid}" ]] && queue_unregister_job "${completed_pid}"
```

**Decisão**: 

### 236 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:131` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      127  }
      128  
      129  # queue_wait - Public wait API for all active jobs.
      130  # Usage: queue_wait
>>>   131  queue_wait() {
      132      queue_wait_all
      133  }
      134  
      135  # queue_get_job_info - Get info about a job
```

**Decisão**: 

### 237 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:137` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      133  }
      134  
      135  # queue_get_job_info - Get info about a job
      136  # Usage: read -r type index name < <(queue_get_job_info "$pid")
>>>   137  queue_get_job_info() {
      138      local pid="$1"
      139      echo "${QUEUE_PID_TO_TYPE[${pid}]:-} ${QUEUE_PID_TO_INDEX[${pid}]:-} ${QUEUE_PID_TO_NAME[${pid}]:-}"
      140  }
      141  
```

**Decisão**: 

### 238 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:144` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      140  }
      141  
      142  # queue_active_pids - Get list of active PIDs
      143  # Usage: for pid in $(queue_active_pids); do ...
>>>   144  queue_active_pids() {
      145      echo "${!QUEUE_PID_TO_TYPE[@]}"
      146  }
      147  
      148  #===============================================================================
```

**Decisão**: 

### 239 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:155` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      151  
      152  # queue_run_parallel - Run commands in parallel with max concurrency
      153  # Usage: queue_run_parallel 4 command_callback "${items[@]}"
      154  # callback receives: index item
>>>   155  queue_run_parallel() {
      156      local max_concurrent="$1"
      157      local callback="$2"
      158      shift 2
      159      local items=("$@")
```

**Decisão**: 

### 240 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:220` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      216  #===============================================================================
      217  
      218  # queue_print_status - Print current queue status
      219  # Usage: queue_print_status "Export" 5 10
>>>   220  queue_print_status() {
      221      local phase="$1"
      222      local completed="$2"
      223      local total="$3"
      224  
```

**Decisão**: 

### 241 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:240` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      236  #===============================================================================
      237  
      238  # queue_mark_ready - Create ready marker file
      239  # Usage: queue_mark_ready "/path/to/markers" "job_name" "0"
>>>   240  queue_mark_ready() {
      241      local marker_dir="$1"
      242      local job_name="$2"
      243      local exit_code="${3:-0}"
      244  
```

**Decisão**: 

### 242 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:255` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      251  }
      252  
      253  # queue_wait_ready - Wait for ready marker
      254  # Usage: queue_wait_ready "/path/to/markers" "job_name" [interval]
>>>   255  queue_wait_ready() {
      256      local marker_dir="$1"
      257      local job_name="$2"
      258      local interval="${3:-5}"
      259  
```

**Decisão**: 

### 243 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:271` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      267  }
      268  
      269  # queue_is_ready - Check if job is ready (non-blocking)
      270  # Usage: if queue_is_ready "/path/to/markers" "job_name"; then ...
>>>   271  queue_is_ready() {
      272      local marker_dir="$1"
      273      local job_name="$2"
      274      [[ -f "${marker_dir}/${job_name}.READY" ]]
      275  }
```

**Decisão**: 

### 244 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:52` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       48  
       49  # on_err - Error trap handler for 'set -e' scripts
       50  # Usage: trap 'on_err $LINENO "$BASH_COMMAND"' ERR
       51  # Note: logging.sh is always loaded first, no fallback needed
>>>    52  on_err() {
       53      local exit_code=$?
       54      local line="$1"
       55      local cmd="$2"
       56      
```

**Decisão**: 

### 245 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:64` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       60  }
       61  
       62  # runtime_enable_err_trap - Enable error trap with on_err handler
       63  # Usage: runtime_enable_err_trap
>>>    64  runtime_enable_err_trap() {
       65      trap 'on_err $LINENO "$BASH_COMMAND"' ERR
       66  }
       67  
       68  #===============================================================================
```

**Decisão**: 

### 246 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:72` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       68  #===============================================================================
       69  # SECTION 2: Command Validation
       70  # need_cmd - Assert command exists or die
       71  # Usage: need_cmd sqlplus
>>>    72  need_cmd() {
       73      command -v "$1" >/dev/null 2>&1 || die "Comando nao encontrado: $1"
       74  }
       75  
       76  # require_cmds - Assert multiple commands exist
```

**Decisão**: 

### 247 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:73` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       69  # SECTION 2: Command Validation
       70  # need_cmd - Assert command exists or die
       71  # Usage: need_cmd sqlplus
       72  need_cmd() {
>>>    73      command -v "$1" >/dev/null 2>&1 || die "Comando nao encontrado: $1"
       74  }
       75  
       76  # require_cmds - Assert multiple commands exist
       77  # Usage: require_cmds sqlplus rman awk sed
```

**Decisão**: 

### 248 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:73` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       69  # SECTION 2: Command Validation
       70  # need_cmd - Assert command exists or die
       71  # Usage: need_cmd sqlplus
       72  need_cmd() {
>>>    73      command -v "$1" >/dev/null 2>&1 || die "Comando nao encontrado: $1"
       74  }
       75  
       76  # require_cmds - Assert multiple commands exist
       77  # Usage: require_cmds sqlplus rman awk sed
```

**Decisão**: 

### 249 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:78` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       74  }
       75  
       76  # require_cmds - Assert multiple commands exist
       77  # Usage: require_cmds sqlplus rman awk sed
>>>    78  require_cmds() {
       79      for c in "$@"; do
       80          need_cmd "${c}"
       81      done
       82  }
```

**Decisão**: 

### 250 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:86` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       82  }
       83  
       84  # has_cmd - Check if command exists (returns boolean)
       85  # Usage: has_cmd timeout && timeout 10 cmd || cmd
>>>    86  has_cmd() {
       87      command -v "$1" >/dev/null 2>&1
       88  }
       89  
       90  #===============================================================================
```

**Decisão**: 

### 251 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:87` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       83  
       84  # has_cmd - Check if command exists (returns boolean)
       85  # Usage: has_cmd timeout && timeout 10 cmd || cmd
       86  has_cmd() {
>>>    87      command -v "$1" >/dev/null 2>&1
       88  }
       89  
       90  #===============================================================================
       91  # SECTION 3: Validators
```

**Decisão**: 

### 252 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:96` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       92  #===============================================================================
       93  
       94  # rt_assert_nonempty - Assert variable is not empty
       95  # Usage: rt_assert_nonempty "VAR_NAME" "${VAR_VALUE}"
>>>    96  rt_assert_nonempty() {
       97      [[ -n "${2:-}" ]] || die "${1} vazio."
       98  }
       99  
      100  # rt_assert_abs_path - Assert path is absolute
```

**Decisão**: 

### 253 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:102` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       98  }
       99  
      100  # rt_assert_abs_path - Assert path is absolute
      101  # Usage: rt_assert_abs_path "CONFIG_PATH" "${CONFIG_PATH}"
>>>   102  rt_assert_abs_path() {
      103      [[ "${2}" == /* ]] || die "${1} deve ser absoluto: ${2}"
      104  }
      105  
      106  # rt_assert_dir_exists - Assert directory exists
```

**Decisão**: 

### 254 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:108` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      104  }
      105  
      106  # rt_assert_dir_exists - Assert directory exists
      107  # Usage: rt_assert_dir_exists "BACKUP_DIR" "${BACKUP_DIR}"
>>>   108  rt_assert_dir_exists() {
      109      [[ -d "${2}" ]] || die "${1} nao existe: ${2}"
      110  }
      111  
      112  # rt_assert_file_exists - Assert file exists
```

**Decisão**: 

### 255 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:114` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      110  }
      111  
      112  # rt_assert_file_exists - Assert file exists
      113  # Usage: rt_assert_file_exists "CONFIG_FILE" "${CONFIG_FILE}"
>>>   114  rt_assert_file_exists() {
      115      [[ -f "${2}" ]] || die "${1} nao existe: ${2}"
      116  }
      117  
      118  # rt_assert_enum - Assert value is one of allowed values
```

**Decisão**: 

### 256 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:131` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      127  }
      128  
      129  # rt_assert_bool01 - Assert value is 0 or 1
      130  # Usage: rt_assert_bool01 "ENABLED" "${ENABLED}"
>>>   131  rt_assert_bool01() {
      132      [[ "${2}" == "0" || "${2}" == "1" ]] || die "${1} invalido: '${2}' (use 0|1)"
      133  }
      134  
      135  # rt_assert_uint - Assert value is unsigned integer
```

**Decisão**: 

### 257 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:137` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      133  }
      134  
      135  # rt_assert_uint - Assert value is unsigned integer
      136  # Usage: rt_assert_uint "COUNT" "${COUNT}"
>>>   137  rt_assert_uint() {
      138      [[ "${2}" =~ ^[0-9]+$ ]] || die "${1} invalido: '${2}' (deve ser inteiro)"
      139  }
      140  
      141  # rt_assert_sid_token - Assert value is valid SID token
```

**Decisão**: 

### 258 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:143` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      139  }
      140  
      141  # rt_assert_sid_token - Assert value is valid SID token
      142  # Usage: rt_assert_sid_token "SID" "${SID}"
>>>   143  rt_assert_sid_token() {
      144      [[ "${2}" =~ ^[A-Za-z0-9_]+$ ]] || die "${1} invalido: '${2}' ([A-Za-z0-9_])"
      145  }
      146  
      147  # rt_assert_regex - Assert value matches regex pattern
```

**Decisão**: 

### 259 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:149` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      145  }
      146  
      147  # rt_assert_regex - Assert value matches regex pattern
      148  # Usage: rt_assert_regex "EMAIL" "${EMAIL}" '^[a-z]+@[a-z]+\.[a-z]+$'
>>>   149  rt_assert_regex() {
      150      local name="$1" val="$2" pattern="$3"
      151      [[ "${val}" =~ ${pattern} ]] || die "${1} invalido: '${val}' (pattern: ${pattern})"
      152  }
      153  
```

**Decisão**: 

### 260 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:180` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      176  #===============================================================================
      177  
      178  # runtime_lock_file - Acquire exclusive lock via file
      179  # Usage: runtime_lock_file "/tmp/myapp.lock"
>>>   180  runtime_lock_file() {
      181      local lf="$1"
      182      mkdir -p "$(dirname "${lf}")"
      183      if [[ -f "${lf}" ]]; then
      184          local p
```

**Decisão**: 

### 261 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:198` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      194  }
      195  
      196  # runtime_unlock_file - Release lock file
      197  # Usage: runtime_unlock_file "/tmp/myapp.lock"
>>>   198  runtime_unlock_file() {
      199      rm -f "$1"
      200  }
      201  
      202  #===============================================================================
```

**Decisão**: 

### 262 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:199` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      195  
      196  # runtime_unlock_file - Release lock file
      197  # Usage: runtime_unlock_file "/tmp/myapp.lock"
      198  runtime_unlock_file() {
>>>   199      rm -f "$1"
      200  }
      201  
      202  #===============================================================================
      203  # SECTION 6: Retry & Timeout
```

**Decisão**: 

### 263 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:227` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      223  }
      224  
      225  # runtime_timeout - Run command with timeout (if available)
      226  # Usage: runtime_timeout SECONDS command args...
>>>   227  runtime_timeout() {
      228      local seconds="$1"
      229      shift
      230      has_cmd timeout && timeout "${seconds}" "$@" || "$@"
      231  }
```

**Decisão**: 

### 264 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:239` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      235  #===============================================================================
      236  
      237  # runtime_fs_available_gb - Get available space in GB
      238  # Usage: avail=$(runtime_fs_available_gb /path)
>>>   239  runtime_fs_available_gb() {
      240      df -PB1 "$1" 2>/dev/null | awk 'NR==2{print int($4/1024/1024/1024)}'
      241  }
      242  
      243  # runtime_fs_used_percent - Get used space percentage
```

**Decisão**: 

### 265 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:240` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      236  
      237  # runtime_fs_available_gb - Get available space in GB
      238  # Usage: avail=$(runtime_fs_available_gb /path)
      239  runtime_fs_available_gb() {
>>>   240      df -PB1 "$1" 2>/dev/null | awk 'NR==2{print int($4/1024/1024/1024)}'
      241  }
      242  
      243  # runtime_fs_used_percent - Get used space percentage
      244  # Usage: used=$(runtime_fs_used_percent /path)
```

**Decisão**: 

### 266 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:245` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      241  }
      242  
      243  # runtime_fs_used_percent - Get used space percentage
      244  # Usage: used=$(runtime_fs_used_percent /path)
>>>   245  runtime_fs_used_percent() {
      246      df -P "$1" 2>/dev/null | awk 'NR==2{gsub(/%/,"",$5); print $5}'
      247  }
      248  
      249  # runtime_ensure_dir - Create directory if not exists
```

**Decisão**: 

### 267 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:246` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      242  
      243  # runtime_fs_used_percent - Get used space percentage
      244  # Usage: used=$(runtime_fs_used_percent /path)
      245  runtime_fs_used_percent() {
>>>   246      df -P "$1" 2>/dev/null | awk 'NR==2{gsub(/%/,"",$5); print $5}'
      247  }
      248  
      249  # runtime_ensure_dir - Create directory if not exists
      250  # Usage: runtime_ensure_dir "/path/to/dir"
```

**Decisão**: 

### 268 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:251` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      247  }
      248  
      249  # runtime_ensure_dir - Create directory if not exists
      250  # Usage: runtime_ensure_dir "/path/to/dir"
>>>   251  runtime_ensure_dir() {
      252      [[ -d "$1" ]] || mkdir -p "$1"
      253  }
      254  
      255  # runtime_backup_file - Create timestamped backup of file
```

**Decisão**: 

### 269 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:252` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      248  
      249  # runtime_ensure_dir - Create directory if not exists
      250  # Usage: runtime_ensure_dir "/path/to/dir"
      251  runtime_ensure_dir() {
>>>   252      [[ -d "$1" ]] || mkdir -p "$1"
      253  }
      254  
      255  # runtime_backup_file - Create timestamped backup of file
      256  # Usage: runtime_backup_file "/path/to/file"
```

**Decisão**: 

### 270 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:252` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      248  
      249  # runtime_ensure_dir - Create directory if not exists
      250  # Usage: runtime_ensure_dir "/path/to/dir"
      251  runtime_ensure_dir() {
>>>   252      [[ -d "$1" ]] || mkdir -p "$1"
      253  }
      254  
      255  # runtime_backup_file - Create timestamped backup of file
      256  # Usage: runtime_backup_file "/path/to/file"
```

**Decisão**: 

### 271 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:258` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      254  
      255  # runtime_backup_file - Create timestamped backup of file
      256  # Usage: runtime_backup_file "/path/to/file"
      257  # Note: Always returns 0 (no-op if file doesn't exist)
>>>   258  runtime_backup_file() {
      259      [[ -f "$1" ]] && cp "$1" "$1.bak_$(date +%Y%m%d_%H%M%S)" || true
      260  }
      261  
      262  #===============================================================================
```

**Decisão**: 

### 272 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:259` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      255  # runtime_backup_file - Create timestamped backup of file
      256  # Usage: runtime_backup_file "/path/to/file"
      257  # Note: Always returns 0 (no-op if file doesn't exist)
      258  runtime_backup_file() {
>>>   259      [[ -f "$1" ]] && cp "$1" "$1.bak_$(date +%Y%m%d_%H%M%S)" || true
      260  }
      261  
      262  #===============================================================================
      263  # SECTION 8: Time Utilities
```

**Decisão**: 

### 273 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:259` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      255  # runtime_backup_file - Create timestamped backup of file
      256  # Usage: runtime_backup_file "/path/to/file"
      257  # Note: Always returns 0 (no-op if file doesn't exist)
      258  runtime_backup_file() {
>>>   259      [[ -f "$1" ]] && cp "$1" "$1.bak_$(date +%Y%m%d_%H%M%S)" || true
      260  }
      261  
      262  #===============================================================================
      263  # SECTION 8: Time Utilities
```

**Decisão**: 

### 274 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:259` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      255  # runtime_backup_file - Create timestamped backup of file
      256  # Usage: runtime_backup_file "/path/to/file"
      257  # Note: Always returns 0 (no-op if file doesn't exist)
      258  runtime_backup_file() {
>>>   259      [[ -f "$1" ]] && cp "$1" "$1.bak_$(date +%Y%m%d_%H%M%S)" || true
      260  }
      261  
      262  #===============================================================================
      263  # SECTION 8: Time Utilities
```

**Decisão**: 

### 275 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:268` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      264  #===============================================================================
      265  
      266  # runtime_format_duration - Format seconds as human-readable duration
      267  # Usage: echo "Elapsed: $(runtime_format_duration 3665)"  # "1h 1m 5s"
>>>   268  runtime_format_duration() {
      269      local s="$1"
      270      local h=$((s / 3600))
      271      local m=$(((s % 3600) / 60))
      272      local sec=$((s % 60))
```

**Decisão**: 

### 276 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:284` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      280  }
      281  
      282  # runtime_elapsed_since - Calculate seconds elapsed since timestamp
      283  # Usage: start=$(date +%s); ...; elapsed=$(runtime_elapsed_since $start)
>>>   284  runtime_elapsed_since() {
      285      echo $(($(date +%s) - $1))
      286  }
      287  
      288  #===============================================================================
```

**Decisão**: 

### 277 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:285` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      281  
      282  # runtime_elapsed_since - Calculate seconds elapsed since timestamp
      283  # Usage: start=$(date +%s); ...; elapsed=$(runtime_elapsed_since $start)
      284  runtime_elapsed_since() {
>>>   285      echo $(($(date +%s) - $1))
      286  }
      287  
      288  #===============================================================================
      289  # SECTION 9: Command Execution with Logging
```

**Decisão**: 

### 278 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:395` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      391  # The callback receives the temp file path as first argument
      392  # Example:
      393  #   my_func() { local tmpfile="$1"; echo "test" > "$tmpfile"; cat "$tmpfile"; }
      394  #   runtime_with_tempfile my_func
>>>   395  runtime_with_tempfile() {
      396      local __callback="$1"
      397      shift
      398      local __tmpfile
      399      __tmpfile=$(mktemp)
```

**Decisão**: 

### 279 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:412` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      408  
      409  # runtime_with_tempdir - Execute callback with auto-cleanup temp directory
      410  # Usage: runtime_with_tempdir callback_func [callback_args...]
      411  # The callback receives the temp dir path as first argument
>>>   412  runtime_with_tempdir() {
      413      local __callback="$1"
      414      shift
      415      local __tmpdir
      416      __tmpdir=$(mktemp -d)
```

**Decisão**: 

### 280 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:427` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      423  
      424  # runtime_mktemp - Create temp file and register for cleanup at EXIT
      425  # Usage: tmpfile=$(runtime_mktemp)
      426  # Note: File is automatically cleaned up when script exits
>>>   427  runtime_mktemp() {
      428      local __tmpfile
      429      __tmpfile=$(mktemp)
      430      # shellcheck disable=SC2064  # Intentional: expand __tmpfile NOW
      431      trap "rm -f '${__tmpfile}'" EXIT
```

**Decisão**: 

### 281 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:438` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      434  
      435  # runtime_mktemp_dir - Create temp directory and register for cleanup at EXIT
      436  # Usage: tmpdir=$(runtime_mktemp_dir)
      437  # Note: Directory is automatically cleaned up when script exits
>>>   438  runtime_mktemp_dir() {
      439      local __tmpdir
      440      __tmpdir=$(mktemp -d)
      441      # shellcheck disable=SC2064  # Intentional: expand __tmpdir NOW
      442      trap "rm -rf '${__tmpdir}'" EXIT
```

**Decisão**: 

### 282 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/session.sh:61` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       57  
       58  # session_generate_id - Generate unique session ID
       59  # Usage: session_generate_id
       60  # Returns: YYYYMMDD_HHMMSS format string on stdout
>>>    61  session_generate_id() {
       62      date +%Y%m%d_%H%M%S
       63  }
       64  
       65  # session_init - Initialize session with logs directory
```

**Decisão**: 

### 283 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/session.sh:74` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       70  # Exports:
       71  #   SESSION_ID: Generated session identifier
       72  #   SESSION_DIR: Full path to session log directory
       73  #   SESSION_LOG: Full path to main session log file
>>>    74  session_init() {
       75      local logs_base="$1"
       76      local prefix="${2:-session}"
       77  
       78      SESSION_ID=$(session_generate_id)
```

**Decisão**: 

### 284 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/session.sh:102` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       98  #     "ORACLE_SID=PROD" "TARGET_SID=RES"
       99  # Exports:
      100  #   SESSION_ID: Generated session identifier
      101  #   LOGDIR: Full log directory path
>>>   102  session_init_with_report() {
      103      local script_name="${1?ERROR: session_init_with_report requires script_name}"
      104      local title="${2?ERROR: session_init_with_report requires title}"
      105      local logdir_pattern="${3?ERROR: session_init_with_report requires logdir_pattern}"
      106      shift 3
```

**Decisão**: 

### 285 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/session.sh:137` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      133  
      134  # session_get_current - Get current session ID
      135  # Usage: session_get_current
      136  # Returns: Current SESSION_ID on stdout
>>>   137  session_get_current() {
      138      echo "${SESSION_ID}"
      139  }
      140  
      141  # session_get_dir - Get session directory
```

**Decisão**: 

### 286 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/session.sh:144` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      140  
      141  # session_get_dir - Get session directory
      142  # Usage: session_get_dir
      143  # Returns: Current SESSION_DIR on stdout
>>>   144  session_get_dir() {
      145      echo "${SESSION_DIR}"
      146  }
      147  
      148  # session_get_log - Get session log file path
```

**Decisão**: 

### 287 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/session.sh:151` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      147  
      148  # session_get_log - Get session log file path
      149  # Usage: session_get_log
      150  # Returns: Current SESSION_LOG on stdout
>>>   151  session_get_log() {
      152      echo "${SESSION_LOG}"
      153  }
      154  
      155  # session_export_vars - Export session variables to environment
```

**Decisão**: 

### 288 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/session.sh:158` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      154  
      155  # session_export_vars - Export session variables to environment
      156  # Usage: session_export_vars
      157  # Exports all session variables (SESSION_ID, SESSION_DIR, SESSION_LOG)
>>>   158  session_export_vars() {
      159      export SESSION_ID SESSION_DIR SESSION_LOG
      160  }
```

**Decisão**: 

### 289 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/lib/test_helpers.sh:63` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
       59          echo "[PASS] $test_name (correctly failed)"
       60          TESTS_PASSED=$((TESTS_PASSED + 1))
       61          return 0
       62      else
>>>    63          echo "[FAIL] $test_name (expected error with '$expected_msg', got: $error_output)"
       64          TESTS_FAILED=$((TESTS_FAILED + 1))
       65          FAILED_TEST_NAMES+=("$test_name")
       66          return 1
       67      fi
```

**Decisão**: 

### 290 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/run_all_tests.sh:80` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
       76          if bash -n "${PLUGIN_DIR}/${script}" 2>/dev/null; then
       77              echo "[PASS] Syntax OK: ${script}"
       78              syntax_ok=$((syntax_ok + 1))
       79          else
>>>    80              echo "[FAIL] Syntax ERROR: ${script}"
       81              syntax_fail=$((syntax_fail + 1))
       82              FAILED_TESTS+=("Syntax: ${script}")
       83          fi
       84      else
```

**Decisão**: 

### 291 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/run_all_tests.sh:97` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
       93          if bash -n "${PLUGIN_DIR}/${script}" 2>/dev/null; then
       94              echo "[PASS] Syntax OK: ${script}"
       95              syntax_ok=$((syntax_ok + 1))
       96          else
>>>    97              echo "[FAIL] Syntax ERROR: ${script}"
       98              syntax_fail=$((syntax_fail + 1))
       99              FAILED_TESTS+=("Syntax: ${script}")
      100          fi
      101      else
```

**Decisão**: 

### 292 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/run_all_tests.sh:115` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
      111          if bash -n "${PLUGIN_DIR}/${script}" 2>/dev/null; then
      112              echo "[PASS] Syntax OK: ${script}"
      113              syntax_ok=$((syntax_ok + 1))
      114          else
>>>   115              echo "[FAIL] Syntax ERROR: ${script}"
      116              syntax_fail=$((syntax_fail + 1))
      117              FAILED_TESTS+=("Syntax: ${script}")
      118          fi
      119      else
```

**Decisão**: 

### 293 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_oracle_datapump_opt.sh:12` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
        8  
        9  # Mock oracle_datapump.sh dependencies
       10  source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/../lib/oracle_core.sh"
       11  # Mock log functions to avoid clutter
>>>    12  log_info() { echo "[INFO] $*"; }
       13  log_debug() { echo "[DEBUG] $*"; }
       14  log_error() { echo "[ERROR] $*"; }
       15  rt_assert_file_exists() { [[ -f "$2" ]] || return 1; }
       16  
```

**Decisão**: 

### 294 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_oracle_datapump_opt.sh:13` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
        9  # Mock oracle_datapump.sh dependencies
       10  source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/../lib/oracle_core.sh"
       11  # Mock log functions to avoid clutter
       12  log_info() { echo "[INFO] $*"; }
>>>    13  log_debug() { echo "[DEBUG] $*"; }
       14  log_error() { echo "[ERROR] $*"; }
       15  rt_assert_file_exists() { [[ -f "$2" ]] || return 1; }
       16  
       17  # Source module under test
```

**Decisão**: 

### 295 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_oracle_datapump_opt.sh:14` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       10  source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/../lib/oracle_core.sh"
       11  # Mock log functions to avoid clutter
       12  log_info() { echo "[INFO] $*"; }
       13  log_debug() { echo "[DEBUG] $*"; }
>>>    14  log_error() { echo "[ERROR] $*"; }
       15  rt_assert_file_exists() { [[ -f "$2" ]] || return 1; }
       16  
       17  # Source module under test
       18  source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/../lib/oracle_datapump.sh"
```

**Decisão**: 

### 296 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/test_oracle_datapump_opt.sh:14` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
       10  source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/../lib/oracle_core.sh"
       11  # Mock log functions to avoid clutter
       12  log_info() { echo "[INFO] $*"; }
       13  log_debug() { echo "[DEBUG] $*"; }
>>>    14  log_error() { echo "[ERROR] $*"; }
       15  rt_assert_file_exists() { [[ -f "$2" ]] || return 1; }
       16  
       17  # Source module under test
       18  source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/../lib/oracle_datapump.sh"
```

**Decisão**: 

### 297 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_oracle_datapump_opt.sh:15` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       11  # Mock log functions to avoid clutter
       12  log_info() { echo "[INFO] $*"; }
       13  log_debug() { echo "[DEBUG] $*"; }
       14  log_error() { echo "[ERROR] $*"; }
>>>    15  rt_assert_file_exists() { [[ -f "$2" ]] || return 1; }
       16  
       17  # Source module under test
       18  source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/../lib/oracle_datapump.sh"
       19  
```

**Decisão**: 

### 298 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_oracle_datapump_opt.sh:23` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       19  
       20  describe "Data Pump Categorization"
       21  
       22  # Test 1: Ants vs Elephants
>>>    23  test_ants_elephants() {
       24  	TEST_DIR=$(mktemp -d)
       25  	SIZES_FILE="${TEST_DIR}/sizes.txt"
       26  
       27  	cat >"${SIZES_FILE}" <<EOF
```

**Decisão**: 

### 299 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_oracle_datapump_opt.sh:52` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       48  }
       49  run_test "categorizes tables correctly" test_ants_elephants
       50  
       51  # Test 2: Empty File
>>>    52  test_empty_file() {
       53  	TEST_DIR=$(mktemp -d)
       54  	SIZES_FILE="${TEST_DIR}/sizes.txt"
       55  	touch "${SIZES_FILE}"
       56  
```

**Decisão**: 

### 300 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_oracle_datapump_opt.sh:67` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       63  }
       64  run_test "handles empty file gracefully" test_empty_file
       65  
       66  # Test 3: Custom Thresholds
>>>    67  test_custom_thresholds() {
       68  	TEST_DIR=$(mktemp -d)
       69  	SIZES_FILE="${TEST_DIR}/sizes.txt"
       70  	cat >"${SIZES_FILE}" <<EOF
       71  T1|50
```

**Decisão**: 

### 301 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_oracle_wallet.sh:12` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
        8  
        9  # Mock dependencies
       10  source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/../lib/oracle_core.sh"
       11  # Mock log functions
>>>    12  log_debug() { echo "[DEBUG] $*"; }
       13  log_error() { echo "[ERROR] $*"; }
       14  
       15  # Source module under test
       16  source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/../lib/oracle_wallet.sh"
```

**Decisão**: 

### 302 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_oracle_wallet.sh:13` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
        9  # Mock dependencies
       10  source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/../lib/oracle_core.sh"
       11  # Mock log functions
       12  log_debug() { echo "[DEBUG] $*"; }
>>>    13  log_error() { echo "[ERROR] $*"; }
       14  
       15  # Source module under test
       16  source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/../lib/oracle_wallet.sh"
       17  
```

**Decisão**: 

### 303 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/test_oracle_wallet.sh:13` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
        9  # Mock dependencies
       10  source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/../lib/oracle_core.sh"
       11  # Mock log functions
       12  log_debug() { echo "[DEBUG] $*"; }
>>>    13  log_error() { echo "[ERROR] $*"; }
       14  
       15  # Source module under test
       16  source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/../lib/oracle_wallet.sh"
       17  
```

**Decisão**: 

### 304 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_oracle_wallet.sh:20` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       16  source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/../lib/oracle_wallet.sh"
       17  
       18  describe "Oracle Wallet Management"
       19  
>>>    20  test_validation() {
       21  	TEST_DIR=$(mktemp -d)
       22  
       23  	# Test 1: Invalid dir
       24  	run_test "fails on missing dir" "
```

**Decisão**: 

### 305 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_oracle_wallet.sh:45` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       41  	rm -rf "${TEST_DIR}"
       42  }
       43  run_test "validates wallet structure" test_validation
       44  
>>>    45  test_env_config() {
       46  	TEST_DIR=$(mktemp -d)
       47  	mkdir -p "${TEST_DIR}/valid"
       48  	touch "${TEST_DIR}/valid/cwallet.sso"
       49  
```

**Decisão**: 

### 306 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `commands/migrate.sh:796` · **Effort**: 4min

> Define a constant instead of using the literal 'status' 4 times.

```bash
      792  #===============================================================================
      793  
      794  mig_cleanup_on_exit() {
      795  	warn "Interrupted"
>>>   796  	report_metric "status" "INTERRUPTED"
      797  	report_finalize 2>/dev/null || true
      798  	local parfiles_dir="${PARFILES_DIR:-${SCRIPT_DIR}/../parfiles}"
      799  	dp_cleanup_temp_parfiles "$parfiles_dir" 2>/dev/null || true
      800  	exit 130
```

**Decisão**: 

### 307 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `commands/restore.sh:1031` · **Effort**: 4min

> Define a constant instead of using the literal 'catalog' 4 times.

```bash
     1027          # Não precisa discovery - catalog já foi feito e está no controlfile
     1028      fi
     1029  
     1030      # Phase B: Bootstrap & Metadata (spfile, controlfile, pfile, mount)
>>>  1031      if [[ "${skip_to}" != "catalog" && "${skip_to}" != "restore" && "${skip_to}" != "recover" ]]; then
     1032          phase_bootstrap_and_metadata
     1033      else
     1034          # For skip mode, need to initialize transformation from mounted DB
     1035          log_info "SKIP_TO=${skip_to}: Skipping Phase B (Bootstrap & Metadata)"
```

**Decisão**: 

### 308 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `commands/restore.sh:1049` · **Effort**: 4min

> Define a constant instead of using the literal 'restore' 7 times.

```bash
     1045      fi
     1046  
     1047      # Phase C: Catalog & Preview (analyze restore window, show commands)
     1048      # Catalog persists in controlfile. Skip mode assumes catalog was done previously.
>>>  1049      if [[ "${skip_to}" != "restore" && "${skip_to}" != "recover" ]]; then
     1050          phase_catalog_and_preview
     1051      else
     1052          log_info "SKIP_TO=${skip_to}: Skipping Phase C (Catalog & Preview) - assuming catalog already done"
     1053          report_phase "Catalog & Preview (Skip Mode)"
```

**Decisão**: 

### 309 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `commands/restore.sh:1049` · **Effort**: 4min

> Define a constant instead of using the literal 'recover' 5 times.

```bash
     1045      fi
     1046  
     1047      # Phase C: Catalog & Preview (analyze restore window, show commands)
     1048      # Catalog persists in controlfile. Skip mode assumes catalog was done previously.
>>>  1049      if [[ "${skip_to}" != "restore" && "${skip_to}" != "recover" ]]; then
     1050          phase_catalog_and_preview
     1051      else
     1052          log_info "SKIP_TO=${skip_to}: Skipping Phase C (Catalog & Preview) - assuming catalog already done"
     1053          report_phase "Catalog & Preview (Skip Mode)"
```

**Decisão**: 

### 310 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `commands/restore.sh:1103` · **Effort**: 4min

> Define a constant instead of using the literal '================================================================' 9 times.

```bash
     1099      echo "    1. Verify all tablespaces are ONLINE"
     1100      echo "    2. Run: rman target / <<< 'crosscheck backup; delete noprompt obsolete;'"
     1101      echo "    3. Take a fresh level 0 backup"
     1102      echo "    4. Test application connectivity"
>>>  1103      echo "================================================================"
     1104      echo ""
     1105  }
     1106  
     1107  # Parse command line arguments first
```

**Decisão**: 

### 311 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/config.sh:560` · **Effort**: 4min

> Define a constant instead of using the literal 'Credentials' 5 times.

```bash
      556          return 1
      557      fi
      558  
      559      source="prompt"
>>>   560      report_track_item "warn" "Credentials" "interactive prompt"
      561      return 0
      562  }
      563  
      564  # config_require_secret - Get a secret value (from keyring or prompt)
```

**Decisão**: 

### 312 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/config_defaults.sh:147` · **Effort**: 4min

> Define a constant instead of using the literal 'string' 7 times.

```bash
      143  # OCI schemas (required if USE_DUMPFILES=1)
      144  config_register_schema "OCI_NAMESPACE" "string" "0" "" ""
      145  config_register_schema "OCI_BUCKET_NAME" "string" "0" "" ""
      146  config_register_schema "OCI_EXPORT_CREDENTIAL" "string" "0" "" ""
>>>   147  config_register_schema "OCI_IMPORT_CREDENTIAL" "string" "0" "" ""
      148  
      149  # Validation schemas
      150  config_register_schema "VALIDATE_CONNECTIVITY" "bool" "0" "1" ""
      151  config_register_schema "VALIDATE_NETWORK_LINK" "bool" "0" "1" ""
```

**Decisão**: 

### 313 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/keyring.sh:425` · **Effort**: 4min

> Define a constant instead of using the literal 'Keyring not open' 5 times.

```bash
      421      local env_name="$1"
      422      rt_assert_nonempty "env_name" "${env_name}"
      423  
      424      if ! keyring_is_open; then
>>>   425          log_error "Keyring not open"
      426          return 1
      427      fi
      428  
      429      _KEYRING_DATA=$(echo "${_KEYRING_DATA}" | jq \
```

**Decisão**: 

### 314 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/keyring.sh:446` · **Effort**: 4min

> Define a constant instead of using the literal 'env_name' 5 times.

```bash
      442  #        eval $(keyring_env_export "env_name")
      443  # Returns: Shell export statements via stdout
      444  keyring_env_export() {
      445      local env_name="$1"
>>>   446      rt_assert_nonempty "env_name" "${env_name}"
      447  
      448      if ! keyring_is_open; then
      449          # Try to open
      450          if ! keyring_open; then
```

**Decisão**: 

### 315 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/keyring.sh:457` · **Effort**: 4min

> Define a constant instead of using the literal 'password' 6 times.

```bash
      453      fi
      454  
      455      local user password tns dbid
      456      user=$(keyring_env_get "${env_name}" "user") || return 1
>>>   457      password=$(keyring_env_get "${env_name}" "password") || return 1
      458      tns=$(keyring_env_get "${env_name}" "tns") || return 1
      459      dbid=$(keyring_env_get "${env_name}" "dbid")
      460  
      461      # Export to current shell if not in subshell mode
```

**Decisão**: 

### 316 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_cluster.sh:229` · **Effort**: 4min

> Define a constant instead of using the literal 'RAC Detection' 4 times.

```bash
      225      fi
      226  
      227      _ORACLE_CLUSTER_IS_RAC="0"
      228      log_debug "[RAC] Database is single instance"
>>>   229      report_track_item "ok" "RAC Detection" "Single instance database"
      230      report_track_step_done 0 "Single instance database"
      231      report_track_metric "cluster_rac" "0" "set"
      232      return 1
      233  }
```

**Decisão**: 

### 317 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_cluster.sh:231` · **Effort**: 4min

> Define a constant instead of using the literal 'cluster_rac' 4 times.

```bash
      227      _ORACLE_CLUSTER_IS_RAC="0"
      228      log_debug "[RAC] Database is single instance"
      229      report_track_item "ok" "RAC Detection" "Single instance database"
      230      report_track_step_done 0 "Single instance database"
>>>   231      report_track_metric "cluster_rac" "0" "set"
      232      return 1
      233  }
      234  
      235  # oracle_cluster_clear_cache - Clear detection cache
```

**Decisão**: 

### 318 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_cluster.sh:500` · **Effort**: 4min

> Define a constant instead of using the literal 'db_name' 4 times.

```bash
      496              *) shift ;;
      497          esac
      498      done
      499  
>>>   500      rt_assert_nonempty "db_name" "${db_name}"
      501  
      502      if ! oracle_cluster_detect; then
      503          warn "Clusterware not available, cannot use srvctl"
      504          return 1
```

**Decisão**: 

### 319 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_cluster.sh:503` · **Effort**: 4min

> Define a constant instead of using the literal 'Clusterware not available, cannot use srvctl' 4 times.

```bash
      499  
      500      rt_assert_nonempty "db_name" "${db_name}"
      501  
      502      if ! oracle_cluster_detect; then
>>>   503          warn "Clusterware not available, cannot use srvctl"
      504          return 1
      505      fi
      506  
      507      local srvctl_path
```

**Decisão**: 

### 320 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_cluster.sh:511` · **Effort**: 4min

> Define a constant instead of using the literal 'srvctl not found' 4 times.

```bash
      507      local srvctl_path
      508      srvctl_path="$(oracle_cluster_get_srvctl)"
      509      
      510      if [[ -z "${srvctl_path}" ]]; then
>>>   511          die "srvctl not found"
      512      fi
      513  
      514      oracle_core_exec "Stop database ${db_name} (${stop_option})" \
      515          "${srvctl_path}" stop database -d "${db_name}" -o "${stop_option}"
```

**Decisão**: 

### 321 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_core.sh:238` · **Effort**: 4min

> Define a constant instead of using the literal 'ORACLE_HOME' 4 times.

```bash
      234  # Usage: oracle_core_print_env
      235  oracle_core_print_env() {
      236      echo
      237      echo "==================== Oracle Environment ===================="
>>>   238      runtime_print_kv "ORACLE_HOME" "${ORACLE_HOME:-<not set>}"
      239      runtime_print_kv "ORACLE_BASE" "${ORACLE_BASE:-<not set>}"
      240      runtime_print_kv "ORACLE_SID" "${ORACLE_SID:-<not set>}"
      241      runtime_print_kv "ORACLE_UNQNAME" "${ORACLE_UNQNAME:-<not set>}"
      242      runtime_print_kv "TNS_ADMIN" "${TNS_ADMIN:-<not set>}"
```

**Decisão**: 

### 322 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_datapump.sh:782` · **Effort**: 4min

> Define a constant instead of using the literal 'connection' 5 times.

```bash
      778  	local credential="$4"
      779  	local log_file="$5"
      780  	local metadata_only="${6:-0}"
      781  
>>>   782  	rt_assert_nonempty "connection" "${connection}"
      783  	rt_assert_file_exists "parfile" "${parfile}"
      784  	rt_assert_nonempty "dumpfile_url" "${dumpfile_url}"
      785  	rt_assert_nonempty "credential" "${credential}"
      786  	rt_assert_nonempty "log_file" "${log_file}"
```

**Decisão**: 

### 323 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_datapump.sh:1086` · **Effort**: 4min

> Define a constant instead of using the literal 'dp_scn' 4 times.

```bash
     1082  	report_track_step "Starting parallel import of ${total} parfiles"
     1083  	report_track_meta "dp_network_link" "${network_link}"
     1084  	report_track_meta "dp_max_concurrent" "${max_concurrent}"
     1085  	report_track_meta "dp_total_parfiles" "${total}"
>>>  1086  	[[ -n "${scn}" ]] && report_track_meta "dp_scn" "${scn}"
     1087  
     1088  	log_info "Starting parallel import of ${total} parfiles (max concurrent: ${max_concurrent})"
     1089  
     1090  	# Initialize batch progress tracking
```

**Decisão**: 

### 324 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_datapump.sh:1177` · **Effort**: 4min

> Define a constant instead of using the literal 'network_link' 4 times.

```bash
     1173  		esac
     1174  	done
     1175  
     1176  	rt_assert_dir_exists "parfiles_dir" "${parfiles_dir}"
>>>  1177  	rt_assert_nonempty "network_link" "${network_link}"
     1178  
     1179  	log_info "Iniciando importação otimizada (Estratégia: Elefantes e Formigas)"
     1180  
     1181  	# 1. Get all parfiles
```

**Decisão**: 

### 325 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/oracle_datapump.sh:1458` · **Effort**: 5min

> Remove the unused local variable 'temp_parfile'.

```bash
     1454  	fi
     1455  
     1456  	log_debug "Precomputing subqueries in parfile..."
     1457  
>>>  1458  	local temp_parfile="${original_parfile}.precomputed"
     1459  	local query_count=0
     1460  	local in_query=0
     1461  	local table_name query_clause
     1462  
```

**Decisão**: 

### 326 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/oracle_datapump.sh:1460` · **Effort**: 5min

> Remove the unused local variable 'in_query'.

```bash
     1456  	log_debug "Precomputing subqueries in parfile..."
     1457  
     1458  	local temp_parfile="${original_parfile}.precomputed"
     1459  	local query_count=0
>>>  1460  	local in_query=0
     1461  	local table_name query_clause
     1462  
     1463  	# Parse parfile to extract table names and queries
     1464  	while IFS='=' read -r key value || [[ -n "$key" ]]; do
```

**Decisão**: 

### 327 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_env.sh:400` · **Effort**: 4min

> Define a constant instead of using the literal '<not found>' 4 times.

```bash
      396      echo "==================== Binaries ===================="
      397      runtime_print_kv "sqlplus" "$(oracle_core_get_binary sqlplus || echo '<not found>')"
      398      runtime_print_kv "rman" "$(oracle_core_get_binary rman || echo '<not found>')"
      399      runtime_print_kv "impdp" "$(oracle_core_get_binary impdp || echo '<not found>')"
>>>   400      runtime_print_kv "srvctl" "$(oracle_core_get_binary srvctl || echo '<not found>')"
      401      echo "==================================================="
      402  }
      403  
      404  # oracle_env_print_config_vars - Print Oracle configuration variables
```

**Decisão**: 

### 328 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_env.sh:455` · **Effort**: 4min

> Define a constant instead of using the literal 'ORACLE_HOME' 4 times.

```bash
      451      local new_home="$1"
      452      
      453      rt_assert_nonempty "ORACLE_HOME" "${new_home}"
      454      rt_assert_abs_path "ORACLE_HOME" "${new_home}"
>>>   455      rt_assert_dir_exists "ORACLE_HOME" "${new_home}"
      456      
      457      oracle_core_set_env "ORACLE_HOME=${new_home}"
      458      log "Using ORACLE_HOME: ${new_home}"
      459  }
```

**Decisão**: 

### 329 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/oracle_instance.sh:512` · **Effort**: 5min

> Remove the unused local variable 'sid'.

```bash
      508  # oracle_instance_get_thread - Get thread number for current SID (RAC)
      509  # Usage: thread=$(oracle_instance_get_thread [sid])
      510  # Returns: Thread number (usually same as instance number) or 1 for single instance
      511  oracle_instance_get_thread() {
>>>   512      local sid="${1:-${ORACLE_SID:-}}"
      513      
      514      # Check if RAC
      515      if oracle_cluster_is_rac; then
      516          # Query from database
```

**Decisão**: 

### 330 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/oracle_preflight.sh:164` · **Effort**: 5min

> Remove the unused local variable 'import_dir'.

```bash
      160  oracle_preflight_storage() {
      161  	log_debug "[PREFLIGHT] Checking storage and permissions..."
      162  
      163  	local export_dir="${EXPORT_DIR:-./export}"
>>>   164  	local import_dir="${IMPORT_DIR:-./import}"
      165  	local logdir="${LOG_DIR:-./logs}"
      166  
      167  	# Check/create export directory
      168  	if [[ ! -d "$export_dir" ]]; then
```

**Decisão**: 

### 331 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/oracle_rman.sh:405` · **Effort**: 5min

> Remove the unused local variable 'tf_cnt'.

```bash
      401      rm -f "${sql_script}"
      402  
      403      if [[ ${exit_code} -eq 0 ]]; then
      404          # Count discovered items
>>>   405          local df_cnt tf_cnt rl_cnt
      406          df_cnt=$(grep -c "^[0-9]" "${output}" 2>/dev/null | grep -v "^--" | head -1) || df_cnt=0
      407          report_track_item "ok" "Discovery Map" "Generated in ${duration}s"
      408          report_track_metric "rman_discovery_duration" "${duration}" "set"
      409          report_track_step_done 0 "Discovery map generated: ${output}"
```

**Decisão**: 

### 332 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/oracle_rman.sh:405` · **Effort**: 5min

> Remove the unused local variable 'rl_cnt'.

```bash
      401      rm -f "${sql_script}"
      402  
      403      if [[ ${exit_code} -eq 0 ]]; then
      404          # Count discovered items
>>>   405          local df_cnt tf_cnt rl_cnt
      406          df_cnt=$(grep -c "^[0-9]" "${output}" 2>/dev/null | grep -v "^--" | head -1) || df_cnt=0
      407          report_track_item "ok" "Discovery Map" "Generated in ${duration}s"
      408          report_track_metric "rman_discovery_duration" "${duration}" "set"
      409          report_track_step_done 0 "Discovery map generated: ${output}"
```

**Decisão**: 

### 333 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/oracle_rman.sh:582` · **Effort**: 5min

> Remove the unused local variable 'window_err'.

```bash
      578      echo
      579      echo "================================================================"
      580      echo "  RESTORE WINDOW (Limites de Point-in-Time Recovery)"
      581      echo "================================================================"
>>>   582      local window_data window_err=""
      583      # Capture both stdout and stderr, log errors for debugging
      584      if ! window_data=$(oracle_rman_get_restore_window 2>&1); then
      585          log_debug "Restore window query failed: ${window_data:-unknown error}"
      586          window_data=""
```

**Decisão**: 

### 334 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_rman.sh:623` · **Effort**: 4min

> Define a constant instead of using the literal '----------------------------------------------------------------' 4 times.

```bash
      619      else
      620          report_kv "Archive Window" "(no archived logs cataloged)"
      621          echo "----------------------------------------------------------------"
      622          echo "  AVISO: Sem archived logs catalogados, PITR não disponível"
>>>   623          echo "----------------------------------------------------------------"
      624      fi
      625      echo "================================================================"
      626  }
      627  
```

**Decisão**: 

### 335 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_rman.sh:625` · **Effort**: 4min

> Define a constant instead of using the literal '================================================================' 9 times.

```bash
      621          echo "----------------------------------------------------------------"
      622          echo "  AVISO: Sem archived logs catalogados, PITR não disponível"
      623          echo "----------------------------------------------------------------"
      624      fi
>>>   625      echo "================================================================"
      626  }
      627  
      628  # oracle_rman_validate_pitr - Validate UNTIL_TIME/UNTIL_SCN against restore window
      629  # Returns: 0 if valid, 1 if invalid
```

**Decisão**: 

### 336 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_rman.sh:763` · **Effort**: 4min

> Define a constant instead of using the literal '─────────────────────────────────────────────────────────────' 6 times.

```bash
      759          sed -n "1,50p" "${file}" | cat -n
      760      else
      761          echo "  (file does not exist)"
      762      fi
>>>   763      echo "─────────────────────────────────────────────────────────────"
      764  }
      765  
      766  #===============================================================================
      767  # SECTION 7: Reports & Window
```

**Decisão**: 

### 337 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/runtime.sh:150` · **Effort**: 5min

> Remove the unused local variable 'name'.

```bash
      146  
      147  # rt_assert_regex - Assert value matches regex pattern
      148  # Usage: rt_assert_regex "EMAIL" "${EMAIL}" '^[a-z]+@[a-z]+\.[a-z]+$'
      149  rt_assert_regex() {
>>>   150      local name="$1" val="$2" pattern="$3"
      151      [[ "${val}" =~ ${pattern} ]] || die "${1} invalido: '${val}' (pattern: ${pattern})"
      152  }
      153  
      154  #===============================================================================
```

**Decisão**: 

### 338 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/run_all_tests.sh:292` · **Effort**: 4min

> Define a constant instead of using the literal '========================================' 16 times.

```bash
      288  
      289  echo
      290  echo "========================================"
      291  echo "  FINAL SUMMARY"
>>>   292  echo "========================================"
      293  echo
      294  echo "Total Passed: ${TOTAL_PASS}"
      295  echo "Total Failed: ${TOTAL_FAIL}"
      296  
```

**Decisão**: 

### 339 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_oracle.sh:274` · **Effort**: 4min

> Define a constant instead of using the literal '' 12 times.

```bash
      270      read -r sga pga < <(oracle_config_calc_memory)
      271      [[ -n "${sga}" && -n "${pga}" ]]
      272  '
      273  
>>>   274  run_test "oracle_config_calc_memory uses overrides" bash -c '
      275      source "'"${PLUGIN_LIB}"'/oracle.sh"
      276      export SGA_TARGET="16G"
      277      export PGA_TARGET="8G"
      278      read -r sga pga < <(oracle_config_calc_memory)
```

**Decisão**: 

