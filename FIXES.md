# 这个 fork 改了什么

上游 `fscarmen/sing-box` 的菜单 **[7] 升级内核、安装BBR、DD脚本**（也即 `sb -b`）只是
转去执行 `ylx2016/Linux-NetSpeed` 的 `tcpx.sh`。在新系统上（Debian 13 trixie、Ubuntu 24.04 等）
用它的 **10. 安装 XANMOD(LTS)** 会静默失败：

1. `tcpx.sh` 把 XanMod 源写成 `deb.xanmod.org releases main`。`releases` 这个 dist 已经 404，
   `apt update` 报 `does not have a Release file`，仓库被禁用，接着
   `Unable to locate package linux-xanmod-lts-x64v3`。
2. 它不检查 `apt install` 的退出码，包没装上照样打印 **「内核安装完毕」**，
   看起来像成功了。

## 改法

新增 `tcpx_run()`，`sb -b`、菜单 `[6]`、菜单 `[7]` 三处调用统一走它：

- 把 `tcpx.sh` 下载到临时文件再执行，不再 `bash <(wget ...)` 直连进程替换；
- 下载 `tcpx.sh` 时先走 `check_cdn` 选中的线路，失败再直连并逐个试内置镜像；每个地址优先 IPv4（`raw.githubusercontent.com` 的 IPv6 边缘会间歇返回 `503 Backend.max_conn reached`），IPv4 全失败再放开地址族；失败时输出返回码、URL 和最后一条错误；
- 按 `/etc/os-release` 的 `VERSION_CODENAME` 把源改写成
  `https://deb.xanmod.org <代号> main`；仓库里没有该代号时回退 `bookworm`；
- 给 `linux-xanmod-*-x64v1/v2/v3` 的安装行补上失败退出，不再假报「安装完毕」。

顺手把 `create_shortcut` 生成的 `/usr/bin/sb` 指向这个 fork，装完之后 `sb` 用的就是打过补丁的版本。

## 订阅模板下载

`ensure_subscription_templates()` 下载 `clash` / `clash2` / `sing-box` 模板时也会被 GitHub raw 的瞬时 `503 Backend.max_conn reached` 打到，表现为 `下载订阅模板失败。`。现在每个模板优先 IPv4、`wget` 失败换 `curl`，并按 `check_cdn` 线路 / 直连 / 内置镜像逐个尝试，最多重试 4 轮，成功后再原子替换到 `${TEMP_DIR}`。

## 实测

Debian 13（6.12.41 cloud 内核）上跑 `sb → 7 → 10`：

| 项 | 结果 |
|---|---|
| 修复前 | 源 404 → 包找不到 → 仍提示装完 |
| 修复后 | 装上 `linux-image-6.18.64-x64v3-xanmod1` |
| 重启后 | `6.18.64-x64v3-xanmod1`，BBR + fq 正常，旧内核保留可回退 |

## 用法

```bash
bash <(wget -qO- https://raw.githubusercontent.com/anzhujack/sing-box-script/main/sing-box.sh)
```

装完后 `sb` 直接可用，其余菜单和上游一致。
