# 环境安装

## 安装 `go`、`nodejs`、 `nsis` 和 `pnpm`

官网下载 installer，或用包管理器

- Windows 用 `scoop` 或 `chocolatey`
- MacOS： 用 `brew`
- Linux: 用 `apt` `yum` 等

以下是在 `Windows/Powershell` 安装环境的示例：

```bash
# 安装 scoop
Set-ExecutionPolicy RemoteSigned -scope CurrentUser
Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://get.scoop.sh')

# 设置代理 7890 是clash端口
scoop config proxy 126.0.0.1:7890

# 安装环境
scoop bucket add extras
scoop install go nodejs nsis

# 安装pnpm并配置淘宝镜像源
npm install -g pnpm
pnpm config set registry "http://registry.npm.taobao.org"
```

## go 配置

`CMD` 中添加 `GOPATH/bin` 目录到环境变量后重启终端，默认 GOPATH 在 `C:\Users\用户名\go`

```bash
set path=%path%;路径
```

设置 `go` 代理

```bash
go env -w GOPROXY=https://goproxy.cn,direct
```

## wails 配置

安装 `wails` 命令行工具

```bash
go install github.com/wailsapp/wails/v2/cmd/wails@latest

# 测试wails-cli是否可用，可能要重启
wails doctor
```
