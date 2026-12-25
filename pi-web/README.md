# pi-web 镜像归档

此目录是 `ghcr.io/agegr/pi-web:latest` 的 OCI 镜像归档，包含 `linux/amd64` 和 `linux/arm64` 两个架构。归档因 GitHub 单文件限制被切分为约 45 MiB 的分片。

## 恢复并导入

```sh
cat pi-web-latest-oci.tar.part-* > pi-web-latest-oci.tar
sha256sum -c pi-web-latest-oci.tar.sha256

# Podman / Skopeo：
podman load -i pi-web-latest-oci.tar
# 或：skopeo copy oci-archive:pi-web-latest-oci.tar docker://pi-web:latest
```

也可以直接使用上游镜像：

```sh
docker pull ghcr.io/agegr/pi-web:latest
```

上游项目的 Docker 说明：<https://github.com/agegr/pi-web/blob/main/docs/docker.md>
