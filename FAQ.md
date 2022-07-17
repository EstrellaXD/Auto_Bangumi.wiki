## FAQ
- `AB_DOWNLOADER_PATH` 到底写什么？
  - 这个参数只要和你 qBittorrent 中的参数保持一致即可。
    - Docker：比如 qB 中是 `/downloads` 那就写 `/downloads/Bangumi`，`Bangumi`可以任意更改。
    - Linux/macOS：如果是 `/home/usr/downloads` 或者 `/User/UserName/Downloads` 只要在最后再加一行 `Bangumi` 就行。
    - Windows：`D:\Media\`, 改为 `D:\Media\Bangumi` 


## 错误排查
### 解析错误 `NOT match with XXXXX`
- AB 暂时不支持解析合集，合集请通过 API 添加。
### 没有自动重命名怎么办：
- 如果 `Finished checking` 后有文件个数，但是无法重命名请重新部署。
### `Rename failed`
- 可能是碰到带有文件夹的合集，目前并不支持这类重命名
- 检查文件路径，标准存储路径应为 `/title/Season/Episode.mp4` 如果不为标准格式路径会导致命名错误。发生这类错误请排查 qbittorrent 的配置。
- 非上述问题，请到 issue 反馈。
### `DNS/Connect ERROR`
- 请检查网络连接，如果网络连接正常，请检查 DNS 解析。
- 如果 DNS 解析正常，添加代理。
- 使用 TMDB 请添加代理。
### 没有开始自动下载怎么办：
- 检查 AutoBangumi 的日志，如果日志一切正常，说明是 qBittorrent 的问题，检查：
  - 设置 >> RSS >> 启用 RSS Torrent 自动下载
  - Options >> RSS >> Enable auto downloading of RSS torrents
  - 设置 >> RSS >> 启用获取 RSS 订阅
  - Options >> RSS >> Enable fetching RSS feeds
  - 检查 qb 配置，看是否有权限新建文件夹