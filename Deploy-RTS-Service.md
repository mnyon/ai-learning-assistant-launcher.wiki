



预期使用方法 `powershell -ExecutionPolicy Bypass .\deploy.ps1`

脚本说明：

1. 无副作用，只依赖Powershell，不下载额外工具，不改动系统配置。

2. 清理缓存方法：下面共有两个位置清理后即恢复执行前原状。

   1. 删除脚本同目录下`ai-learning-assistant-rtc-backend-shiftonetothree_dev`。

   2. 执行UV之后项目会缓存模型的位置：

   ```
   C:\Users\YOUR\.cache\huggingface
   C:\Users\YOUR\.cache\modelscope
   ```

   

``` powershell
# 预期使用方法 powershell -ExecutionPolicy Bypass .\deploy.ps1

# 设定Hugging Face国内镜像
$env:HF_ENDPOINT = "https://hf-mirror.com"   # 国内镜像
$env:HF_HUB_DISABLE_SYMLINKS = "1"           # Windows 下避免符号链接问题

# 修复 pyproject.toml 中的 en-core-web-sm 下载地址
function Update-SpacyModelUrl {
    param(
        [string]$TomlPath = "pyproject.toml",
        [string]$NewUrl  = "https://ghfast.top/https://github.com/explosion/spacy-models/releases/download/en_core_web_sm-3.8.0/en_core_web_sm-3.8.0-py3-none-any.whl"
    )

    if (-not (Test-Path $TomlPath)) {
        Write-Warning "Did not found $TomlPath, Skip URL edit"
        return
    }

    $content = Get-Content $TomlPath -Raw

    # 用正则把整个 en-core-web-sm 数组抓出来（含任意缩进、换行、空格）
    $pattern = '(?sm)(^\s*en-core-web-sm\s*=\s*\[.*?\n\s*\])'
    $match   = [regex]::Match($content, $pattern)
    if (-not $match.Success) {
        Write-Host "en-core-web-sm block not found, no change made" -ForegroundColor Yellow
        return
    }

    $oldBlock = $match.Value
    # 把里面 URL 部分替换成新地址（保留其余格式）
    $newBlock = $oldBlock -replace '(https?://[^"\s]+)', $NewUrl

    if ($oldBlock -ceq $newBlock) {
        Write-Host "en-core-web-sm address already OK" -ForegroundColor Gray
        return
    }

    # 写回文件
    $newContent = $content.Replace($oldBlock, $newBlock)
    Set-Content -Path $TomlPath -Value $newContent -NoNewline
    Write-Host "Updated en-core-web-sm download address → $NewUrl" -ForegroundColor Green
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
    # 修正需要国内源的包地址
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

Tips：

这个脚本具体做了什么？

1. 设定Hugging Face的国内源作为临时环境，只对当前终端会话有效。
2. 修改RTS服务Python代码中的`toml`文件，将依赖外国源的路径替换为可用国内源。



预期结果：

``` bash
[jieba]: DEBUG | 23:01:07 | Prefix dict has been built successfully.
[TTS]: INFO | 23:01:14 | Model warmup completed
silero_vad.onnx: 100%|███████████████████████| 1.81M/1.81M [00:00<00:00, 16.6MB/s]
INFO:     Warming up VAD model.
INFO:     VAD model warmed up.
INFO:     Started server process [19300]
INFO:     Waiting for application startup.
INFO:     Visit https://fastrtc.org/userguide/api/ for WebRTC or Websocket API docs.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8989 (Press CTRL+C to quit)
[httpx]: INFO | 23:02:03 | HTTP Request: GET https://api.gradio.app/pkg-version "HTTP/1.1 200 OK"
```