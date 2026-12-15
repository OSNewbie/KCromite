# KCromite

基于 Cromite 项目关系维护的中文本地化版本。目前发布的汉化包仅面向 Android，并以 Kromite Android 安装包为基础进行资源修改。

<p align="center">
  <img src="https://github.com/OSNewbie.png?size=80" width="80" height="80" alt="OSNewbie 的 GitHub 头像">
  <br><strong>OSNewbie</strong> · Android 版第三方汉化维护者
</p>

## 第三方维护与版本说明

KCromite Android 汉化版由个人使用 MT 管理器制作，属于第三方维护版本，并非 Kromite 官方发布。维护者 OSNewbie 仅负责 Android 版中文界面汉化与二次分发。

目前只修改系统及语言资源文件 `resources.arsc`，不修改浏览器内核。安装包使用个人密钥按 APK 签名方案 v1–v3 重新签名，并通过 MT 管理器 APK 共存功能改为独立包名，可与官方版并存，无需卸载官方版。后续发布时会提供 SHA-256 校验值，供下载后核对文件完整性。

目前不提供 PC 版汉化。PC 版尚未找到合适的图形化汉化工具和可行流程；相关问题已询问上游作者，目前还没有收到可供参考的回复。

## 项目关系

```text
Chromium
└─ Bromite（csagan5）
   └─ Cromite（uazo）
      ├─ Kromite（askanen，独立社区分支）
      └─ KCromite（OSNewbie，Android 版第三方中文维护）
```

**关系说明：**KCromite 的 GitHub 仓库直接 fork 自 `uazo/cromite`。Kromite 也基于 Cromite，但它与 KCromite 是两条独立的社区分支，并非 KCromite 仓库的直接上游。当前汉化 APK 则是以已安装的 Kromite Android 版为基础进行资源修改。

## 开源许可证

KCromite 仓库标注为 GNU General Public License v3.0（GPL-3.0）。分发修改版本时，请保留上游版权和许可证文件，并按许可证要求提供对应源码；具体文件或补丁若有单独许可声明，以原声明为准。

## 致谢

感谢 Chromium、Bromite、Cromite、Kromite 以及所有开源社区贡献者。

## 项目信息

- 项目名称：KCromite
- 项目地址：[https://github.com/OSNewbie/KCromite](https://github.com/OSNewbie/KCromite)
- 当前版本：请查看 [Releases](https://github.com/OSNewbie/KCromite/releases)，每次发布说明中注明对应的 Kromite/Chromium 版本
- 许可证：GPL-3.0

## 项目来源与维护支持

| 项目 | 维护者 | 提供的基础或支持 |
| --- | --- | --- |
| [Chromium](https://www.chromium.org/) | Chromium 项目社区 | 提供浏览器核心内核和 Web 标准支持。 |
| [Bromite](https://github.com/bromite/bromite) | csagan5 | Cromite 的早期上游项目，为其提供历史技术来源；不是 KCromite 的直接上游。 |
| [Cromite](https://github.com/uazo/cromite) | ![uazo](https://github.com/uazo.png?size=64) [uazo](https://github.com/uazo) | KCromite GitHub 仓库直接 fork 的基础项目，提供主要浏览器代码、隐私保护和安全优化。 |
| [Kromite](https://github.com/askanen/kromite) | ![askanen](https://github.com/askanen.png?size=64) [askanen](https://github.com/askanen) | 基于 Cromite 的独立社区分支；当前 Android 汉化包以其 Android 安装包为基础。 |
| [KCromite Android 汉化版](https://github.com/OSNewbie/KCromite) | ![OSNewbie](https://github.com/OSNewbie.png?size=64) [OSNewbie](https://github.com/OSNewbie) | 第三方维护者；仅负责 Android 版中文界面汉化与二次分发，不负责 PC 版汉化。 |
