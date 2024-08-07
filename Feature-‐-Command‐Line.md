# Command Line

## Usage
```
JocysCom.VS.AiCompanion.App.exe [OPTIONS]
```

## Options

`/Exit`  
Close all running instances of the application that are using the same settings folder.
  
---

/SettingsPath=FILE  
Overrides the location of the zip file where default settings are stored. Default: uses embedded settings.  
Example: `/SettingsPath="C:\Custom\Path\Settings\Default.Settings.zip"`

---

`/SettingsPath=PATH`  
Overrides the default settings folder path.
Example: `/SettingsPath="C:\Custom\Path\Settings"`

---

`/WindowState=STATE`  
Determine the initial window state of the application.  
Options: `Maximized`, `Minimized`, `Normal`  
Example: `/WindowState=Maximized`
  
---

`/ResetAllSettings`
Resets all settings before starting, including templates, tasks, lists, and more.
  
---

`/ReplaceFiles`  
Replaces existing application files with new versions. Used during the update process.
**Arguments**:  
- `/exeFile=PATH` - Path to the current executable.
- `/bakFile=PATH` - Path to the backup file for the current executable.
- `/newFile=PATH` - Path to the new file that will replace the current executable.

Example: `/ReplaceFiles /bakFile="app.backup.exe" /newFile="app.new.exe" /exeFile="app.exe"`

---

`/RestartApp`  
Close all applications with the same name and start a new one. Used by the update process.
**Arguments**:  
- `/exeFile=PATH` - Path to the executable.

Example: `/RestartApp /exeFile="JocysCom.VS.AiCompanion.App.exe"`

