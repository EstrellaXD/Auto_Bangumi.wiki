## 使用 Docker-cli 部署
1. **设置环境变量**

添加环境变量（注意这里最好手动输入）详细内容请参考 [Docker Compose](https://github) 章节中同样内容
```shell
export \
DOWNLOAD_PATH=/path/downloads \
RSS=<RSS_LINK> \
```
2. **生成 Volume**

```shell
docker volume create --name=ab-config
```

3. **使用 Docker-cli 部署 AutoBangumi**

复制以下命令运行即可。

```shell
docker run -d \
  --name=AutoBangumi \
  -e AB_DOWNLOAD_PATH=$DOWNLOAD_PATH \
  -e AB_RSS=$RSS \
  -v bangumi-volume:/config \
  --network=host \
  --dns=8.8.8.8 \
  --restart unless-stopped \
  estrellaxd/auto_bangumi:latest
```

注意如果你的 qBittorrent 的 WebUI 不是默认端口，还需要按照完成的配置方式进行配置。
```shell
docker run -d \
  --name=AutoBangumi \
  -e TZ=Asia/Shanghai \ #optional
  -e AB_INTERVAL_TIME=7200 \ #optional
  -e AB_DOWNLOADER_HOST=localhost:8080 \ #optional
  -e AB_DOWNLOADER_USERNAME=admin \ #optional
  -e AB_DOWNLOADER_PASSWORD=adminadmin \ #optional
  -e AB_METHOD=pn \ #optional
  -e AB_GROUP_TAG=True \ #optional
  -e AB_DOWNLOAD_PATH=/path/downloads \
  -e AB_NOT_CONTAIN=720 \ #optional
  -e AB_RSS=<YOUR_RSS_ADDRESS> \
  -v bangumi-volume:/config \
  --network=host \
  --dns=8.8.8.8 \
  --restart unless-stopped \
  estrellaxd/auto_bangumi:latest
```
推荐使用 *[Portainer](https://www.portainer.io)* 等带有 UI 的 Docker 管理器进行进阶部署


## 部署结果：
```other
[2022-07-09 21:55:19,164] INFO:	                _        ____                                    _ 
[2022-07-09 21:55:19,165] INFO:	     /\        | |      |  _ \                                  (_)
[2022-07-09 21:55:19,166] INFO:	    /  \  _   _| |_ ___ | |_) | __ _ _ __   __ _ _   _ _ __ ___  _ 
[2022-07-09 21:55:19,167] INFO:	   / /\ \| | | | __/ _ \|  _ < / _` | '_ \ / _` | | | | '_ ` _ \| |
[2022-07-09 21:55:19,167] INFO:	  / ____ \ |_| | || (_) | |_) | (_| | | | | (_| | |_| | | | | | | |
[2022-07-09 21:55:19,168] INFO:	 /_/    \_\__,_|\__\___/|____/ \__,_|_| |_|\__, |\__,_|_| |_| |_|_|
[2022-07-09 21:55:19,169] INFO:	                                            __/ |                  
[2022-07-09 21:55:19,169] INFO:	                                           |___/                   
[2022-07-09 21:55:19,170] INFO:	Version 2.5.8  Author: EstrellaXD Twitter: https://twitter.com/Estrella_Pan
[2022-07-09 21:55:19,171] INFO:	GitHub: https://github.com/EstrellaXD/Auto_Bangumi/
[2022-07-09 21:55:19,172] INFO:	Starting AutoBangumi...
[2022-07-09 21:55:20,717] INFO:	Add RSS Feed successfully.
[2022-07-09 21:55:21,761] INFO:	Start collecting RSS info.
[2022-07-09 21:55:23,431] INFO:	Finished
[2022-07-09 21:55:23,432] INFO:	Running....
[2022-07-09 22:01:24,534] INFO:	[NC-Raws] 继母的拖油瓶是我的前女友 - 01 (B-Global 1920x1080 HEVC AAC MKV) [0B604F3A].mkv >> 继母的拖油瓶是我的前女友 S01E01.mkv
[2022-07-09 22:01:24,539] INFO:	Finished checking 131 files' name, renamed 1 files.
[2022-07-09 23:55:31,843] INFO:	Start collecting RSS info.
[2022-07-09 23:55:37,269] INFO:	Finished
[2022-07-09 23:55:37,270] INFO:	Running....
[2022-07-10 00:13:38,855] INFO:	[NC-Raws] Lycoris Recoil 莉可麗絲 - 02 (Baha 1920x1080 AVC AAC MP4) [1160E633].mp4 >> Lycoris Recoil 莉可麗絲 S01E02.mp4
[2022-07-10 00:13:38,869] INFO:	Finished checking 131 files' name, renamed 1 files.
[2022-07-10 00:43:40,777] INFO:	[NC-Raws] Lycoris Recoil 莉可麗絲 - 01 (Baha 1920x1080 AVC AAC MP4) [7E742084].mp4 >> Lycoris Recoil 莉可麗絲 S01E01.mp4
[2022-07-10 00:43:40,811] INFO:	Finished checking 132 files' name, renamed 1 files.
```