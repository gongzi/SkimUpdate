<div align="center">

<img src="docs/images/logo.svg" width="76" height="76" alt="Skim Logo" />

# Skim

**撇去浮沫，只留精华 · 极简原生 Android 多源阅读器**

支持 V2EX、IT之家、少数派、爱范儿与自定义 RSS 2.0 / Atom 1.0，1.9 MB 轻量安装包、零广告、左手拇指单手交互与 120Hz 原生丝滑体验。

[![Release](https://img.shields.io/github/v/release/gongzi/Skim?style=flat-square&color=1f6feb&label=Release)](https://github.com/gongzi/Skim/releases)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/gongzi/Skim/releases)
[![APK Size](https://img.shields.io/badge/APK-1.9%20MB-18191B?style=flat-square)](https://github.com/gongzi/Skim/releases)


[界面预览](#界面预览) · [核心特性](#核心特性) · [安装与更新](#安装与更新) · [私有反代配置](#私有反代配置) 

</div>

---

## 界面预览

<table>
  <tr>
    <th width="50%">左手四段式抽屉（浅色）</th>
    <th width="50%">左手四段式抽屉（深色）</th>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/screenshots/drawer-light.jpg" width="240" alt="左手抽屉浅色" />
      <br />
      <sub>高频信息源固定在左手拇指自然落点，顶部留白，一键直达提醒、签到与节点。</sub>
    </td>
    <td align="center">
      <img src="docs/screenshots/drawer-dark.jpg" width="240" alt="左手抽屉深色" />
      <br />
      <sub>跟随系统或一键切换夜间纯黑高对比界面，夜间阅读柔和不刺眼。</sub>
    </td>
  </tr>
  <tr>
    <th>智能楼中楼 & 对话树（浅色）</th>
    <th>智能楼中楼 & 对话树（深色）</th>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/screenshots/thread-light.jpg" width="240" alt="楼中楼浅色" />
      <br />
      <sub>自动将 V2EX 平铺楼层归拢为清晰对话树，支持「楼中楼 / 原楼层」一键切换。</sub>
    </td>
    <td align="center">
      <img src="docs/screenshots/thread-dark.jpg" width="240" alt="楼中楼深色" />
      <br />
      <sub>点击图片进入纯黑真全屏画廊（无系统灰边），支持双指缩放与原图保存。</sub>
    </td>
  </tr>
  <tr>
    <th>分来源离线缓存中心</th>
    <th>SAF 自动备份 & AES-256 加密</th>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/screenshots/offline-light.jpg" width="240" alt="离线缓存" />
      <br />
      <sub>按来源勾选并指定 10 / 20 / 30 / 50 / 全部条数，一次落盘正文、评论与配图。</sub>
    </td>
    <td align="center">
      <img src="docs/screenshots/backup-dark.jpg" width="240" alt="加密备份与恢复" />
      <br />
      <sub>授权本地目录静默备份，登录态与私有反代密钥经 PBKDF2 + AES-256-GCM 加密。</sub>
    </td>
  </tr>
</table>

---

## 核心特性

- **极简设计语言**：灵感源自 Gemini / ChatGPT 移动端，无开屏广告、无推广卡片、无后台常驻进程。
- **多源聚合与自定义 RSS**：内置 **V2EX**、**IT之家（含热评）**、**少数派（完整正文与头图）**、**爱范儿**，支持任意 RSS 2.0 / Atom 1.0 订阅源，并在系统设置中置顶最常用的 4 个源到抽屉拇指区。
- **V2EX 深度适配**：同时支持个人访问令牌（PAT）与 WebView Cookie 登录，自动每日签到、提醒通知、节点导航、回复与感谢，以及智能楼中楼树状归拢。
- **分来源离线缓存**：登机或无网前一键缓存指定来源的正文、评论与图片；针对 V2EX 内置配额熔断保护。
- **零服务端隐私安全**：全部数据存于本地；支持 Storage Access Framework (SAF) 定时自动备份与口令派生的 **AES-256-GCM** 凭证加密导出。
- **极致体积与流畅度**：Release + R8 全量代码混淆与资源压缩 + ART Baseline Profile 预编译，安装包仅 **1.9 MB**。

---

## 安装与更新

### 方式一：直接下载安装包

前往 [GitHub Releases](https://github.com/gongzi/SkimUpdate/releases) 下载最新版本的 `.apk` 安装包（支持 Android 8.0 及以上系统）。

### 方式二：应用内自动检测更新

> [!IMPORTANT]
> **首次配置提示**：为保持源码开源干净，客户端默认不硬编码个人仓库。请在安装后进入 **设置 → 关于与检查更新**，填入 `gongzi/Skim` 并点击 **保存并检查更新**，即可在后续直接检测并一键覆盖安装新版本。

> [!TIP]
> **覆盖升级签名说明**：如使用个人签名证书发布 Release，请确保每次构建使用同一套 `.jks` 密钥库文件（如 `skim-release.jks`），避免系统提示签名冲突。

---

## 私有反代配置（可选）

Skim 默认直连各站点官网；如需在无本地代理环境下免梯访问 V2EX，可部署一个极简 Cloudflare Worker 并在 **设置 → 管理账号 → V2EX** 填入自定义反代域名与密钥：

```js
export default {
  async fetch(request) {
    const key = request.headers.get("X-Sift-Key");
    if (key !== "YOUR_PRIVATE_KEY") {
      return new Response("Forbidden", { status: 403 });
    }
    const target = new URL(request.url);
    target.hostname = "www.v2ex.com";
    const headers = new Headers(request.headers);
    headers.set("Host", "www.v2ex.com");
    return fetch(target.toString(), {
      method: request.method,
      headers,
      redirect: "manual",
      body: ["GET", "HEAD"].includes(request.method) ? undefined : request.body
    });
  }
};
```

> [!NOTE]
> 请将脚本中的 `YOUR_PRIVATE_KEY` 替换为你自己的随机密钥，并在应用内填入完全一致的 `X-Sift-Key`（注意粘贴时不要包含多余换行符）。

---

