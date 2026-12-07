# 接手这个仓 —— 从这里开始

> **给新会话的第一页。** 读完再动手。
> 仓：`dsh-wsl-kit` ｜ 主力检出 **`~/src/dsh-wsl-kit`** ｜ 分支 **`master`**
> 当前验证的 dsh：**`0.2.3-alpha.4`**

---

> Node.js 最低版本：**24.22.3**（0.2.3-alpha.1 起）。Cordis 4.2.0-alpha.3 / Loader 1.2.0-alpha.3 / Include 1.2.0-alpha.3。
>
> **2026-12-07 · 0.2.3-alpha.4 安装形态**：线上运行的是自包含的 `npm` 包
> `~/.local/lib/node_modules/@deepseek-ai/dsh`，`~/.local/bin/dsh` 指向它的 `lib/bin.js`；
> Node 使用 `~/.local/node-v24.22.3`。重启与保活仍走 kit 的
> `restart-dsh-web-detached.sh` / `revive-dsh.sh`，Windows 侧中继固定在 `:3081`。

## 一、这个仓是什么

**元仓**：文档 + 安装脚本 + 本地定制。**不含插件运行时代码**，**没有 `package.json`**，
**不是插件**（不要给它加 `dsh.bundle`，也不要 `link:` 它）。

它服务一个具体的错配：**浏览器在 Windows，agent 在 WSL。**
每一处跨操作系统的地方，在这个仓里只处理一次。

---

## 二、先读哪几页

| 想知道 | 读 |
|---|---|
| **怎么维护、有哪些不变量、改东西的连带影响** | [`docs/MAINTENANCE.zh.md`](./docs/MAINTENANCE.zh.md) ★ 主文档，九节 |
| dsh 升级怎么做（含四个坑） | MAINTENANCE **第六节** + **第八节** |
| 重启后浏览器怎么自己回来 | MAINTENANCE **第七节** |
| 新机器怎么装 | [`bootstrap/README.zh.md`](./bootstrap/README.zh.md) |
| 排障 | [`docs/TROUBLESHOOTING.zh.md`](./docs/TROUBLESHOOTING.zh.md) |
| 本仓的设计意图 | [`docs/SELF-EVOLUTION.zh.md`](./docs/SELF-EVOLUTION.zh.md) |

---

## 三、日常最容易踩的三件事

### 3.1 ★ 检出在 `/mnt/c`，有几百个文件显示"已修改"

**那是 CRLF，不是改动。** 判据：

```sh
# 两端都去掉 \r 再比 md5 —— 相同就是假象
git show HEAD:FILE | tr -d '\r' | md5sum
tr -d '\r' < FILE | md5sum
```

★ **`--ignore-all-space` 不管用**（它不忽略 `\r`）。提交时永远 `git add -- 'README*.md'`，
别 `git add -A`。

### 3.2 ★ 两份检出

```
~/src/dsh-wsl-kit                    主力，在这里改
/mnt/c/…/AIFullStackDevelopment/
   dsh-wsl-kit.mirror                镜像，git pull 即同步
```

**同名的问题已经解决**（镜像改名了），但改之前仍要确认改的是哪一份。

### 3.3 推之前先看文档有没有漂

两个脚本都从 `DSH_WSL_ROOT` 取检出根；不给的话，审计取 kit 自己的上一级目录。
插件与 kit 不在同一级时就必须给。

```sh
export DSH_WSL_ROOT=<你的检出根>
python3 scripts/audit-readmes.py          # 退出码 1 = 有发现
python3 scripts/fix-plugin-version.py     # 能机械修的那一类
```

审计只认**插件仓** —— 判据是 `package.json` 里有 `dsh` 字段。同一目录下的库
（`dsh-wsl-common`）、独立工具（`dsh-steward`）、草稿目录都不是插件，会被跳过。

---

## 四、这套仓的全貌（写操作前必看）

```
★ 插件仓            70 个（GitHub 上 75 个 dsh*，减去 4 个非插件仓与 1 个库）
★★ 检出位置          <你的检出根>（本机是 /mnt/c/Users/<你>/Desktop/AIFullStackDevelopment）/dsh-*
★★★ origin 全部 HTTPS（不是 SSH —— SSH key 没通）
```

**几个不是插件的：**

| 仓 | 是什么 |
|---|---|
| `dsh-wsl-kit` | 本仓（元仓） |
| `dsh-wsl-common` | 库（无 `dsh` 字段）—— **不该有兼容性表** |
| `dsh-steward` | 监督系统（独立项目） |
| `dsh-cordis-backport` | cordis 补丁与审计（独立项目） |
| `dsh-ga-survey` | 调研材料（内容已归 `~/GO/research/ga-survey/`） |

---

## 五、推出去的东西怎么写

**说结果，不说过程。** 详见 MAINTENANCE **第九节**。

```
✓ 改了什么、为什么应该这样
✗ 怎么发现的、先试了什么、花了多久、哪个助手之前经手
```

**同样适用于 README 和任何对外文档。**

---

## 六、还没做的

| | 是什么 |
|---|---|
| `bootstrap/boot.sh` | 五步已写好，但**没在干净机器上真跑过** |
| MAINTENANCE 第六节 | 升级流程演练过（`/tmp/dsh-rehearsal`），实跑过两次（rc.1 → rc.2） |
| 上游 20 个 PR | 全 open，一个未合 —— 所以 `local-patches/` 仍必需 |
| `dsh-wsl-kit.mirror` | 同步正常，若不再需要可删 |

## 2026-10-09 · 集合包（`package.json`）

kit 里加了一个 `package.json`，把同样那 31 个插件描述成一个集合包
（`dsh.bundle.patch` → `cordis.patch.yml`）。

**它现在装不起来**，实测：

```
pnpm add github:173787247/dsh-wsl-kit
  → ERR_PNPM_EXOTIC_SUBDEP: Exotic dependency "dsh-wsl-tray-launcher"
    (resolved via git-repository) is not allowed in subdependencies
    when blockExoticSubdeps is enabled
```

pnpm 禁止 git 解析的依赖出现在另一个 git 解析的包里 ⇒ `github:` 集合包不能依赖 `github:` 插件。
**只有插件上了 npm、依赖变成普通版本范围，这个包才成立。**

⇒ 在那之前 `install.sh` 仍是唯一入口；两个 README 里都写了这一段，别删。

另外两件同一晚确定的事：

- **awesome 明确不收录 kit**（见 `docs/AWESOME_QUEUE.zh.md:6`）。规则第 7 条是"纯聚合包不单独收录"；
  kit 因为 patch 里每条 insert 都带 config（合成配置）落在例外里，但那边已经表过态，不必再试。
- **插件包名与仓名可以不同，但有四处必须一致**：`<repo>/package.json` 的 `name`、
  `<repo>/cordis.patch.yml` 的 `name:`、profile 的 `dependencies` 键、profile 的 `dsh.profile.bundles`。
  漏掉任何一处，表现是"插件静默消失"，不报错。`cordis.patch.yml` 与 profile 里的 `id:` 不要改 ——
  它是配置覆盖的引用点。

### 改名后要同步的地方（实测清单）

包名与仓名可以不同，但**引用包名的地方**必须跟着改。区分靠"它去哪找东西"：

| 去哪找 | 用什么名字 | 例 |
|---|---|---|
| profile 的 `node_modules/<name>` | **包名** | `scripts/check-plugin-versions.sh` 的 `FLOOR` 键与 `TRACKED` 列表 |
| `~/src/<name>`（同级检出） | **仓名** | `scripts/smoke-verticals.sh` 的 `need_dir` 与 `load` |
| `github.com/173787247/<name>` | **仓名** | 所有 README 链接、`docs/awesome-queue/*.yml` |
| `cordis.patch.yml` 的 `id:` | 不改 | 它是配置覆盖的引用点 |
| `cordis.patch.yml` 的 `name:` | **包名** | Cordis 解析 `node_modules` 的键 |

2026-10-09 改过名的三个：`dsh-wsl-tray→dsh-wsl-tray-launcher`、`dsh-wsl-expose→dsh-wsl-portproxy`、
`dsh-wsl-workspace→dsh-wsl-workspace-check`。当时漏了 `check-plugin-versions.sh`，那个检查器
因此报 MISSING 却看不出原因 —— **改完名要跑一次 `scripts/check-plugin-versions.sh`**。


---

## TODO（2026-10-09 晚整理，按阻塞关系排）

### ① npm 令牌 —— 后面几项的总闸门

没有它，下面 ②③ 都做不了。它挡的不是"下载量好看"，是**集合包本身能不能成立**。

### ② 集合包：把依赖从 `github:` 换成版本号

`package.json` 已经写好（31 个依赖 + `dsh.bundle.patch` → `cordis.patch.yml`），
但它现在**装不起来**：

```
pnpm add github:173787247/dsh-wsl-kit
  → ERR_PNPM_EXOTIC_SUBDEP: Exotic dependency … is not allowed in subdependencies
    when blockExoticSubdeps is enabled
```

pnpm 不允许 git 解析的依赖出现在另一个 git 解析的包里。**插件上了 npm 之后，依赖改成
`"dsh-wsl-env": "^0.3.0"` 这种版本范围，这个包就成立了。** 在那之前两个 README 都指向
`install.sh`，别删那一段。

### ③ 七个插件在仓里，但不在 kit 的正文与集合包里

`dsh-wsl-defender` · `dsh-wsl-eventlog` · `dsh-wsl-perf` · `dsh-wsl-power` ·
`dsh-wsl-registry` · `dsh-wsl-service`（这六个是 Windows 只读诊断）· `dsh-wsl-revive`

它们已经画进 README 的图里，但**不在版本表里，也不在 `package.json` 的依赖里** ——
所以既不在 `install.sh` 的套件里，也不会进集合包。要收进来就补两处。

### ④ 大 kit / 跨平台索引 —— 先别做

"一个更大的包同时依赖 wsl-kit + mac-kit + …" 会撞和 ② 同一堵墙（集合包嵌集合包）。
真要做，形状应该是**一份索引文档**（哪个平台、哪些插件、怎么装），不依赖任何东西 ——
那样今天就能存在。kit 的 README 里「kit 之外怎么长」那一节是它的雏形。

### ⑤ Mac / HarmonyOS —— 机制已经在，缺的是各平台一份实现

不用动架构：`dsh-device-bridge` 是通用 **Companion 协议**客户端
（`GET /v1/health` + `POST /v1/invoke`），`dsh-mac-companion` 就是 Mac 那一份实现。
接入一个新平台 = 在那边实现这两个端点，然后在 kit 的「远程桥接」分类里加一行。
`dsh-wsl-*` 那 68 个是 WSL 侧的实现，不需要改。

---

## 2026-10-16 · 升级到 `0.2.1-alpha.5` 之后，还剩三件

判据都实测过。**没做的原因写在每一条里** —— 不写成"待办"了事。

### ① ~~`dsh-wsl-tray` 需要改~~ => **实测：不需要**（2026-10-17 修正）

**先前写在这里的判断是错的。** 把这段留下而不是删掉，是因为它说明了一件事：
**先查链路，再改代码。**

```
模板 lib/tray.js:133  const bashRestart =
    `if [ -f '<kit>/scripts/revive-dsh.sh' ]; then bash '<kit>/scripts/revive-dsh.sh';
     else bash '<kit>/scripts/restart-dsh-web.sh'; fi`
  而它执行的唯一动作，就是跑这个 bashRestart

kit 的 revive-dsh.sh:235-252  *** 已经在服务就别再起第二份
    if dsh_http_up "$_c" && dsh_http_up "$_r"; then
      say "  OK 已经在服务 => 不再起第二份"
```

=> **链路成立**：按钮 -> `revive-dsh.sh` -> 守卫 => dsh 活着时点按钮**不会起第二份**
=> **模板不需要改。**

* 而当时手工改过的 `~/.dsh/tray/start-dsh-web.ps1`（先探 3080、优先 `systemctl start`）
是**多余且更差**的：它绕过了 `revive-dsh.sh` 的修复能力。下次 `install_scripts`
重新生成那个文件时会把它换回模板版 —— **那是好事，不用拦。**

* **教训（值得单列）**：改一个**生成出来的文件**之前，先问"生成它的模板调用了什么"。
这里如果先看 `ps1Body()`，就会知道守卫该加、也只需加在 `revive-dsh.sh` 里 ——
而那时确实也加了，只是没意识到：那样一来，手工改的那个文件就多余了。

### ② 4b 失败时的**自动回退** —— 现在只报不退

提交 `6315d19` 让它能**发现**问题（逐个比对"钉的版本"与"装的版本"）并报
「这次升级不算完成」+ 修法，但**不会自己退回去**。

缺的是：恢复 `$LIVE` 与 profile 的 `package.json`，再按旧版本把插件装回去。

★ **可以安全验**：假 prefix + 假 kit，把"插件没跟上"那条路逼出来 —— 不必碰正在跑的那个。
（同一晚验"退出兜底"用的就是这个办法：`--dry` + 假端口 + 假 `DSH_UPGRADE_DETACHED`。）

### ③ "每隔几分钟不应答一次" —— 要有判据才查，别凭形状下结论

看门狗在探测到端口不通时会记一行（`~/.dsh/logs/dsh-web-watchdog.log`），
但它**只记了端口状态**，没记那一刻 dsh 在干什么。

⇒ **该有的判据**：看到不通报时，同时抓 dsh 进程的现场
（最后的输出 / 是否卡在某一处 / 文件描述符 / 那个时刻前后它在处理什么）。

★ 有一个**形状相同但【没有证据】**的联想：那个 loader 缺陷的后果是
「异常逃逸成 unhandled rejection」，而观察到的现象是"不应答"。
**形状相同不等于因果** —— 抓不到现场之前，它是线索，不是结论。
