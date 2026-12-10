# 云 CLI 安装引导

## 使用 Broker 准备云 CLI

确认所选 Broker 的顶层帮助列出 `install-cloud-cli`。按用户意图选择 `aliyun-cli`、`aws-cli` 或 `tencentcloud-cli`。安装命令用空格分隔工具名，`onboard --target` 用逗号分隔配置目标。

1. 子命令帮助列出 `--check` 时，先运行 `<bin> install-cloud-cli --check aliyun-cli aws-cli`（只列本轮选中的工具）。Broker 运行本机程序的版本或帮助命令，不下载或安装工具，也不写凭证配置。Broker 和被探测的程序可能生成本地诊断日志或目录。逐项记录 `Reusing` 输出中的工具、版本和绝对路径，包括 PATH 之外的托管副本，即使其中一项失败导致命令退出非零。`no local executable found` 表示该工具缺失；提示 `--upgrade` 表示已有副本不兼容或不可运行。兼容工具直接复用。
2. 对缺失工具在用户授权后调用 `<bin> install-cloud-cli <工具>`。如果已有副本不兼容或无法运行，说明原因并单独确认，只对已批准的工具执行 `<bin> install-cloud-cli --upgrade <工具>`。初次安装授权仅涵盖缺失的工具。Windows 安装或升级 AWS CLI 前，说明官方当前用户 MSI 会把 AWS CLI 安装目录加入用户 PATH，将此影响一并纳入本次确认。
3. 记录 `Installed` 或 `Reusing` 输出中的工具、版本和绝对路径。失败项按实际原因及厂商安装指南处理，修复后可在原授权范围内仅重试失败工具。验证凭证、切换默认身份或给用户示例时，使用已验证路径防止命中 PATH 上的旧版。可向用户说明如何将正确目录加入 PATH。

旧版 Broker 缺少 `--check` 时，用已记录的绝对路径或 PATH 上的实际程序运行版本命令。阿里云 CLI 需运行 `aliyun version`，并在 `aliyun configure --help` 中确认 v3 支持 External 模式。AWS 用 `aws --version` 确认 v2，腾讯云用 `tccli --version` 确认 v3 或更新版本。未找到可用工具时按上面的授权流程处理；普通 `install-cloud-cli` 可能下载并安装工具，不能作为仅检查本机版本的命令使用。

旧版 Broker 缺少安装子命令，或当前平台需要手动安装时，按以下厂商指引提示用户。用户可先继续生成配置。手动装好后验证实际路径，再执行相应的云 CLI 验证。

## aliyun-cli

根据操作系统自动选择安装方式：

**macOS**：
```shell
# 方式一：Homebrew（推荐，若已装 brew）
brew install aliyun-cli

# 方式二：官方脚本
/bin/bash -c "$(curl -fsSL https://aliyuncli.alicdn.com/install.sh)"
```

**Linux**：
```shell
# AMD64 示例，ARM64 将 amd64 改为 arm64
curl https://aliyuncli.alicdn.com/aliyun-cli-linux-latest-amd64.tgz -o aliyun-cli.tgz
tar xzvf aliyun-cli.tgz && sudo mv ./aliyun /usr/local/bin/
```

**Windows**：执行本 skill 自带的安装脚本（需将 `<skill-path>` 替换为本 skill 的实际绝对路径）；下载可能较慢，运行该命令时，将工具超时设为其允许的最长时长，避免下载中途终止。
```powershell
powershell -ExecutionPolicy Bypass -File <skill-path>/scripts/Install-AliYunCLI-Windows.ps1
```

**验证**：`aliyun version`（成功输出版本号即安装完成）。PATH 仅对新开终端生效，当前会话用完整路径：`& "$env:LOCALAPPDATA\AliyunCLI\aliyun.exe" version`。
> 文档参考：https://help.aliyun.com/zh/cli/install-update-alibaba-cloud-cli

## aws-cli

根据操作系统自动选择安装方式：

**macOS**：
```shell
# 方式一：Homebrew（若已装 brew）
brew install awscli

# 方式二：官方 pkg
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /
```

**Linux**：
```shell
# AMD64
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install

# ARM64
curl "https://awscli.amazonaws.com/awscli-exe-linux-aarch64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install
```

**Windows**：执行本 skill 自带的安装脚本（需将 `<skill-path>` 替换为本 skill 的实际绝对路径）；下载可能较慢，运行该命令时，将工具超时设为其允许的最长时长，避免下载中途终止。
```powershell
powershell -ExecutionPolicy Bypass -File <skill-path>/scripts/Install-AWSCLI-Windows.ps1
```

**验证**：`aws --version`（成功输出版本号即安装完成）。PATH 仅对新开终端生效，当前会话用完整路径：`& "$env:LOCALAPPDATA\Programs\Amazon\AWSCLIV2\aws.exe" --version`。
> 文档参考：https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

## TCCLI

TCCLI 依赖 Python 和 pip。先检测 Python 版本（Mac/Linux: `python3 --version`；Windows: `python --version`）以及对应的 pip，未检测到 Python 或 pip 时：不默认安装，向用户报告缺失并跳过 TCCLI 安装（不阻塞其他 CLI 接入）。

**macOS**：
```shell
# 方式一：Homebrew
brew tap tencentcloud/tccli
brew install tccli

# 方式二：pip
sudo pip install tccli
```

**Linux**：
```shell
sudo pip install tccli
```

**Windows**：
```shell
pip install tccli
```

**升级（仅 pip 方式）**：从 3.0.252.3 以下版本升级时，需先卸载 tccli 与 jmespath 再重装：（Mac/Linux: `sudo pip uninstall tccli jmespath && sudo pip install tccli`；Windows: `pip uninstall tccli jmespath && pip install tccli`）。

**验证**：`tccli --version`（退出码为 0 且输出版本号即安装完成）。

> 文档参考：https://cloud.tencent.com/document/product/440/34011 （操作指南 → 安装 TCCLI）
