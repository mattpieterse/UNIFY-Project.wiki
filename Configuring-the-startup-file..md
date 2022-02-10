## How to use:

This file is used to execute the main autohotkey script and run any commands beforehand, at windows startup.

### Configuration

1. Ensure that the startup file exists and is in the correct location at the root of the repository.
2. Ensure that the configuration file exists and is in the correct location at the root of the repository.
3. Open the configuration file and tweak the related settings to your needs:
    - **DelayStartup:** This decides whether to wait for a set period of time before executing the code.
    - **DelayAmmount:** This sets the delay amount in milliseconds, this is especially useful when using the hitlist script.

### Modification

This section is reserved for people that are experienced in the autohotkey scripting language.

To include custom code or function execution, place your commands after the second if-statement, above the run command. Code placed here will be affected by the wait command if `DelayStartup=true` and will be terminated when the script closes at the end of the statement unless the exit parameter is removed. _(not recommended)_

### Startup

To automatically execute the script after boot, we need to follow a few steps:

1. Create a shortcut linked to the script, you may wish to compile the script before this point.
2. Open the windows run dialog:
    - Press the following two keys on your keyboard at the same time: `WINDOWS + R`
    - Type or paste `shell:startup` into the input box and a folder should appear.
3. Copy the shortcut file to the windows startup folder that was opened.

## Complete source code:

**Location:** `%root%\startup.ahk`

**Maintained:** `2022/02/10`

``` AutoHotkey
#NoEnv
#NoTrayIcon
#SingleInstance, Force

SetWorkingDir %A_ScriptDir%

#Include %A_ScriptDir%\Functions\func-Tasker.ahk

IniFile := A_ScriptDir . "\config.ini"

IniRead, I_Active, % IniFile, Settings, DelayStartup    ; Interprets values to variable.
IniRead, I_Delay, % IniFile, Settings, DelayAmmount     ; Interprets values to variable.
I_Delay := I_Delay > 1200000 ? 1200000 : I_Delay        ; Ternary operation to cap the delay.

if !(FileExist(IniFile)) {
    SoundPlay *64
    MsgBox, 262160
        , Configuration Error
        , The configuration file could not be found. `n "%A_ScriptDir%\config.ini"
    ExitApp
} if (A_AhkVersion < "1.1.33.10") {
; This dialog was built using the magicbox script in the development tools folder.
; https://sourceforge.net/projects/magicbox-factory/
    SoundPlay *64
    OnMessage(0x44, "OnMsgBox")
    MsgBox, 0x21
        , Update Notice (%A_AhkVersion%)
        , The current version of autohotkey is outdated - please update to the latest version or some scripts may not work.
    OnMessage(0x44, "")
    IfMsgBox OK, {
        Run https://www.autohotkey.com/
        ExitApp
    } else IfMsgBox Cancel, {
        Initialize()
    }
    OnMsgBox() { 
    ; Configure the dialog button text.
        DetectHiddenWindows, On
        Process, Exist
        If (WinExist("ahk_class #32770 ahk_pid " . ErrorLevel)) {
            ControlSetText Button1, UPDATE
            ControlSetText Button2, Ignore
        }
    }
} else {
    Initialize()
}

Initialize() {
    if (I_Active = "true") {
        Sleep I_Delay
    }
    Run, %A_ScriptDir%\masterfile.ahk
    IfExist, %A_ScriptDir%\Development\Hitlist.ahk
        ExecuteHitlist(x)
    ExitApp
}
```

---