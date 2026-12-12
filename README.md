![Планировщик для Telegram](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-reklama_bot_tg.png)

# Публикации в Telegram по расписанию

Настройте текст, интервал и длительность публикации через меню бота. Расписание хранится в локальной базе данных. Используйте бота только в чатах, где у вас есть разрешение на размещение рекламы.

**[<kbd>Установка</kbd>](#установка-и-настройка)** · [<kbd>Настройки</kbd>](#настройки-расписания) · [<kbd>Код</kbd>](#структура-проекта)

## Установка и настройка

Установите зависимости в отдельном окружении Python. В [<kbd>requirements.txt</kbd>](requirements.txt) закреплены версии aiogram, aiosqlite и python-dotenv.

```bash
python -m pip install -r requirements.txt
```

Создайте бота через [<kbd>BotFather</kbd>](https://t.me/BotFather) командой `/newbot`. Задайте `BOT_TOKEN` в локальной копии `config.py`. Не публикуйте файл с заполненным токеном.

## Настройки расписания

- **Частота.** `MIN_INTERVAL` и `MAX_INTERVAL` ограничивают интервал между сообщениями в минутах.
- **Длительность.** `MIN_DURATION` и `MAX_DURATION` ограничивают продолжительность размещения в минутах.
- **Хранение.** `DB_PATH` задаёт путь к базе. По умолчанию это `database/reklama.db`.

## Первый запуск

```bash
python main.py
```

При первом запуске бот создаст базу. Откройте меню в Telegram и проверьте расписание в собственном тестовом чате.

## Структура проекта

[<kbd>Запуск</kbd>](main.py) · [<kbd>Обработчики</kbd>](handlers/) · [<kbd>Клавиатуры</kbd>](keyboards/) · [<kbd>База данных</kbd>](database/) · [<kbd>Middleware</kbd>](middlewares/) · [<kbd>Утилиты</kbd>](utils/)
