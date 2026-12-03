# NGINX 1.30.7 source

This directory contains the official NGINX 1.30.7 source distribution from nginx.org.

The source archive is architecture-independent. It can be configured and compiled for Linux AMD64 (`x86_64`) or another supported target; this repository does not contain a prebuilt binary.

- Official source: https://nginx.org/download/nginx-1.30.7.tar.gz
- Official signature: https://nginx.org/download/nginx-1.30.7.tar.gz.asc
- SHA256: `2565b5c837050e958f70fb0f73c48e2bca4542ad349fd356f46fb0c72610bc6e`

Example for Linux AMD64:

```sh
tar -xzf nginx-1.30.7.tar.gz
cd nginx-1.30.7
./configure
make -j"$(nproc)"
```
