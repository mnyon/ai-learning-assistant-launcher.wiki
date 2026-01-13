变动前操作和交互步骤：

0. 安装WSL
1. 点击工具箱
2. 安装指定工具镜像
3. 启动服务

变动后操作和交互步骤：

1. 点击工具箱（本地化）
2. 点击安装
3. 点击启动
4. 点击停止

预期界面和和行为参照：
<img width="1920" height="1040" alt="图片" src="https://github.com/user-attachments/assets/e2b044b1-16e4-4381-bedb-cb31364e2199" />

<img width="1920" height="1040" alt="图片" src="https://github.com/user-attachments/assets/553354bb-4b60-425d-a8e7-e812ddd6e17b" />

安装正常的返回（信息过长是因为PowerShell的脚本执行后的进程返回值把全部IO都打出来了，安装状态为最后的Success）
<img width="1920" height="1040" alt="图片" src="https://github.com/user-attachments/assets/9ecff738-723c-4660-a6f1-35253c3cd03f" />

结束服务
<img width="1920" height="1040" alt="图片" src="https://github.com/user-attachments/assets/0c2569e3-f619-497f-b94a-5eca76804818" />



注意：
1. 检测服务启动和关闭的部分实际上由install.ps1 run.ps1 stop.ps1等几个PowerShell脚本管理进程和服务状态
2. TODO PowerShell的脚本部分不依赖系统特定API，该部分逐渐重写为TS更加健壮