## How to use:

This file is used to execute the main autohotkey script and run any commands beforehand, at windows startup.

### Configuration

1. Ensure that the startup file exists and is in the correct location at the root of the repository.
2. Ensure that the configuration file exists and is in the correct location at the root of the repository.
3. Open the configuration file and tweak the related settings to your needs:
    - **DelayStartup:** This decides whether to wait for a set period of time before executing the code.
    - **DelayAmmount:** This sets the delay ammount in milliseconds, this is especially useful when using the hitlist script.
4. If you are not using the hitlist script to kill any autostarted programs, remove the following lines of code:
    - `#Include %A_ScriptDir%\Functions\func-Tasker.ahk`
    - `ExecuteHitlist(x)`

### Modification

This section is reserved for people that are experienced in the autohotkey scripting language.

To include custom code or function execution, place your commands after the second if-statement, above the run command. Code placed here will be affected by the wait command if `DelayStartup=true` and will be terminated when the script closes at the end of the statement, unless the exit parameter is removed. _(not recommended)_

### Startup

To automatically execute the script after boot, we need to follow a few steps:

1. Create a shortcut linked to the script, you may wish to compile the script before this point.
2. Open the windows run dialog:
    - Press the following two keys on your keyboard at the same time: `WINDOWS + R`
    - Type or paste `shell:startup` into the input box and a folder should appear.
3. Move the shortcut to the windows startup folder that was opened.

## Complete source code:

**Location:** `%root%\startup.ahk`

**Maintained:** `2021/04/10`

```
#NoEnv
#NoTrayIcon
#SingleInstance, Force

SetWorkingDir %A_ScriptDir%

#Include %A_ScriptDir%\Functions\func-Tasker.ahk

IniFile := A_ScriptDir . "\config.ini"

if !(FileExist(IniFile)) {
    MsgBox, 262160, Unexpected Error, The configuration file could not be found.`n`n"%A_ScriptDir%\config.ini"
    ExitApp
} else {
    IniRead, I_Active, % IniFile, Settings, DelayStartup
    IniRead, I_Delay, % IniFile, Settings, DelayAmmount
    if (I_Active == "true")
        Sleep I_Delay
    ExecuteHitlist(x)
    Run %A_ScriptDir%\masterfile.ahk
    ExitApp
}
```

---