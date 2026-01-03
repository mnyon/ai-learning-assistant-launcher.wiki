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