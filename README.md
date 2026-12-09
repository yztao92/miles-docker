## `radixark/miles:latest` (`linux/amd64`) 离线镜像分片包

- **源镜像**：`radixark/miles:latest`
- **平台架构**：`linux/amd64`
- **源镜像 Digest**：`sha256:407ef9026e4596e2f84a9cbb6200a196f2aa06d53e79e7dda838eefec06b01da`
- **完整 tar 文件**：`radixark-miles-latest-amd64.tar`（`24,047,883,264` 字节，约 22.4 GiB / 24.05 GB）
- **完整 tar SHA-256**：`db6e1305a6e04c0660fc876a9aa65d76404e0d19380dc0c920d5335a4fcabaaa`
- **分片数量**：13 个（单片 ≤ 1900 MiB，符合 GitHub Release 单文件 2 GiB 限制）

### 服务器下载、校验、合并与导入命令

```bash
mkdir -p miles-docker && cd miles-docker
BASE_URL="https://github.com/yztao92/miles-docker/releases/download/latest-amd64"

# 1. 下载校验文件与全部 13 个分片（支持断点续传）
curl -fL -C - -O "${BASE_URL}/SHA256SUMS.txt"
curl -fL -C - -O "${BASE_URL}/radixark-miles-latest-amd64.tar.sha256"
for i in $(seq -w 1 13); do
  curl -fL -C - -O "${BASE_URL}/radixark-miles-latest-amd64.tar.part${i}"
done

# 2. 校验所有分片完整性
sha256sum -c SHA256SUMS.txt

# 3. 合并为完整 tar 包并校验
cat radixark-miles-latest-amd64.tar.part* > radixark-miles-latest-amd64.tar
sha256sum -c radixark-miles-latest-amd64.tar.sha256

# 4. 导入 Docker
docker load -i radixark-miles-latest-amd64.tar
```
