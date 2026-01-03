1. [Tiny10](https://tinyos.top/docs/tiny10/#:~:text=Tiny10)
2. VirtualBox

``` powershell
# 检查 uv 是否存在并可调用
$uv = Get-Command -Name uv
if ($uv) {
    Write-Output "uv installed,pasth:$($uv.Source)"
} else {
    Write-Warning "undound uv"
}
```

这可能会遇到错误

```power	
PS C:\> powershell .\check_uv.ps1
.\check_uv.ps1 : File C:\check_uv.ps1 cannot be loaded because running scripts is disabled on this system. For more
information, see about_Execution_Policies at https:/go.microsoft.com/fwlink/?LinkID=135170.
At line:1 char:1
+ .\check_uv.ps1
+ ~~~~~~~~~~~~~~
    + CategoryInfo          : SecurityError: (:) [], PSSecurityException
    + FullyQualifiedErrorId : UnauthorizedAccess
```

这里有一个[解决方案](https://blog.csdn.net/lildkdkdkjf/article/details/125535234)，但是不清楚怎么自动化这个过程，一定要用户手动执行吗？

现在给出完整的Powershell脚本检查uv是否安装并遵循uv官方安装推荐安装uv到全局环境。（注：官方的安装脚本并不触发管理员授权，即UAC，安装到当前用户中。）。

使用方法：

powershell check_uv_or_install.ps1

``` powershell
# 第一次检查 uv 是否存在
$uv = Get-Command -Name uv -ErrorAction SilentlyContinue
if ($uv) {
    Write-Output "uv installed, path: $($uv.Source)"
} else {
    Write-Warning "uv not found, ready to install..."

    # 通过官方脚本安装
    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

    # 因为正常来说需要重新启动命令行才能刷新系统环境
    # 并不清楚为什么两类路径需要拼接才能发挥作用，但是可行
    $env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" +
                [System.Environment]::GetEnvironmentVariable("Path","User")

    # 再次检查
    $uv = Get-Command -Name uv -ErrorAction SilentlyContinue
    if ($uv) {
        Write-Output "uv installed, path: $($uv.Source)"
    } else {
        Write-Warning "uv still not found after installation"
    }
}
```

一种很少见的情况，如果用户没有安装Winget，那么需要先安装才方便安装Git，[winget-install](https://github.com/asheroto/winget-install/tree/master#:~:text=%20winget-install)。

```powershell
# 检查当前是否安装git

# 如果没有安装试着用 winget install --id Git.Git -e --source winget 进行安装
```

TODO

```powershell
# download git repo
# https://github.com/ai-learning-assistant-dev/ai-learning-assistant-rtc-backend.git
# 
```

TODO

```powershell
# 尝试对当前的路径下指定 uv sync --extra cpu

# 尝试执行 uv run src/cli.py run-rtc
```

