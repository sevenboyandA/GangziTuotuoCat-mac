# GangziTuotuoCat-mac · 刚子与妥妥

GTCat 双猫协同桌面宠物，macOS 二进制发行版 **v0.3.21**。

## 下载与使用

在本仓库的 [Releases](../../releases) 下载 `GTCat-macOS-v0.3.21.zip`，完整解压后打开 `GTCat.app`。也可以下载仓库中同名 ZIP。原始 ZIP 保持不变，以保留应用签名、执行权限和 Applications 符号链接。

根据二进制检查，本包仅包含 **Apple Silicon（arm64）** 程序，最低系统版本为 **macOS 11.0**。不支持 Intel Mac。包内 Info.plist 声明的 10.15 与二进制要求不一致，应以二进制要求为准。

全局键鼠响应涉及系统输入监控权限，使用方式参见压缩包内说明。

## 发布与验证状态

本仓库目前提供已有二进制发行包，不包含源代码。此次公开发布不代表完整功能验收通过。

- ZIP CRC 校验通过，49 张 PNG 均通过文件校验。
- `codesign --verify --deep --strict` 校验通过；签名为 ad hoc，没有开发者 TeamIdentifier。该检查不代表开发者身份认证或 Apple 公证通过。
- Gatekeeper 检查在测试环境中返回签名子系统内部错误，未能确认接受状态。
- 在受限 macOS 测试环境中尝试启动，进程以 SIGABRT 退出，原因尚未确定；图形界面、输入监控、交互和安装流程未完成验收。
- 包内安装脚本会先删除 `/Applications/GTCat.app`，再复制新版本；复制失败时可能失去旧安装。该脚本还会移除 quarantine 属性。本次审核未执行该脚本。已有安装请先备份，安装流程仍待改进和测试。
- 输入隐私、联网与更新行为尚未通过源码审计或动态测试独立验证。

## 完整性

原始 ZIP 的 SHA-256：

```text
6d13db9d031e43c79361a37879a3a11fadee9b65232f2629392e4c9745394770
```

可运行以下命令核对：

```sh
shasum -a 256 GTCat-macOS-v0.3.21.zip
```

## 许可说明

macOS 原始包中未找到独立 LICENSE 文件。本仓库未另行赋予该二进制或素材新的许可；具体授权范围以权利人的授权为准。
