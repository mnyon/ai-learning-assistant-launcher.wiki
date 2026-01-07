预期使用方法 `powershell -ExecutionPolicy Bypass .\deploy.ps1`

脚本说明：

1. 无副作用，只依赖Powershell，不下载额外工具，不改动系统配置。
2. 清理方法：删除该脚本并删除解压目录`ai-learning-assistant-rtc-backend-shiftonetothree_dev`。

``` powershell
# 预期使用方法 powershell -ExecutionPolicy Bypass .\deploy.ps1

# 修复 pyproject.toml 中的 en-core-web-sm 下载地址
function Update-SpacyModelUrl {
    param(
        [string]$TomlPath = "pyproject.toml",
        [string]$NewUrl  = "https://ghfast.top/https://github.com/explosion/spacy-models/releases/download/en_core_web_sm-3.8.0/en_core_web_sm-3.8.0-py3-none-any.whl"
    )

    if (-not (Test-Path $TomlPath)) {
        Write-Warning "Did not found $TomlPath,Skip URL edit"
        return
    }

    # 读取全文
    $content = Get-Content $TomlPath -Raw

    # 正则替换：保留缩进与引号风格，只换 URL
    $pattern = '(?m)(^\s*en-core-web-sm\s*=\s*\[\s*\{\s*url\s*=\s*)"[^"]*("\s*\}\s*\])'
    $replace = "`${1}$($NewUrl -replace '\$','$$$$')`$2"

    $newContent = $content -replace $pattern, $replace

    if ($newContent -ne $content) {
        Set-Content -Path $TomlPath -Value $newContent -NoNewline
        Write-Host "UPdated en-core-web-sm download address → $NewUrl" -ForegroundColor Green
    } else {
        Write-Host "en-core-web-sm address did not need to edit" -ForegroundColor Gray
    }
}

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
$zipUrl = "https://codeload.github.com/ai-learning-assistant-dev/ai-learning-assistant-rtc-backend/zip/refs/heads/shiftonetothree_dev"
$zipFile = "repo.zip"
$extractedDir = "ai-learning-assistant-rtc-backend-shiftonetothree_dev"

# 检查是否已经解压过，如果解压目录存在则跳过下载和解压
if (Test-Path $extractedDir) {
    Write-Host "code is unziped..." -ForegroundColor Green
    Set-Location $extractedDir
    Write-Host "edit uv package download resouces" -ForegroundColor Yellow
    Update-SpacyModelUrl
    Write-Host "running uv sync" -ForegroundColor Yellow
    uv sync --extra cu128
    Write-Host "running flask service" -ForegroundColor Yellow
    uv run .\main.py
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
    Write-Host "edit uv package download resouces" -ForegroundColor Yellow
    Update-SpacyModelUrl
    Write-Host "running uv synv" -ForegroundColor Yellow
    uv sync --extra cu128
    Write-Host "running flask service" -ForegroundColor Yellow
    uv run .\main.py
}
else {
    Write-Host "folder doesn't exist: $extractedDir" -ForegroundColor Red
    exit 1
}
```

预期结果：

``` bash
silero_vad.onnx: 100%|████████████████████████████████| 1.81M/1.81M [00:00<00:00, 16.5MB/s]
INFO:     Warming up VAD model.
INFO:     VAD model warmed up.
INFO:     Started server process [17948]
INFO:     Waiting for application startup.
INFO:     Visit https://fastrtc.org/userguide/api/ for WebRTC or Websocket API docs.        
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8989 (Press CTRL+C to quit)
[httpx]: INFO | 11:07:18 | HTTP Request: GET https://api.gradio.app/pkg-version "HTTP/1.1 200 OK"
```