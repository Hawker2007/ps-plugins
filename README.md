# Helper - Extensible PowerShell WPF Application

A plugin-powered helper application built with PowerShell and WPF, featuring system tray integration, multithreading via runspaces, and a flexible plugin system.

## Features

- **System Tray Integration** - Runs minimized to tray, right-click context menu
- **Plugin System** - Auto-discover plugins from `Plugins/` folder
- **Multithreading** - Runspace pool (1-5 threads) for background tasks
- **Dynamic UI** - Plugins can add tabs, menu items, and settings
- **Persistent Settings** - JSON-based configuration in `%APPDATA%\Helper\`

## Requirements

- Windows 10/11
- PowerShell 5.1 or later

## Quick Start

1. Run the application:
   ```powershell
   .\App.ps1
   ```

2. The app starts minimized to system tray (double-click tray icon to show window)

3. Right-click tray icon to access menu:
   - Show/Hide window
   - Plugin menu items
   - Exit

## Project Structure

```
Helper/
├── App.ps1              # Main application
├── Plugins/            # Auto-discovered plugins
│   └── Sample/         # Example plugin
│       ├── plugin.json
│       └── Init.ps1
├── Logs/               # Application logs
└── app.ico             # Tray icon (optional)
```

## Configuration

Settings are stored in `%APPDATA%\Helper\settings.json`:

```json
{
    "StartMinimized": true,
    "CloseToTray": true,
    "CheckForUpdates": true,
    "SampleSetting": "Default"
}
```

## Plugin System

### Overview

Plugins are auto-discovered from the `Plugins/` folder. Each plugin is a folder containing:

- `plugin.json` - Plugin manifest
- `Init.ps1` - Plugin entry point

### Plugin Manifest (`plugin.json`)

```json
{
    "name": "PluginName",
    "version": "1.0.0",
    "author": "Author Name",
    "description": "Plugin description"
}
```

### Plugin Entry Point (`Init.ps1`)

The Init.ps1 script must accept two parameters:

```powershell
param(
    [hashtable]$AppContext,    # Shared application context
    [hashtable]$PluginContext  # Plugin-specific info
)
```

### Available Functions

Plugins have access to these functions via `$AppContext.Functions`:

| Function | Description |
|---------|-------------|
| `Register-PluginScreen` | Add a new tab to the main window |
| `Register-PluginMenuItem` | Add item to tray context menu |
| `Register-PluginSetting` | Add a setting to the settings panel |
| `Start-Task` | Execute scriptblock in background thread |
| `Wait-Task` | Wait for background task to complete |
| `Write-Log` | Write to application log |

### Example Plugin

```
Plugins/Sample/
├── plugin.json
└── Init.ps1
```

**plugin.json:**
```json
{
    "name": "Sample",
    "version": "1.0.0",
    "author": "App Author",
    "description": "Sample plugin demonstrating plugin capabilities"
}
```

**Init.ps1:**
```powershell
param(
    [hashtable]$AppContext,
    [hashtable]$PluginContext
)

# Get function references
$Start-Task = $AppContext.Functions['Start-Task']
$Wait-Task = $AppContext.Functions['Wait-Task']
$Register-PluginScreen = $AppContext.Functions['Register-PluginScreen']
$Register-PluginMenuItem = $AppContext.Functions['Register-PluginMenuItem']
$Register-PluginSetting = $AppContext.Functions['Register-PluginSetting']
$Write-Log = $AppContext.Functions['Write-Log']

# Register a screen (tab)
$screenXaml = @"
<StackPanel Margin="20">
    <TextBlock Text="My Plugin" FontSize="24" FontWeight="Bold"/>
    <TextBlock Text="Plugin content goes here" Margin="0,10,0,0"/>
</StackPanel>
"@

$Register-PluginScreen -Name "My Plugin" -Xaml $screenXaml -Ordinal 10

# Register a menu item
$Register-PluginMenuItem -Name "MyPlugin_Action" -Header "My Plugin Action" -Action {
    [System.Windows.MessageBox]::Show("Action triggered!")
} -Ordinal 10

# Register a setting
$Register-PluginSetting -Name "MyPluginSetting" -DisplayName "My Setting" -Type [string] -DefaultValue "default"

$Write-Log "MyPlugin loaded successfully"
```

## API Reference

### Register-PluginScreen

Adds a new tab to the main window.

```powershell
Register-PluginScreen -Name "ScreenName" -Xaml $xamlString -Ordinal 10
```

**Parameters:**
- `-Name` (string, required) - Tab header text
- `-Xaml` (string, required) - XAML content for the tab
- `-Ordinal` (int, optional) - Display order (lower = first)

### Register-PluginMenuItem

Adds an item to the system tray context menu.

```powershell
Register-PluginMenuItem -Name "ItemName" -Header "Display Text" -Action { ... } -Ordinal 10
```

**Parameters:**
- `-Name` (string, required) - Unique identifier
- `-Header` (string, required) - Menu item text
- `-Action` (scriptblock, required) - Click handler
- `-Ordinal` (int, optional) - Display order

### Register-PluginSetting

Adds a setting to the settings panel.

```powershell
Register-PluginSetting -Name "SettingName" -DisplayName "Display Name" -Type [string] -DefaultValue "value"
```

**Parameters:**
- `-Name` (string, required) - Setting key
- `-DisplayName` (string, required) - Display label
- `-Type` (type, required) - Value type (e.g., [string], [bool], [int])
- `-DefaultValue` (object, required) - Default value
- `-OnChange` (scriptblock, optional) - Change handler

### Start-Task

Executes a scriptblock in a background runspace thread.

```powershell
$task = Start-Task -ScriptBlock {
    # Background work
    "result"
}
```

**Parameters:**
- `-ScriptBlock` (scriptblock, required) - Code to execute
- `-TaskId` (string, optional) - Custom task ID

**Returns:** Task handle with `TaskId` and `AsyncResult`

### Wait-Task

Waits for a background task to complete.

```powershell
$result = Wait-Task -TaskHandle $task -TimeoutMs 30000
```

**Parameters:**
- `-TaskHandle` (hashtable, required) - Task from Start-Task
- `-TimeoutMs` (int, optional) - Timeout in milliseconds (default: 30000)

**Returns:** Hashtable with `Success`, `Result` or `Error`

## AppContext Properties

The `$AppContext` hashtable provides access to application state:

| Property | Description |
|----------|-------------|
| `AppName` | Application name |
| `AppVersion` | Application version |
| `AppDataPath` | Settings directory |
| `PluginsPath` | Plugins directory |
| `Settings` | Current settings (hashtable) |
| `Window` | Main WPF window |
| `MainTabControl` | Main TabControl |
| `TrayIcon` | NotifyIcon instance |
| `Functions` | Dictionary of available functions |

## PluginContext Properties

The `$PluginContext` hashtable provides plugin metadata:

| Property | Description |
|----------|-------------|
| `AppName` | Application name |
| `AppVersion` | Application version |
| `PluginName` | Plugin name from manifest |
| `PluginPath` | Full path to plugin folder |

## Creating a New Plugin

1. Create a new folder in `Plugins/`:

   ```
   Plugins/MyPlugin/
   ```

2. Create `plugin.json`:

   ```json
   {
       "name": "MyPlugin",
       "version": "1.0.0",
       "author": "Your Name",
       "description": "Description of your plugin"
   }
   ```

3. Create `Init.ps1` with your plugin logic

4. Restart the application

## Logging

Logs are written to `Logs/Helper-YYYYMMDD.log` in the application directory.

```powershell
$Write-Log -Message "Something happened" -Level "INFO"
```

Log levels: `INFO`, `WARN`, `ERROR`

## Tips

- Use `$AppContext.Window.Dispatcher.Invoke([action]{ ... })` to update UI from background tasks
- Ordinal values: 0-9 reserved for core, 10+ for plugins
- Plugin settings are saved automatically with other settings
- XAML must be valid XML (use here-strings with `@"..."@`)
- Use `x:Name` on controls to access them via `FindName()`

## Troubleshooting

**Plugin not loading:**
- Check `Logs/` for error messages
- Ensure `plugin.json` is valid JSON
- Ensure `Init.ps1` has no syntax errors

**UI not updating:**
- Use `Dispatcher.Invoke()` to update UI from background threads
- Never modify WPF elements directly from background runspaces

**Application crashes:**
- Check log files in `Logs/`
- Ensure PowerShell 5.1+ is installed
- Verify all required .NET assemblies are available
