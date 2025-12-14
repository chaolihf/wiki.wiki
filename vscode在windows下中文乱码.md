记录Windows下Vscode终端中文乱码解决方案
https://zhuanlan.zhihu.com/p/15126551955

在vscode中搜索terminal.integrated.profiles，输入如下的参数

```
"PowerShell": {
            "source": "PowerShell",
            "icon": "terminal-powershell",
            "args": ["-NoExit", "-Command", "& { [Console]::OutputEncoding = [System.Text.Encoding]::UTF8 }"] 
        },
        "Command Prompt": {
            "path": [
                "${env:windir}\\Sysnative\\cmd.exe",
                "${env:windir}\\System32\\cmd.exe"
            ],
            "args": ["/K", "chcp 65001"],
            "icon": "terminal-cmd"
        },
```