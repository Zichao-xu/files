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
