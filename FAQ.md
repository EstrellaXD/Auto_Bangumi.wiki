# FAQ
## FAQ
- `AB_DOWNLOADER_PATH` 到底写什么？
  - 这个参数只要和你 qBittorrent 中的参数保持一致即可。
    - Docker：比如 qB 中是 `/downloads` 那就写 `/downloads/Bangumi`，`Bangumi`可以任意更改。
    - Linux/macOS：如果是 `/home/usr/downloads` 或者 `/User/UserName/Downloads` 只要在最后再加一行 `Bangumi` 就行。
    - Windows：`D:\Media\`, 改为 `D:\Media\Bangumi` 
- 没有开始自动下载怎么办：
  - 检查 AutoBangumi 的日志，如果日志一切正常，说明是 qBittorrent 的问题，检查：
    - 设置 >> RSS >> 启用 RSS Torrent 自动下载
    - Options >> RSS >> Enable auto downloading of RSS torrents
    - 设置 >> RSS >> 启用获取 RSS 订阅
    - Options >> RSS >> Enable fetching RSS feeds
    - 检查 qb 配置，看是否有权限新建文件夹
- 没有自动重命名怎么办：
  - 首次运行会等待十分钟等待下载完成才会开始重命名。
  - 如果 `Finished checking` 后有文件个数，但是无法重命名请重新部署。
  - `rename failed` 通常是碰到带有文件夹的合集，目前并不支持这类重命名

## 错误排查