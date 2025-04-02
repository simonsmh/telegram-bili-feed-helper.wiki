```
version: "3.8"

services:
  redis:
    image: redis:latest
    restart: always
    volumes:
      - redis-data:/data

  # postgres:
  #   image: postgres:latest
  #   environment:
  #     POSTGRES_DB: bilifeedbot
  #     POSTGRES_USER: bilifeedbot
  #     POSTGRES_PASSWORD: bilifeedbot
  #   volumes:
  #     - postgres-data:/var/lib/postgresql/data
  #   restart: always

  telegram-bot-api:
    image: aiogram/telegram-bot-api:latest
    environment:
      TELEGRAM_LOCAL: 1
      TELEGRAM_API_ID: ""
      TELEGRAM_API_HASH: ""
      # TELEGRAM_STAT: 1
      # TELEGRAM_VERBOSITY: 2
    volumes:
      - telegram-bot-api-data:/var/lib/telegram-bot-api
    restart: always

  telegram-bili-feed-helper:
    image: ghcr.io/simonsmh/telegram-bili-feed-helper:master
    environment:
      TOKEN: ""
      LOCAL_MODE: "1"
      DOMAIN: "http://telegram-bili-feed-helper:9000/"
      API_BASE_URL: "http://telegram-bot-api:8081/bot"
      API_BASE_FILE_URL: "http://telegram-bot-api:8081/file/bot"
      LOCAL_TEMP_FILE_PATH: "/var/lib/telegram-bot-api"
      REDIS_URL: "redis://redis:6379"
      # DATABASE_URL: "postgres://bilifeedbot:bilifeedbot@postgres:5432/bilifeedbot"
      # VIDEO_CODEC: "avc"
      # VIDEO_SIZE_LIMIT: 200000000
      # FILE_TABLE: "file"
      ### BEGIN: Bilibili Cookie
      # FORCE_REFRESH_COOKIE: 1 when updating the stack with new cookies
      # SESSDATA:
      # BILI_JCT:
      # BUVID3:
      # DEDEUSERID:
      # AC_TIME_VALUE:
      ### END: Bilibili Cookie
      # FILE_PROXY: "http://warp:1080"
      UPOS_DOMAIN: upos-sz-mirroraliov.bilivideo.com
    volumes:
      - telegram-bot-api-data:/var/lib/telegram-bot-api
    restart: always

  # !!!warp should in proxy mode!!!
  # warp:
  #   image: caomingjun/warp
  # !!!DO NOT USE tun mode!!!
  #   #device_cgroup_rules:
  #   #- 'c 10:200 rwm'
  #   ports:
  #     - '1080:1080'
  #   environment:
  #     - WARP_SLEEP=2
  #     - GOST_ARGS=-L :1080 -F=127.0.0.1:40000
  #   cap_add:
  #     - MKNOD
  #     - AUDIT_WRITE
  #     - NET_ADMIN
  #   sysctls:
  #     - net.ipv6.conf.all.disable_ipv6=0
  #     - net.ipv4.conf.all.src_valid_mark=1
  #   volumes:
  #     - warp-data:/var/lib/cloudflare-warp
  #   restart: always

volumes:
  redis-data:
  # postgres-data:
  telegram-bot-api-data:
  # warp-data:
