# PandaTv 自用测试版

这是基于 [7788dev/PandaTv](https://github.com/7788dev/PandaTv) 的个人测试 fork，不是官方发布，也不代表上游立场。

## 本仓库用途

仅用于验证 Android TV 直连爱看源（www.ikanpp.com）失败的问题：

- 内置爱看脚本补充浏览器导航所需的 `Sec-Fetch-*` 请求头
- `PublicNetwork` 在存在 IPv4 地址时只保留 IPv4，避免电视不可用的 IPv6 链路
- TV 端 JSON 请求强制使用 HTTP/1.1，排除旧 Android TLS/HTTP2 指纹差异
- `TvBoxJsRuntime` 原生请求层对 `www.ikanpp.com` 增加 `Sec-Fetch-*` 兜底

## 构建

- 工作流：`.github/workflows/tv-custom-build.yml`
- 在 Actions 里手动运行 `TV custom build`，产物为未签名 release APK

## 上游

功能、文档和问题反馈请以原仓库为准：
https://github.com/7788dev/PandaTv

当前已向上游反馈的 issue：
https://github.com/7788dev/PandaTv/issues/80

## 许可

沿用原仓库许可证。
