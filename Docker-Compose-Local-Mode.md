```
version: "3.8"

services:
  telegram-bot-api:
    image: aiogram/telegram-bot-api:latest
    environment:
      TELEGRAM_LOCAL: 1
      TELEGRAM_API_ID:
      TELEGRAM_API_HASH:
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
      LOCAL_TEMP_FILE_PATH: "/var/lib/telegram-bot-api/.tmp/"
      VIDEO_CODEC: "avc"
      VIDEO_SIZE_LIMIT: 200000000
      ### BEGIN: Cache
      # REDIS_URL:
      # DATABASE_URL:
      # FILE_TABLE: "file"
      ### END: Cache
      ### BEGIN: Bilibili Cookie
      # SESSDATA:
      # BILI_JCT:
      # BUVID3:
      # DEDEUSERID:
      # AC_TIME_VALUE:
      ### END: Bilibili Cookie
    volumes:
      - telegram-bot-api-data:/var/lib/telegram-bot-api
    restart: always

volumes:
  telegram-bot-api-data:
