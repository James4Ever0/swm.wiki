## Initialize SWM

```bash
# initialize swm by download utility binaries
swm init
# force to reinit swm, regardless of previous init complete flag
swm init force
```

## REPL & Health Check

```bash
# Launch interactive command shell
swm repl
# Verify environment and dependencies
swm healthcheck
```

## ADB & Scrcpy Operations

```bash
# Execute raw ADB commands
swm adb [<adb_args>...]
# Launch scrcpy with custom arguments
swm scrcpy [<scrcpy_args>...]
```

## App Management

```bash
# Show recently used apps
swm app recent
# Launch app by name/package ID
swm app run <query> [no-new-display] [<init_config>]
# List installed apps
swm app list [with-last-used-time] [with-type] [update]
# Search apps by keyword
swm app search [with-type] [index]
# Show frequently used apps
swm app most-used [<count>]
```

### App Configuration

```bash
# Show default launch configuration
swm app config show-default
# List saved configurations
swm app config list
# View/edit specific configuration
swm app config (show|edit) <config_name>
# Duplicate configuration profile
swm app config copy <source_name> <target_name>
```

## File System Operations

```bash
# Mount device directory to PC
swm mount <device_path> <host_path>
# Mount PC directory to device
swm mount reverse <host_path> <device_path>
```

## Input Method Management

```bash
# List available IMEs
swm ime list
# Control IME state by ID/name
swm ime (switch|activate|deactivate) <query>
# Search installed IMEs
swm ime search
# Revert to previous IME
swm ime switch-to-previous
```

## Execution Environments

### Java Runtime

```basb
# Execute Java script on device
swm java run <script_path>
# Open Java REPL shell
swm java shell [<shell_args>...]
```

### Termux Environment

```bash
# Run Termux script
swm termux run <script_path>
# Execute Termux binary
swm termux exec <executable>
# Open Termux shell
swm termux shell [<shell_args>...]
```

## Session Management

```bash
# List saved sessions
swm session list [last-used]
# Find sessions by keyword
swm session search [index]
# Restore app/window layout
swm session restore [session_name]
# Delete saved session
swm session delete <query>
# Modify session configuration
swm session edit <query>
# Save current state as session
swm session save <session_name>
# Duplicate existing session
swm session copy <source> <target>
```

## Device Management

```bash
# Show connected devices
swm device list [last-used]
# Search devices by ID/alias
swm device search [index]
# Set active device
swm device select <query>
# Assign device alias
swm device name <device_id> <device_alias>
```

## Base Configuration

```bash
# Show current configuration
swm baseconfig show [diagnostic]
# Display default settings
swm baseconfig show-default
# Edit configuration file
swm baseconfig edit
```