1. 克隆并进入 AutoBangumi 的 `git` 仓库：

   ```powershell
   git clone https://github.com/EstrellaXD/Auto_Bangumi.git
   cd Auto_Bungumi
   ```

2. 修改 `src\main.py` 以允许 `DEV_VERSION` 下仍然可以显示 Web UI：

   ```powershell
   ((Get-Content -path .\src\main.py -Raw) -replace 'if VERSION != "DEV_VERSION":','if True:') | Set-Content -Path .\src\main.py
   ```

3. 创建一个新的分支，以方便后续更新时与远程 `main` 分支合并：

   ```powershell
   git checkout -b non-docker-deployment
   git commit -a -m "Enable WebUI for dev version"
   ```

4. 新建 `python` 虚拟环境、激活并安装依赖（需保证 `python -V` 打印的版本符合 `Dockerfile` 中的要求，如 `FROM python:3.11-alpine AS APP`）

   ```powershell
   python -m venv env
   .\env\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

     这时就可以测试一下运行是否正常了，正常的话就 `commit`.

5. 下载 WebUI 并安装：

   ```powershell
   Invoke-WebRequest -Uri "https://github.com/Rewrite0/Auto_Bangumi_WebUI/releases/latest/download/dist.zip" -OutFile "dist.zip"
   Expand-Archive -Path "dist.zip"
   mv dist src\templates
   ```

6. 创建 `data` 与 `config` 目录和空白的 `config_dev.json`（如果有必要将这些目录存储在其他位置，建议使用 Junction Directory 链接即可）

   ```powershell
   mkdir src\data
   mkdir src\config
   echo "{}" > src\config\config_dev.json
   ```

7. 运行程序测试是否配置正确：

   ```powershell
   cd src
   python main.py
   ```

8. 接下来配置成服务以实现开机自启，以下以 `nssm` 为例：

   ```powershell
   nssm install AutoBangumi (Get-Command python).Source
   nssm set AutoBangumi AppParameters (Get-Item .\main.py).FullName
   nssm set AutoBangumi AppDirectory (Get-Item ..).FullName
   nssm set AutoBangumi Start SERVICE_DELAYED_AUTO_START
   ```

