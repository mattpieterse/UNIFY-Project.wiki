## How to use:

### Shortcut()

1. In the file you wish to use the function, inject: `#Include %A_ScriptDir%\Functions\func-Tasker.ahk`
2. Locate the shortcuts folder and paste your file shortcuts, rename them to remove any spaces.
3. Call the function using the example: `Shortcut("example_shortcut.lnk")`

### ExecuteHit()

1. In the file you wish to use the function, inject: `#Include %A_ScriptDir%\Functions\func-Tasker.ahk`
2. Call the function using the example: `ExecuteHit("example_process.exe")`

It is also possible to instead use the process PID by removing the quotations.

To find the required information, use the following steps:

1. Open the windows task manager through the search bar, or alternatively:
    - Press the following two keys on your keyboard at the same time to open the run dialog: `WINDOWS + R`
    - Type or paste `taskmgr.exe` into the input box and the program should appear.
2. Locate the process that you wish to kill.
3. Right click the selected process and go to details.
4. Make note of, or copy the full executable name including the file extension.
5. Paste the executable in place of `example_process.exe` in the above example, keeping the quotations.

### ExecuteHitlist()

This function is intented to be used after booting the machine or to kill multiple processes at once.

With some modification, multiple hitlist files can be implemented to serve different purposes. To do this, create your hitlist files using the example below and give them different names, remember to use the correct filetype extension. It is recommended to use an incremental naming scheme (ex: hitlist_01; hitlist_02), but do not rename the original as this is the default file when arguments are not parsed to the function.

The functon can be set to attempt the hit multiple times with a set delay between attempts.
1. Input the target file, to use the default hitlist file, pass an empty string or variable such as x.
2. Decide whether to attempt the hitlist multiple times to ensure completion.
3. Input the wait time in milliseconds between each attempt.

At the end it should look like the following example: 
``` AutoHotkey
ExecuteHitlist(x)                          ; Defaults to the original hitlist file with only one attempt (no delay).
ExecuteHitlist("file_target.ahk", 5, 5000) ; Five attempts with a delay of 5000ms.
```

To safeguard personal information the hitlist file is hidden from github and therefore will not come by default, should you wish to use this function, create the file using the example source code provided below.

1. In the file you wish to use the function, inject: `#Include %A_ScriptDir%\Functions\func-Tasker.ahk`
2. Ensure that the hitlist file exists and is in the correct location.
3. Call the function using the example: `ExecuteHitlist(x)`

The variable 'x' does not affect the code in any way and can be replaced by any ascii string.

## Complete source code:

**Location:** `%root%\Functions\func-Tasker.ahk`

**Maintained:** `2021/17/10`

``` AutoHotkey
#NoEnv
#NoTrayIcon
#SingleInstance, Force

SetWorkingDir %A_ScriptDir%

Shortcut(Target) {
    Run %A_ScriptDir%\Assets\Shortcuts\%Target%
    Return
} ; Include the filetype extension.

ExecuteHit(Target) {
    Process, Close, %Target%
    Return
} ; Can also target process PID. (standard syntax 'process_name.exe')

ExecuteHitlist(Target, Attempts, Delay) {
    Recurrance = 0
    if (Attempts = "") {
        Attempts = 1
    }
    while (Recurrance < Attempts) {
        Recurrance++
        Sleep Delay
        if (Target = "") {
            Run %A_ScriptDir%\Assets\Development\Hitlist.ahk
            Return
         } else {
            Run %A_ScriptDir%\Assets\Development\%Target%
            Return
        } ; Include the filetype extension.
    }
    Return
}
```

---

**Location:** `%root%\Assets\Development\Hitlist.ahk`

**Maintained:** `2021/04/10`

``` AutoHotkey
#NoEnv
#NoTrayIcon
#SingleInstance, Force

SetWorkingDir %A_ScriptDir%

Process, Close, CCLibrary.exe
Process, Close, CCXProcess.exe
Process, Close, AdobeIPCBroker.exe
Process, Close, CoreSync.exe
Process, Close, AdobeUpdateService.exe
Process, Close, Adobe Desktop Service.exe
Process, Close, Creative Cloud Helper.exe
Process, Close, XD.exe
Process, Close, YourPhone.exe
Process, Close, YourPhoneServer.exe
Process, Close, EpicGamesLauncher.exe
ExitApp
```

---