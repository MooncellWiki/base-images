# Aliyun CLI + Python + script_exporter

`ghcr.io/mooncellwiki/aliyun-cli-python` 提供 Python 3.13、阿里云 CLI 和 [script_exporter](https://github.com/ricoberger/script_exporter)，面向 Linux amd64。
镜像不含凭据、采集脚本或探测配置。部署时挂载脚本和配置文件，按需注入凭据和区域。
容器默认以 `65534:65534` 运行，预建 `$HOME/.aliyun`，支持只读根文件系统。

## 本地验证

在仓库根目录执行以下命令。CLI 预演使用内置的 API 信息，无需凭据。

```bash
docker build --platform linux/amd64 -t aliyun-cli-python ./aliyun-cli-python
docker run --rm --read-only --network none aliyun-cli-python script_exporter --version
docker run --rm --read-only --network none -e ALIBABA_CLOUD_REGION_ID=cn-hangzhou \
  aliyun-cli-python aliyun esa DescribeUserResourcePackage --Status valid --cli-dry-run
```

## 发布

升级时从 [CLI 发布页](https://github.com/aliyun/aliyun-cli/releases)或 [script_exporter 发布页](https://github.com/ricoberger/script_exporter/releases)
核对 Linux amd64 下载地址和 SHA-256，更新 Dockerfile 与工作流中的对应版本变量。
PR 构建镜像并离线检查两个工具的版本及 CDN、OSS 和 ESA 查询命令。
合入 `main` 并通过相同检查后，工作流把测试过的镜像推送到 GHCR，
标签分别为 `<CLI 版本>-script-<script_exporter 版本>`（如 `3.6.3-script-3.3.1`）和 `sha-<完整提交哈希>`。
