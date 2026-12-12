# Aliyun CLI + Python

`ghcr.io/mooncellwiki/aliyun-cli-python` 提供 Python 3.13 和阿里云 CLI，面向 Linux amd64。
容器默认以 `65534:65534` 运行，预建 `$HOME/.aliyun`，支持只读根文件系统。
由调用方在运行时注入凭据和区域，镜像不包含账号配置。

## 本地验证

在仓库根目录执行以下命令。预演使用 CLI 内置的 API 信息，无需凭据。

```bash
docker build --platform linux/amd64 -t aliyun-cli-python ./aliyun-cli-python
docker run --rm --read-only --network none -e ALIBABA_CLOUD_REGION_ID=cn-hangzhou \
  aliyun-cli-python aliyun esa DescribeUserResourcePackage --Status valid --cli-dry-run
```

## 发布

更新 CLI 时，按[官方发布页](https://github.com/aliyun/aliyun-cli/releases)同步修改 Dockerfile 里的下载地址和 Linux amd64 压缩包的 SHA-256。
PR 构建镜像并离线预演 CDN、OSS 和 ESA 的查询。合入 `main` 并通过相同检查后，工作流把测试过的镜像推送到 GHCR，
标签分别为 `aliyun version` 的输出（如 `3.6.3`）和 `sha-<完整提交哈希>`。
