# 设置代理（7890改为你的VPN端口）
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890

# 取消代理
git config --global --unset http.proxy

# 增大缓冲区（防大文件失败）
git config --global http.postBuffer 524288000

# 临时关闭SSL验证（校园网专用，用完记得开回去）
git config --global http.sslVerify false  # 很危险，仅调试
git config --global http.sslVerify true   # 恢复正常