# 工作站高频运维命令速查（脱敏版）

## 1. WSL2 AI 服务管理
```powershell
# 查看所有用户级 AI 服务（Copilot / AIHOT / Factory / Scrapling / MarkItDown）
wsl -d Ubuntu-24.04 -u dtdl-thermal --exec systemctl --user list-units "aiapp*"

# 重启 Copilot API 模型网关（解决偶发 401 IDE token expired）
wsl -d Ubuntu-24.04 -u dtdl-thermal --exec systemctl --user restart aiapp@copilot.service

# 当 systemctl --user 报 Failed to connect to bus 时重建用户级管理通道
wsl -d Ubuntu-24.04 -u root -- systemctl restart user-runtime-dir@1000.service user@1000.service

# 查看系统级服务（WeKnora / MinerU / Nginx / PostgreSQL）
wsl -d Ubuntu-24.04 -- systemctl list-units "weknora*" "mineru*" nginx postgresql@16-main
```

## 2. 局域网端口转发刷新（管理员 PowerShell）
```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File D:\AIapp\deployment\enable-lan.ps1 -FirewallProfile Public -RefreshOnly
```

## 3. xhs2me 日常操作
```powershell
# 小红书独立小号扫码登录（务必在当前桌面用户下执行）
python C:\xhs2me\scripts\scripts\xhs_watch_board.py --login --profile-dir C:\xhs2me\browser-data\xhs_alt_user_data_dir

# 一键同步个人 Skill 与 Memory 仓库
powershell -NoProfile -ExecutionPolicy Bypass -File "$HOME\.ai-hub\my-ai-skill\sync.ps1"
```
