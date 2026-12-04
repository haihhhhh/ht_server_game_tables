# HT 游戏配置表

**简体中文** · [English](README.en.md)

[HT 游戏服务端模板](https://github.com/haihhhhh/ht_server_game_template)使用的配置表源。策划在 Excel 中调数值，客户端与服务端从同一份源表导出各自需要的格式。

| 源表 | 用途 |
|---|---|
| [items.xlsx](Datas/items.xlsx) | 配置经验道具的编号、使用等级和每件增加的经验。 |
| [levels.xlsx](Datas/levels.xlsx) | 配置每一级所需的累计经验。角色使用道具后，服务端用此表计算等级。 |
| [texts.xlsx](Datas/texts.xlsx) | 按文本 ID 查找内容，例如欢迎语。 |

只改数值时，编辑对应 Excel 即可。新增表或修改字段时，还要同步调整 [tables.xml](Defines/tables.xml) 中的类型、索引和输入文件，再更新两端读取这些字段的代码。[luban.conf](luban.conf) 定义了 `server` 和 `client` 两个导出目标。

## 生成与使用

1. 将本仓库放在服务端模板的同级目录。构建机按[模板构建指南](https://github.com/haihhhhh/ht_server_game_template/blob/master/docs/getting-started.md)准备 Go、Luban 5.1.0 和 .NET 8 运行时。
2. 在模板根目录运行 Windows 的 `scripts\Generate-Tables.bat` 或 Linux 的 `sh scripts/Generate-Tables.sh`。脚本导出 `server` 目标，在 `common/gamedata/generated/` 生成 Go 类型，在 `tables/exported/` 生成 JSON 和包含文件摘要的 `manifest.json`。生成目录请留给工具使用，不放手写代码，也不提交生成物。
3. 发布时把整个 `tables/exported/` 作为同一个版本交给 game。调整表值后，可在每个 game 的控制台执行 `reload-tables <完整包目录>`。校验通过后，原表和等级索引一起切换；正在处理的请求继续使用原版本，校验失败时保留原配置。游戏运行机无需安装 Luban 或 .NET。[配置读取与重载](https://github.com/haihhhhh/ht_server_game_template/blob/master/docs/data-models.md)

客户端可用同一份配置选择 `client` 目标、自行指定输出语言和格式。[Luban 工具](https://github.com/focus-creative-games/luban/releases/tag/v5.1.0) · [MIT 许可证](LICENSE)
