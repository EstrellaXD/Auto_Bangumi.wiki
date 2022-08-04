## ❌ 常用问题排错流程
1. 部署完 AB 之后请先查看 Log，如果 Log 报错请遵照错误地点进行排查修正。如果运行如下说明 AB 运行正常，且与 QB 连接良好：
  ```bash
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
  ```
2. 如果此时 QB 中没有下载任务，请转到 RSS 自动下载规则页面，检查 AB 建立的规则是否正确。
   1. 查看 RSS 订阅，如果是正常的 RSS 图标，说明 RSS 订阅正常，如果是问题图标，说明 RSS 订阅有问题，请检查 RSS 订阅或者网络连接。
   2. 如果没有任何下载规则，请检查 RSS 订阅是否是空白，`AB_NOT_CONTAIN` 是否设置太多过滤值。
   3. 检查添加的规则是否是正确的，如果出现错误，请到 [issue](https://www.github.com/EstrellaXD/Auto_Bangumi/issues) 反馈。
   4. 如果有下载规则没有下载，点击规则，并且检查右侧是否命中条目。如果没有命中条目，请删除一下过滤值。
   5. 检查自动下载规则中「总是暂停」是否关闭
3. 此时 QB 应该存在下载任务。
   1. 如果下载任务出现路径问题，请检查 QB 设置中的「保存管理」中的「默认种子管理模式」是否为「手动」，若不是请调整为「手动」
   2. 如果下载全部为感叹号，或者下载路径中没有新建归类文件夹吗，请检查 QB 的权限。
4. 如果上述排查均不能生效，请尝试重新部署一个新的 qBittorrent。
5. 如果仍然无效，请带着 LOG 到 [issue](https://www.github.com/EstrellaXD/Auto_Bangumi/issues) 反馈。

## ⬇️ 下载以及关键词过滤
### 下载路径填写
- `AB_DOWNLOADER_PATH` 到底写什么？
  - 这个参数只要和你 qBittorrent 中的参数保持一致即可。
    - Docker：比如 qB 中是 `/downloads` 那就写 `/downloads/Bangumi`，`Bangumi`可以任意更改。
    - Linux/macOS：如果是 `/home/usr/downloads` 或者 `/User/UserName/Downloads` 只要在最后再加一行 `Bangumi` 就行。
    - Windows：`D:\Media\`, 改为 `D:\Media\Bangumi` 
### 没有开始自动下载怎么办：
- 检查 AutoBangumi 的日志，如果日志一切正常，说明是 qBittorrent 的问题，检查：
  - 设置 >> RSS >> 启用 RSS Torrent 自动下载
  - Options >> RSS >> Enable auto downloading of RSS torrents
  - 设置 >> RSS >> 启用获取 RSS 订阅
  - Options >> RSS >> Enable fetching RSS feeds
  - 检查 qb 配置，看是否有权限新建文件夹
### 下载没有存储在正确的目录中
- 检查 `AB_DOWNLOADER_PATH` 是否正确。
- 检查 qBittorrent 的配置，PGID 与 PUID ，看是否有权限新建文件夹。可以尝试手动下载任意种子并且指定目录，如果出现错误或者未新建目录为文件夹权限问题。
- 检查 qBittorrent 的默认配置，Saving Management 选项请选择手动保存。
### 下载很多怎么办？
- 检查一下蜜柑订阅是否订阅了一部番剧的全部字幕组。请一部番剧只订阅一个组，最好开启高级订阅。
  - 高级定于在 蜜柑计划 的用户设置中开启
- 正则过滤不到位，请参考下一节拓展正则表达式。
### 过滤关键词怎么写。
AB 中的 `AB_NOT_CONTAIN` 参数是正则表达式，只会在建立规则的时候添加，后续如果要拓展规则，请在 qBittorrent 的 RSS 自动下载规则中进一步拓展。
- 过滤关键词是正则表达式，只需要把不需要的关键词用 `|` 间隔开即可。
- 默认 `720|\d+-\d+` 这个规则会过滤掉所有合集和 720P 的番剧，如果要添加，请在部署 AB 之前添加完成，后续修改环境变量只会影响到新添加的规则。
- 常用正则关键词（中间用 `|` ）隔开：
  - `720` 过滤 720、720P、720p 等等
  - `\d+-\d+` 过滤合集，比如 [1-12]
  - `[Bb]aha` 过滤 Baha 的番剧
  - `[Bb]ilibili`、`[Bb]-Global` 过滤 Bilibili 的番剧
  - `繁`、`CHT` 过滤繁体字幕
- 如果想要命中关键词，请在 QB 包含中用这种形式添加：`XXXXX+1080P\+` ，其中 `1080P\+` 表示命中 1080P+ 的番剧。
### 第一次部署出了问题下了很多不想下的番剧怎么办？
1. 删除 QB 中多余的自动下载规则，和文件。
2. 检查订阅，和过滤规则。
3. 在浏览器中访问 resetRule API 地址 `http://localhost:7892/api/v1/resetRule` ，重置规则。
4. 重启一下 AB 。
### AB 中识别的 RSS 条目比订阅的少
新版本中 AB 的过滤器也会默认过滤所有 RSS 条目，在设置的时候请不要一股脑全部加上过滤。如果想要细分下载，请到 qBittorrent 的 RSS 自动下载规则更改。
### 过滤关键词不起作用
- 请检查是否正确设置了 `AB_NOT_CONTAIN` 参数。
- 请在 QB 的 RSS 自动下载规则中检查，可以看右侧命中的 RSS，调整下载规则，点击 save 之后可以看到是哪个关键词出现错误。
## 🎬 番剧补全相关
### 番剧补全不起作用
- 请检查是否正确设置了 `AB_EP_COMPLETE` 参数。
- 旧版本的 AB 不支持修改参数临时启用补全，请清除数据并重新部署。
- 2.5.15 版本之后的 AB 支持临时启用。
## 📁 重命名相关
### 解析错误 `NOT match with XXXXX`
- AB 暂时不支持解析合集，合集请通过 API 添加。
- 如果非合集，请在 issue 中反馈问题。
### `Rename failed` 或者重命名失败怎么办？
- 可能是碰到带有文件夹的合集，目前并不支持这类重命名
- 检查文件路径，标准存储路径应为 `/title/Season/Episode.mp4` 如果不为标准格式路径会导致命名错误。发生这类错误请排查 qbittorrent 的配置。
- 非上述问题，请到 issue 反馈。
### 没有自动重命名怎么办？
- 如果 `Finished checking` 后有文件个数，但是无法重命名请重新部署。
- AB 只会重命名已经下载的文件。
### 如何让 AB 重命名非 AB 添加的番剧
- 只需要把种子的类别更改为 `Bangumi` 即可。
## 🌍 API 与网络链接
### 无法连接到 qBittorrent
- 检查 AB 中的 `AB_DOWNLOADER_HOST` 参数是否正确。
- 在不同容器中无法互相访问，可以在 QB 的网络连接的链接中，设定链接 AB。
- 可以把 AB 的网络设定为 HOST 模式。
### `DNS/Connect ERROR`
- 请检查网络连接，如果网络连接正常，请检查 DNS 解析。
- 如果 DNS 解析正常，添加代理。
- 使用 TMDB 请添加代理。
### API 如何使用
API 分为 GET 类型和 POST 类型。
- GET 类型不需要像 AB 传输数据，只需要在浏览器地址栏中访问提供的 API 网址即可调用。也可使用 `curl` 等工具调用。
- POST 类型需要向 AB 传输 JSON 数据，可以使用 iOS/macOS 中的快捷指令或者其他平台的 `curl` 或者其他 API 工具进行调用。
### 无法调用 API
- 检查一下 Docker 中是否映射容器端口。
- 检查一下运行命令是否为 `./run.sh` 若为 `python3 app.py` 可能你是从早期版本升级的，请重新部署一下 AB。
## 🐬 Docker 相关
### 如何自动更新
可以通过在 Docker 中运行一个 `watchtower` 的守护进程，守护进程会自动更新你的容器。

[watchtower](https://containrrr.dev/watchtower) 官方文档

如果有上述没有覆盖的问题，请到 [issue](https://www.github.com/EstrellaXD/Auto_Bangumi/issues) 按照 bug 模板反馈。
