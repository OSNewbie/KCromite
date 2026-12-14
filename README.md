# KCromite

基于 Cromite 的中文本地化版本。

KCromite 使用 Chromium 内核，并以 Cromite 作为直接基础项目，在保留上游功能的基础上，进行简体中文汉化和本地化维护。


## 技术来源

感谢以下开源项目提供技术基础：

- [Chromium](https://www.chromium.org/) —— 提供浏览器核心内核和 Web 标准支持
- [Bromite](https://github.com/bromite/bromite) —— Cromite 的早期上游项目
- [Cromite](https://github.com/uazo/cromite) —— KCromite 直接 fork 的主要基础项目
- [Kromite](https://github.com/askanen/kromite) —— 基于 Cromite 的独立社区分支，作为社区参考


## 项目关系

```text
Chromium
└─ Bromite（csagan5）
   └─ Cromite（uazo）
      ├─ Kromite（askanen，独立社区分支）
      └─ KCromite（OSNewbie，简体中文本地化分支）
```

**关系说明：**KCromite 在 GitHub 上直接 fork 自 `uazo/cromite`。Kromite 也基于 Cromite，但它与 KCromite 是两条独立的社区分支，并非 KCromite 的直接上游。


## 项目贡献关系

<table>
<tr>
<td width="120" align="center">
  <a href="https://github.com/uazo">
    <img src="https://github.com/uazo.png" width="80" height="80" alt="uazo 的 GitHub 头像">
  </a>
  <br>
  <a href="https://github.com/uazo"><b>uazo</b></a>
</td>
<td>
  <b><a href="https://github.com/uazo/cromite">Cromite</a></b>
  <br>
  上游项目开发与维护；KCromite 的直接上游
</td>
</tr>
<tr>
<td width="120" align="center">
  <a href="https://github.com/askanen">
    <img src="https://avatars.githubusercontent.com/u/270187090?v=4" width="80" height="80" alt="askanen 的 GitHub 头像">
  </a>
  <br>
  <a href="https://github.com/askanen"><b>askanen</b></a>
</td>
<td>
  <b><a href="https://github.com/askanen/kromite">Kromite</a></b>
  <br>
  独立社区分支维护
</td>
</tr>
<tr>
<td width="120" align="center">
  <a href="https://github.com/OSNewbie">
    <img src="https://avatars.githubusercontent.com/u/85106891?v=4" width="80" height="80" alt="OSNewbie 的 GitHub 头像">
  </a>
  <br>
  <a href="https://github.com/OSNewbie"><b>OSNewbie</b></a>
</td>
<td>
  <b><a href="https://github.com/OSNewbie/KCromite">KCromite</a></b>
  <br>
  项目维护、简体中文汉化与本地化
</td>
</tr>
</table>


## KCromite 主要贡献

- 简体中文翻译
- 界面本地化
- 设置内容优化
- 中文体验调整
- APK 资源整理
- 版本整理与发布


## Contributors

<table>
<tr>
<td align="center">
  <a href="https://github.com/uazo"><img src="https://github.com/uazo.png" width="64" height="64" alt="uazo"></a>
  <br><a href="https://github.com/uazo"><b>uazo</b></a>
  <br><a href="https://github.com/uazo/cromite">Cromite</a>
</td>
<td align="center">
  <a href="https://github.com/askanen"><img src="https://avatars.githubusercontent.com/u/270187090?v=4" width="64" height="64" alt="askanen"></a>
  <br><a href="https://github.com/askanen"><b>askanen</b></a>
  <br><a href="https://github.com/askanen/kromite">Kromite</a>
</td>
<td align="center">
  <a href="https://github.com/OSNewbie"><img src="https://avatars.githubusercontent.com/u/85106891?v=4" width="64" height="64" alt="OSNewbie"></a>
  <br><a href="https://github.com/OSNewbie"><b>OSNewbie</b></a>
  <br><a href="https://github.com/OSNewbie/KCromite">KCromite</a>
</td>
</tr>
</table>


## 开源许可证

KCromite 仓库标注为 GNU General Public License v3.0（GPL-3.0）。分发修改版本时，请保留上游版权和许可证文件，并按许可证要求提供对应源码；具体文件或补丁若有单独许可声明，以原声明为准。


## 致谢

感谢 Chromium、Bromite、Cromite、Kromite 以及所有开源社区贡献者。


## 项目信息

项目名称：KCromite

项目地址：[https://github.com/OSNewbie/KCromite](https://github.com/OSNewbie/KCromite)

当前版本：请查看 [Releases](https://github.com/OSNewbie/KCromite/releases)，并在每次发布说明中注明对应的 Cromite/Chromium 版本。

许可证：GPL-3.0
