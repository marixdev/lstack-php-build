# lstack-binaries

GitHub Actions repository that compiles **PHP**, **Apache**, and **Nginx** from source into portable, self-contained Linux x64 binaries for use with [LStack](https://github.com/marixdev/lstack).

All binaries are built on **Debian 10 (Buster)** for maximum glibc compatibility, shared libraries are bundled alongside each binary via `patchelf`, so they run on any modern Linux distribution without system-wide installs.

---

## Workflows

| Workflow | Trigger | Builds |
|---|---|---|
| [Build All PHP Versions](.github/workflows/build-all-php.yml) | manual | PHP 5.6.40, 7.2â€“7.4, 8.0â€“8.5 |
| [Build All Apache Versions](.github/workflows/build-apache.yml) | manual | Apache 2.4.54 â€“ 2.4.63 |
| [Build All Nginx Versions](.github/workflows/build-nginx.yml) | manual | Nginx 1.20 â€“ 1.27 |

Trigger any workflow from the **Actions** tab â†’ select workflow â†’ **Run workflow**.

---

## Download Links

### PHP

| Version | Download |
|---------|----------|
| 8.5.4 | [php-8.5.4-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/php-v8.5.4/php-8.5.4-native-linux-x64.tar.gz) |
| 8.4.4 | [php-8.4.4-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/php-v8.4.4/php-8.4.4-native-linux-x64.tar.gz) |
| 8.3.17 | [php-8.3.17-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/php-v8.3.17/php-8.3.17-native-linux-x64.tar.gz) |
| 8.2.27 | [php-8.2.27-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/php-v8.2.27/php-8.2.27-native-linux-x64.tar.gz) |
| 8.1.31 | [php-8.1.31-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/php-v8.1.31/php-8.1.31-native-linux-x64.tar.gz) |
| 8.0.30 | [php-8.0.30-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/php-v8.0.30/php-8.0.30-native-linux-x64.tar.gz) |
| 7.4.33 | [php-7.4.33-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/php-v7.4.33/php-7.4.33-native-linux-x64.tar.gz) |
| 7.3.33 | [php-7.3.33-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/php-v7.3.33/php-7.3.33-native-linux-x64.tar.gz) |
| 7.2.34 | [php-7.2.34-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/php-v7.2.34/php-7.2.34-native-linux-x64.tar.gz) |
| 5.6.40 | [php-5.6.40-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/php-v5.6.40/php-5.6.40-native-linux-x64.tar.gz) |

### Apache

| Version | Download |
|---------|----------|
| 2.4.63 | [apache-2.4.63-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/apache-v2.4.63/apache-2.4.63-native-linux-x64.tar.gz) |
| 2.4.62 | [apache-2.4.62-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/apache-v2.4.62/apache-2.4.62-native-linux-x64.tar.gz) |
| 2.4.61 | [apache-2.4.61-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/apache-v2.4.61/apache-2.4.61-native-linux-x64.tar.gz) |
| 2.4.58 | [apache-2.4.58-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/apache-v2.4.58/apache-2.4.58-native-linux-x64.tar.gz) |
| 2.4.54 | [apache-2.4.54-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/apache-v2.4.54/apache-2.4.54-native-linux-x64.tar.gz) |

### Nginx

| Version | Download |
|---------|----------|
| 1.27.4 | [nginx-1.27.4-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/nginx-v1.27.4/nginx-1.27.4-native-linux-x64.tar.gz) |
| 1.26.3 | [nginx-1.26.3-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/nginx-v1.26.3/nginx-1.26.3-native-linux-x64.tar.gz) |
| 1.24.0 | [nginx-1.24.0-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/nginx-v1.24.0/nginx-1.24.0-native-linux-x64.tar.gz) |
| 1.22.1 | [nginx-1.22.1-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/nginx-v1.22.1/nginx-1.22.1-native-linux-x64.tar.gz) |
| 1.20.2 | [nginx-1.20.2-native-linux-x64.tar.gz](https://github.com/marixdev/lstack-binaries/releases/download/nginx-v1.20.2/nginx-1.20.2-native-linux-x64.tar.gz) |

---

## Binary Layout

Each archive extracts to a self-contained directory matching the install prefix:

**PHP** (`php-X.Y.Z-native-linux-x64.tar.gz`):
```
bin/php
sbin/php-fpm
lib/shared/         â† bundled .so files
lib/php.ini
etc/php-fpm.conf.default
```

**Apache** (`apache-X.Y.Z-native-linux-x64.tar.gz`):
```
etc/apache2/
  bin/httpd
  bin/lib/shared/   â† bundled .so files
  modules/
  conf/
```

**Nginx** (`nginx-X.Y.Z-native-linux-x64.tar.gz`):
```
usr/sbin/nginx
usr/sbin/lib/shared/  â† bundled .so files
etc/nginx/
```

---

## Build Details

- **Base image:** `debian:10` (glibc 2.28) â€” compatible with Ubuntu 20.04+, Debian 10+
- **PHP configure flags:** FPM, bcmath, calendar, exif, ftp, mbstring, pcntl, sockets, soap, curl, openssl, zip, zlib, mysqli, pdo_mysql, pdo_sqlite, gd (freetype, jpeg, webp)
- **PHP 5.6** compiles against a locally built OpenSSL 1.0.2u for compatibility
- **rpath patching:** all binaries and shared libs are patched with `patchelf` so they resolve dependencies relative to `$ORIGIN`, no `LD_LIBRARY_PATH` required at runtime

---

## License

[GPL-3.0](https://github.com/marixdev/lstack/blob/main/LICENSE) â€” part of the [LStack](https://lstack.dev) project
