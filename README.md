# files

在装后台的 Linux 机器上运行（需要 curl、openssl、docker）：

安装 / 升级（再运行一次 = 升级到最新版）：

```sh
curl -fsSL https://gh-proxy.com/https://github.com/Zichao-xu/files/releases/latest/download/install.sh | sh
```

卸载（先把每个实例的最终备份导出到 ~/wxai-backups，再删干净）：

```sh
curl -fsSL https://gh-proxy.com/https://github.com/Zichao-xu/files/releases/latest/download/install.sh | sh -s uninstall
```

能直连 GitHub 的机器可去掉开头的 `https://gh-proxy.com/`；gh-proxy 不通时换成 `https://ghfast.top/`。

放在域名或反向代理后面时，用环境变量指定（加在 `| sh` 前面，例如 `| WXAI_HOST=https://wx.example.com WXAI_BIND=127.0.0.1 sh`）：

| 变量 | 作用 |
|---|---|
| `WXAI_HOST` | 控制台对外地址（缺省：本机局域网 IP） |
| `WXAI_BIND` / `WXAI_PORT` | 监听地址 / 端口（放在反向代理后面用 `127.0.0.1`） |
| `WXAI_CERT` / `WXAI_KEY` | 正规证书（有了手机就不用额外信任自签证书） |
| `WXAI_NAME` / `WXAI_SCOPE` | 实例名 / 租户名 |
