# DangoMusic 一起听歌 · 两个改版

给 [DangoMusic](https://github.com/Sorihiko/DangoMusic) 1.8.0（Minecraft 26.3 / Fabric）的「一起听歌」补上
**房间列表**，并按联机方式分成两个发行包：

| 版本 | 适用场景 | 包内文件 | 服务端要不要装东西 |
|---|---|---|---|
| **服务器连接版** | 自己开专用服（本机 / 云服务器 / 面板服） | 客户端 mod + 服务端 mod | 要 |
| **局域网连接版** | 房主在单人存档里「对局域网开放」，朋友直连房主的世界 | 只有客户端 mod | 不用 |

两个包里的客户端 mod 是**同一个文件**，区别只在服务端 mod。

下载：[Releases](../../releases)

---

## 一、原版的问题

DangoMusic 1.8.0 的 `fabric.mod.json` 是 `"environment": "client"`、只有 `client` 入口：

- 专用服务器上 Fabric 根本不加载它，`dangomusic:party` 通道不存在，客户端只能退回 Firebase
  （Firebase 登录走 `identitytoolkit.googleapis.com`，国内直连超时）；
- 即使走服务器这条路，原版界面**只能输房间码**，没有「看现在有哪些房间」的入口。

## 二、这两个版本改了什么

**客户端（两个版本共用）**

1. 新增 `RoomSummary` / `RoomBrowser`：线路支持列房间时提供 `listRooms()`；
2. `ServerTransport` 实现它（走 `list` op，3 秒超时，失败返回空表）；
3. 「一起听歌」页在**经服务器同步**时，把「输入房间码」换成最多 4 行房间卡片
   （房主名 · 人数 · 正在放的歌），点行或点「加入」直接进；后台每 3 秒刷新，
   渲染线程不做网络请求；
4. 集成服务端（局域网房主的游戏）也实现 `list`，所以**局域网版不需要服务端 mod**；
5. 中文文案补齐。

**服务端 mod（只有服务器连接版需要）**

`dango-party-server` 1.1.0：实现 `dangomusic:party` 整条协议（hello / time / get / put / putIf /
patch / delete / listen / unlisten / **list**），房间数据只在内存，不经过 Firebase、不用代理、不用开端口。

## 三、安装

### 服务器连接版

管理员（服务器）：

1. 把 `mods/dango-party-server-1.1.0.jar` 放进服务器 `mods/`（和 `fabric-api-*.jar` 同级）；
2. 重启；日志应出现
   `[dango-party] Listen Together relay ready on channel dangomusic:party (protocol 1)`。

每个玩家：

1. 删掉原来的 DangoMusic jar，换成 `mods/DangoMusic-1.8.0+26.3-fabric.jar`
   （**不要两个同时放**，否则 Fabric 会报重复 mod id）；
2. 进服 → 按 `M` → 一起听歌。

### 局域网连接版

每个玩家（包括房主）：

1. 删掉原来的 DangoMusic jar，换成 `mods/DangoMusic-1.8.0+26.3-fabric.jar`；
2. 房主打开存档 → 对局域网开放 → 朋友多人游戏连进来 → 按 `M` → 一起听歌。

## 四、怎么确认它在工作

服务器连接版（服务端日志）：

```
[dango-party] <uuid> channel dangomusic:party: known by client   ← 通道协商成功
[dango-party] handshake from <uuid> (protocol 1)                 ← 客户端已改走服务器，不再用 Firebase
```

局域网版没有服务端日志，直接看界面：`一起听歌` 页出现「这台服务器上的房间」列表即为生效；
看不到列表就说明没走服务器线路（检查双方是否都是本包的客户端）。

## 五、已知限制

- **Firebase 分支仍然只能用房间码**：它的数据库规则不允许列房间（这是上游的设计）；
- 房间数据只在内存，**重启服务器 / 房主退出存档就清空**；
- 协议号固定 1，与上游 1.8.0 一致；上游若升级改协议，需要同步；
- 列表最多显示 4 行、服务端最多返回 24 条；房主 90 秒没心跳的房间不显示。

## 六、源码与构建

### 服务端 mod（`server-mod/`）

自包含的 Fabric 服务端 mod。MC 26.1 起不再混淆，所以不需要 Loom / 映射表 / 重映射：

```powershell
powershell -File server-mod/build.ps1           # 需要 Java 25；产出 build/libs/dango-party-server-1.1.0.jar
```

协议自测（不需要 Minecraft）：`src/test/java/.../ProtocolSelfTest.java`，39 项。

### 客户端（`client-patch/room-list.patch`）

基于上游 1.8.0 的改动补丁；完整可构建源码在上游 fork 的分支：
<https://github.com/AngelicaeTao/DangoMusic/tree/feat/room-list>（GPL-3.0，可与上游逐行 diff）。

改动过的 5 个文件也原样放在 `client-changes/`（`PartyTransport.kt`、`ServerTransport.kt`、`PartyServer.kt`、
`PartyPage.kt`、`zh_cn.tsv`）并附一份 `room-list.patch`：即使 fork 分支失效，也能对着上游 1.8.0 直接还原出
发行包里那个客户端 jar 的源码。

```powershell
git clone https://github.com/Sorihiko/DangoMusic.git
cd DangoMusic && git checkout 1.8.0  # 或对应 tag
git apply <本仓库>/client-patch/room-list.patch
cd modern26 && .\gradlew.bat :26.3-fabric:build    # 需要 Java 25
# 产物：modern26/versions/26.3-fabric/build/libs/DangoMusic-1.8.0+26.3-fabric.jar
```

## 七、验证情况

| 项 | 结果 |
|---|---|
| 服务端协议自测 | 39 / 39 通过（含 `list` 内容、幽灵房过滤、上限、权限、推送、清理） |
| 服务端实机 | 专用服 26.3 + Loader 0.20.1：模组加载、通道注册、两个客户端 `known by client` 与 `handshake from` 均已确认 |
| 客户端构建 | `:26.3-fabric:build` 通过（Java 25 / Gradle 9.7.1 / Loom 1.18-SNAPSHOT） |
| 房间列表界面 | **未做目视验证**（自绘 UI，只能编译期检查）；若布局需要微调请提 issue |

## 八、许可

- 服务端 mod、本仓库：GPL-3.0（与上游一致，方便互相引用）；
- 客户端改动是对 DangoMusic（GPL-3.0）的派生，源码见 fork 分支；
- 上游项目与素材版权归其作者所有。
