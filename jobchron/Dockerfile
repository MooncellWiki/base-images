# syntax=docker/dockerfile:1.7
# MediaWiki Redis JobQueue 回收守护进程（wikimedia/mediawiki-services-jobrunner 的 redisJobChronService）。
# 基础镜像按 digest 固定，升级时用以下命令查询新 digest：
#   docker buildx imagetools inspect php:8.3.38-cli-alpine --format '{{.Manifest.Digest}}'
FROM php:8.3.38-cli-alpine@sha256:b81219eb5ea552160b50778b391694647dd49b75436365358052e1cbb01359a6 AS runtime-base

ENV TZ=Asia/Shanghai

RUN mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini" && \
    apk add --no-cache tzdata

# 升级时一起改 checksum：curl -fsSL <url> | sha256sum
ADD --checksum=sha256:3f49c71fa66c79b8b2b96bc0ce92885dafd7946f3b5a46f545b390d6f1617e2c \
    https://github.com/mlocati/docker-php-extension-installer/releases/download/2.12.0/install-php-extensions /usr/local/bin/

RUN chmod +x /usr/local/bin/install-php-extensions && \
    install-php-extensions pcntl sockets redis-6.3.0 && \
    rm -f /usr/local/bin/install-php-extensions

FROM runtime-base AS builder

# Composer 仅用于构建期按锁文件安装运行依赖，不进入最终运行镜像。
#   docker buildx imagetools inspect composer:2 --format '{{.Manifest.Digest}}'
COPY --from=composer:2@sha256:e9b7acaf51666397cca0df2e570b7e1bf01a3bb8154737244025b6e215baaa0e /usr/bin/composer /usr/local/bin/composer

ARG JOBRUNNER_COMMIT=09f30782077b6101871fa95715f7181391d20486
ADD --checksum=sha256:2c48853a607e51b14381e78e8d8107d1b47d706b57024ec53500ba9cc28b595a \
    https://github.com/wikimedia/mediawiki-services-jobrunner/archive/${JOBRUNNER_COMMIT}.tar.gz /tmp/jobrunner.tar.gz

RUN mkdir -p /app && \
    tar -xzf /tmp/jobrunner.tar.gz --strip-components=1 -C /app && \
    rm -f /tmp/jobrunner.tar.gz

WORKDIR /app
COPY composer.lock /app/composer.lock

RUN <<'EOF'
set -eu
composer install \
    --no-dev \
    --no-interaction \
    --no-scripts \
    --prefer-dist \
    --classmap-authoritative
php -r '
    $lock = json_decode(file_get_contents("/app/composer.lock"), true, 512, JSON_THROW_ON_ERROR);
    $inst = json_decode(file_get_contents("/app/vendor/composer/installed.json"), true, 512, JSON_THROW_ON_ERROR);
    $want = [];
    foreach ($lock["packages"] as $p) { $want[$p["name"]] = $p["version"]; }
    $got = [];
    foreach ($inst["packages"] as $p) { $got[$p["name"]] = $p["version"]; }
    ksort($want);
    ksort($got);
    if ($want !== $got) {
        fwrite(STDERR, "composer.lock mismatch:\nwant=" . json_encode($want) . "\ngot=" . json_encode($got) . "\n");
        exit(1);
    }
'
EOF

FROM runtime-base

COPY --from=builder /app/redisJobChronService /app/redisJobChronService
COPY --from=builder /app/src /app/src
COPY --from=builder /app/vendor /app/vendor
COPY --from=builder /app/COPYING /app/COPYING

WORKDIR /app
USER 65534:65534

# 以实际运行用户（65534:65534）执行构建期硬性断言：
# 显式检查扩展/函数并用 exit(1) 失败，同时要求整段脚本输出精确标记（避免上游 checkEnvironment 的 die(string) 返回退出码 0 造成假成功）。
RUN <<'EOF'
set -eu
php -l /app/redisJobChronService >/dev/null
out=$(php -r '
    foreach (["redis", "pcntl", "posix", "sockets", "mbstring"] as $ext) {
        if (!extension_loaded($ext)) {
            fwrite(STDERR, "Missing extension: $ext\n");
            exit(1);
        }
    }
    if (!class_exists(Redis::class)
        || !function_exists("pcntl_signal")
        || !function_exists("pcntl_signal_dispatch")
        || !function_exists("posix_kill")
        || !function_exists("socket_create")
    ) {
        fwrite(STDERR, "Missing required PHP runtime symbol\n");
        exit(1);
    }
    require "/app/src/RedisJobChronService.php";
    RedisJobService::checkEnvironment();
    if (Wikimedia\IPUtils::splitHostAndPort("redis:6379") !== ["redis", 6379]) {
        fwrite(STDERR, "IPUtils::splitHostAndPort check failed\n");
        exit(1);
    }
    echo "JOBCHRON_SMOKE_OK";
')
test "$out" = "JOBCHRON_SMOKE_OK"
EOF

ENTRYPOINT ["php", "/app/redisJobChronService"]
