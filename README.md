![Планировщик для Telegram](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-reklama_bot_tg.png)

# Публикации в Telegram по расписанию

Настройте текст, интервал и длительность публикации через меню бота. Расписание хранится в локальной базе данных. Используйте бота только в чатах, где у вас есть разрешение на размещение рекламы.

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-ustanovka-46a6.svg" alt="Установка" align="absmiddle">](#установка-и-настройка) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-nastroyki-cf17.svg" alt="Настройки" align="absmiddle">](#настройки-расписания) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-kod-e486.svg" alt="Код" align="absmiddle">](#структура-проекта)

## Установка и настройка

Установите зависимости в отдельном окружении Python. В [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-requirements-txt-b1eb.svg" alt="requirements.txt" align="absmiddle">](requirements.txt) закреплены версии aiogram, aiosqlite и python-dotenv.

```bash
python -m pip install -r requirements.txt
```

Создайте бота через [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-botfather-13e0.svg" alt="BotFather" align="absmiddle">](https://t.me/BotFather) командой `/newbot`. Задайте `BOT_TOKEN` в локальной копии `config.py`. Не публикуйте файл с заполненным токеном.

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

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-zapusk-e2a0.svg" alt="Запуск" align="absmiddle">](main.py) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-obrabotchiki-fffa.svg" alt="Обработчики" align="absmiddle">](handlers/) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-klaviatury-1bb2.svg" alt="Клавиатуры" align="absmiddle">](keyboards/)<br>
[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-baza-dannyh-a8c5.svg" alt="База данных" align="absmiddle">](database/) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-middleware-d09f.svg" alt="Middleware" align="absmiddle">](middlewares/) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-utility-cdf2.svg" alt="Утилиты" align="absmiddle">](utils/)
