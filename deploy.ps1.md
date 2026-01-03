
保存内容到文件`deploy.ps1`，使用方法：`powershell .\deploy.ps1`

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

# 下载仓库zip文件
$zipUrl = "https://codeload.github.com/ai-learning-assistant-dev/ai-learning-assistant-rtc-backend/zip/refs/heads/master"
$zipFile = "repo.zip"
$extractedDir = "ai-learning-assistant-rtc-backend-master"

# 检查是否已经解压过，如果解压目录存在则跳过下载和解压
if (Test-Path $extractedDir) {
    Write-Host "code is unziped..." -ForegroundColor Green
    Set-Location $extractedDir
    Write-Host "running uv command..." -ForegroundColor Yellow
    uv run src/cli.py run-rtc
    exit 0
}

# 检查zip文件是否已存在，避免重复下载
if (Test-Path $zipFile) {
    Write-Host "code is downloaded" -ForegroundColor Green
} else {
    try {
        Write-Host "Downloading code zip..." -ForegroundColor Yellow
        Invoke-WebRequest -Uri $zipUrl -OutFile $zipFile
        Write-Host "download done" -ForegroundColor Green
    }
    catch {
        Write-Host "download failed: $($_.Exception.Message)" -ForegroundColor Red
        exit 1
    }
}

# 解压到当前路径
try {
    Write-Host "unzipping..." -ForegroundColor Yellow
    Expand-Archive -Path $zipFile -DestinationPath . -Force
    Write-Host "unziped" -ForegroundColor Green
}
catch {
    Write-Host "zip the code failed: $($_.Exception.Message)" -ForegroundColor Red
    exit 1
}

# 进入解压后的目录并执行命令
if (Test-Path $extractedDir) {
    Set-Location $extractedDir
    Write-Host "running uv command..." -ForegroundColor Yellow
    uv run src/cli.py run-rtc
}
else {
    Write-Host "folder doesn't exist: $extractedDir" -ForegroundColor Red
    exit 1
}
```

<img width="1037" height="434" alt="image" src="https://github.com/user-attachments/assets/a9a664e0-2079-47d2-9ab6-a1562fe2b99c" />

