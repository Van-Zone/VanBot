# 市场清单

在线安装只依赖两份静态 JSON。Core 的 `config.json` 里填地址就开启，留空就是关闭：

```json
{
  "adapterApi": "https://raw.githubusercontent.com/Van-Zone/VanBot/main/market/adapters.json",
  "pluginApi": "https://raw.githubusercontent.com/Van-Zone/VanBot/main/market/plugins.json"
}
```

`adapters.json`、`plugins.json` 现在是空清单，等适配器和插件迁出 Core 后往里填内容。

## adapters.json

```json
{
  "adapters": [
    {
      "name": "onebot11",
      "version": "1.0.0",
      "description": "OneBot 11 协议适配器，支持反向 WS / 正向 WS / HTTP 上报",
      "author": "Van-Zone",
      "files": ["client.ts", "converter.ts", "types.ts", "config.schema.json", "package.json"],
      "dependencies": ["ws"]
    }
  ]
}
```

也可以直接是一个数组。文件按 `{清单地址去掉 .json}/<name>/<file>` 下载，比如：

```
https://raw.githubusercontent.com/Van-Zone/VanBot/main/market/adapters/onebot11/client.ts
```

所以清单和文件要放在同一层级，路径别改。

## plugins.json

```json
{
  "plugins": [
    {
      "name": "txt_host",
      "version": "1.0.0",
      "description": "词库宿主",
      "files": ["txt_host.ts"],
      "dependencies": ["iconv-lite"]
    }
  ]
}
```

插件装到 `app/plugin/ts/`。单文件插件就是 `<name>.ts`；需要多文件的按相对路径一起列出来，安装时保持目录结构。

## 发版流程

1. 适配器或插件在各自仓库里改完，跑一次 `npm run check`
2. 把产物按 `<name>/<file>` 放到本仓库 `market/adapters/` 或 `market/plugins/`
3. 更新清单里的 `version`、`files` 和 `dependencies`
4. 提交，走 `main`

用户侧看到新版本后点安装即可，装完重启生效。

## 注意

- 清单里的 `files` 必须包含 `client.ts`（或 `client.js`）和 `package.json`，否则装上也加载不了
- `dependencies` 里写 npm 包名，安装时会自动装进 `app/`
- 不收读取本机数据库、抓取凭证、绕过平台风控的适配器，PR 会直接拒
