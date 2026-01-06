

预期使用方法 `powershell -ExecutionPolicy Bypass .\deploy.ps1`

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
    Write-Host "running uv synv" -ForegroundColor Yellow
    uv sync --extra cu128
    Write-Host "running flask service" -ForegroundColor Yellow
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
    Write-Host "running uv synv" -ForegroundColor Yellow
    uv sync --extra cu128
    Write-Host "running flask service" -ForegroundColor Yellow
    uv run src/cli.py run-rtc
}
else {
    Write-Host "folder doesn't exist: $extractedDir" -ForegroundColor Red
    exit 1
}
```

虽然Flask启动了但是出现了一些错误

``` bash
Notice: ffmpeg is not installed. torchaudio is used to load audio
If you want to use ffmpeg backend to load audio, please install it by:
        sudo apt install ffmpeg # ubuntu
        # brew install ffmpeg # mac
加载模型 kokoro 失败: Invalid URL 'localhost/v1/tts/models/info/rtc': No scheme supplied. Perhaps 
you meant https://localhost/v1/tts/models/info/rtc?
ERROR:root:Traceback (most recent call last):
  File "D:\Development\powershellcase\ai-learning-assistant-rtc-backend-master\src\cli.py", line 202, in run_rtc
    fastrtc_register = FastRTCRegister(base_url, tts_name, asr_name, vad_model)
                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "D:\Development\powershellcase\ai-learning-assistant-rtc-backend-master\src\rtc\fastrtc_register.py", line 36, in __init__
    self.tts_model = RTCTTSAdapter(base_url, tts_model)
                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "D:\Development\powershellcase\ai-learning-assistant-rtc-backend-master\src\tts\rtc_adapter.py", line 36, in __init__
    self.model_info = self.get_model_info()
                      ^^^^^^^^^^^^^^^^^^^^^
  File "D:\Development\powershellcase\ai-learning-assistant-rtc-backend-master\src\tts\rtc_adapter.py", line 40, in get_model_info
    response = requests.get(
               ^^^^^^^^^^^^^
  File "D:\Development\powershellcase\ai-learning-assistant-rtc-backend-master\.venv\Lib\site-packages\requests\api.py", line 73, in get
    return request("get", url, params=params, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "D:\Development\powershellcase\ai-learning-assistant-rtc-backend-master\.venv\Lib\site-packages\requests\api.py", line 59, in request
    return session.request(method=method, url=url, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "D:\Development\powershellcase\ai-learning-assistant-rtc-backend-master\.venv\Lib\site-packages\requests\sessions.py", line 575, in request
    prep = self.prepare_request(req)
           ^^^^^^^^^^^^^^^^^^^^^^^^^
  File "D:\Development\powershellcase\ai-learning-assistant-rtc-backend-master\.venv\Lib\site-packages\requests\sessions.py", line 484, in prepare_request
    p.prepare(
  File "D:\Development\powershellcase\ai-learning-assistant-rtc-backend-master\.venv\Lib\site-packages\requests\models.py", line 367, in prepare
    self.prepare_url(url, params)
  File "D:\Development\powershellcase\ai-learning-assistant-rtc-backend-master\.venv\Lib\site-packages\requests\models.py", line 438, in prepare_url
    raise MissingSchema(
requests.exceptions.MissingSchema: Invalid URL 'localhost/v1/tts/models/info/rtc': No scheme supplied. Perhaps you meant https://localhost/v1/tts/models/info/rtc?
```

