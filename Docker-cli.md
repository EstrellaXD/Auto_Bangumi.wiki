# 使用 Docker-cli 部署
## 环境变量
添加环境变量（注意这里最好手动输入）详细内容请参考 [Docker Compose]() 章节中同样内容
```shell
export \
DOWNLOAD_PATH=/path/downloads \
RSS=<RSS_LINK> \
```

## 部署 AutoBangumi
复制以下命令运行即可。

```shell
docker run -d \
  --name=AutoBangumi \
  -e AB_DOWNLOAD_PATH=$DOWNLOAD_PATH \
  -e AB_RSS=$RSS \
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
  --network=host \
  --dns=8.8.8.8 \
  --restart unless-stopped \
  estrellaxd/auto_bangumi:latest
```
推荐使用 *[Portainer](https://www.portainer.io)* 等带有 UI 的 Docker 管理器进行进阶部署


## 部署结果：
```other
2022-06-05 16:38:49 INFO: Add RSS Feed successfully.
2022-06-05 16:38:50 INFO: Adding Kawaii dake ja Nai Shikimori-san Season 1
2022-06-05 16:38:50 INFO: Adding Kakkou no Iinazuke Season 1
2022-06-05 16:38:50 INFO: Adding SPYxFAMILY Season 1
2022-06-05 16:38:50 INFO: Adding Love Live！虹咲学园 学园偶像同好会 Season 2
2022-06-05 16:38:50 INFO: Adding CUE! Season 1
2022-06-05 16:38:50 INFO: Adding Kaguya-sama wa Kokurasetai Season 3
2022-06-05 16:38:50 INFO: Adding Shokei Shoujo no Virgin Road Season 1
2022-06-05 16:38:50 INFO: Adding Kakkou no Iikagen Season 1
2022-06-05 16:38:50 INFO: Adding Summer Time Rendering Season 1
2022-06-05 16:38:50 INFO: Adding Mahoutsukai Reimeiki Season 1
2022-06-05 16:38:50 INFO: Adding Paripi Koumei Season 1
2022-06-05 16:38:50 INFO: Adding Komi-san wa, Komyushou Desu. Season 1
2022-06-05 16:38:50 INFO: Adding Deaimon Season 1
2022-06-05 16:38:50 INFO: Adding Tate no Yuusha no Nariagari Season 2
2022-06-05 16:38:50 INFO: Adding Shijou Saikyou no Daimaou Season 1
2022-06-05 16:38:50 INFO: Adding Yuusha, Yamemasu Season 1
2022-06-05 16:38:50 INFO: Adding Tomodachi Game Season 1
2022-06-05 16:38:50 INFO: Adding Machikado Mazoku: 2-choume Season 1
2022-06-05 16:38:50 INFO: Start collecting past episodes.
2022-06-05 16:39:32 INFO: Start adding rules.
2022-06-05 16:39:32 INFO: Finished.
2022-06-05 16:39:32 INFO: Waiting for downloading torrents...
2022-06-05 16:49:32 INFO: Finished checking 185 file's name.
2022-06-05 16:49:32 INFO: Renamed 0 files.
2022-06-05 16:49:32 INFO: Finished rename process.
```