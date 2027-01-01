<h1 align="center">天枢 · Aether</h1>

<p align="center">
  在 3D 地球上选一个地区，看清连接慢在哪一步。<br>
  <em>Pick a region on the globe and see where your connection takes time.</em>
</p>

<p align="center">
  <kbd>v0.2.0-beta.1</kbd>　<kbd>Android 9+</kbd>　<kbd>2.09 MiB</kbd>
</p>

<h3 align="center"><a href="https://github.com/lmcrtrliam-cpu/Aether-Android/releases/download/v0.2.0-beta.1/Aether-0.2.0.apk">下载 Android 安装包 · Download APK</a></h3>

<p align="center">
  <a href="https://github.com/lmcrtrliam-cpu/Aether-Android/releases/tag/v0.2.0-beta.1">版本说明</a>　·　<a href="https://github.com/lmcrtrliam-cpu/Aether-Android/issues/new">反馈问题</a>　·　<a href="#english">English</a>
</p>

<p align="center">
  <img src="./aether.png" width="680" alt="天枢的卫星、昼夜和浅色地球效果，以及 Android 首页和图层设置">
  <br><sub>上排为地球渲染效果，下排为 Android 模拟器离线截图。</sub>
</p>

## 同一个网站，换成移动网络会更快吗？

在同一台手机、同一个地点，用两种网络分别测试同一个目标。

1. **选目标。** 在「全球节点」选择一个地区，连上 Wi-Fi，运行「稳定性检测」。保持应用在前台，等 12 次请求完成。
2. **换网络。** 保存第一份报告，切换到移动网络，对同一目标再测一次。
3. **看差异。** 先比较有几次收到响应，再比较 TCP 建连耗时和抖动。展开报告，分别查看 DNS 解析、TCP 建连、TLS 握手和 HTTP 首字节耗时。

例如，某次测试显示 40 ms，另一次显示 90 ms，说明第一次平均建连少用了 50 ms。要比较下载一个文件需要多久，请用「网络测速」。

## 主要功能

| 想了解什么 | 在天枢中查看 |
| --- | --- |
| 哪个地区建连更快？ | 旋转、缩放地球，比较 13 个区域的检测结果。 |
| 为什么偶尔卡顿？ | 查看 12 次采样的曲线和分段耗时，找出波动较大的环节。 |
| 下载和上传有多快？ | 切换单路或三路测速，查看 Mbps、KB/s 和 MB/s。 |
| 网页能否响应？ | 检测普通网站和 6 个 AI 服务的公开主页。 |
| 最近几天有变化吗？ | 用「网络时光机」回看本机记录，导出 PDF、PNG 或 JSON 报告。 |

<details>
<summary><strong>安装、更新与文件校验</strong></summary>

需要 Android 9 或更新版本，以及 OpenGL ES 3.0。也可以在[发行页](https://github.com/lmcrtrliam-cpu/Aether-Android/releases/tag/v0.2.0-beta.1)展开 **Assets**，选择 **Aether-0.2.0.apk**。GitHub 自动生成的两个 Source code 压缩包不能用来安装应用。

这是免费公开测试版，应用源码暂未公开。本版使用测试签名。若后续版本更换签名，可能无法直接覆盖安装。更新前请导出重要报告。

APK 文件的 SHA-256

```text
9eda1568fedbfccb6f7c61bd3c78c3b7a0b9ec703cde534e84bfdcae678f7420
```

</details>

<details>
<summary><strong>检测范围与隐私</strong></summary>

- 13 个区域使用 AWS S3 的区域 HTTPS 端点。地图用近似位置表示区域，连线不代表实际路由。
- 延迟取有效样本的平均 TCP 建连时间。HTTP 错误响应也可能计为收到响应。成功率不能直接换算成丢包率，网页有响应也无法证明账号可以登录。
- 检测由手机向选定的服务发起，对方可以看到出口 IP。测速会消耗流量，使用移动网络时请留意套餐余量。
- 卫星底图来自 [NASA Earth Observatory 的 Blue Marble 影像](https://science.nasa.gov/earth/earth-observatory/blue-marble-next-generation/base-topography/)，由 Reto Stöckli 制作。昼夜光照为近似计算。

</details>

## 更新记录

**[0.2.0 公开测试版](https://github.com/lmcrtrliam-cpu/Aether-Android/releases/tag/v0.2.0-beta.1)** · 支持多种地球图层、分段诊断、稳定性检测、历史回放和报告导出。

遇到问题？请在 [Issues](https://github.com/lmcrtrliam-cpu/Aether-Android/issues/new) 留下手机型号、Android 版本、操作步骤和实际结果。分享截图前请遮住 IP 地址、网络名称及个人信息。

## English

Aether is a free Android network diagnostic app. Compare 13 regional endpoints on an interactive globe, inspect DNS, TCP, TLS and HTTP timings, and export reports as PDF, PNG or JSON. For a fair comparison, run the 12-request stability test twice on the same device and target, once over Wi-Fi and once over mobile data.

[Download APK](https://github.com/lmcrtrliam-cpu/Aether-Android/releases/download/v0.2.0-beta.1/Aether-0.2.0.apk) · [Release notes](https://github.com/lmcrtrliam-cpu/Aether-Android/releases/tag/v0.2.0-beta.1) · [Report an issue](https://github.com/lmcrtrliam-cpu/Aether-Android/issues/new)

Android 9+ and OpenGL ES 3.0 are required. This beta uses a test signing certificate. The app source code is not public. Network tests use data and reveal your outgoing IP to the selected services.
