# Инструкция по запуску игры "Крестики-Нолики" в Telegram

## Способ 1: Использование GitHub Pages (рекомендуется)

### Шаг 1: Загрузите код на GitHub
1. Создайте новый репозиторий на GitHub
2. Загрузите файл `index.html` в репозиторий

### Шаг 2: Включите GitHub Pages
1. Перейдите в настройки репозитория (Settings)
2. Найдите раздел "Pages" в боковом меню
3. В поле "Source" выберите "Deploy from a branch"
4. В поле "Branch" выберите "main" и папку "/ (root)"
5. Нажмите "Save"
6. Подождите 1-2 минуты, пока GitHub Pages активируется
7. Скопируйте ссылку вида: `https://ваш-ник.github.io/имя-репозитория/`

---

## Способ 2: Использование Vercel (альтернатива)

### Шаг 1: Регистрация на Vercel
1. Перейдите на https://vercel.com
2. Зарегистрируйтесь через GitHub

### Шаг 2: Деплой проекта
1. Нажмите "Add New..." → "Project"
2. Выберите ваш GitHub-репозиторий
3. Нажмите "Deploy"
4. После деплоя получите ссылку

---

## Способ 3: Использование Telegram Bot API

### Шаг 1: Создайте бота
1. Откройте @BotFather в Telegram
2. Отправьте `/newbot`
3. Придумайте имя бота (например, "TicTacToe Game")
4. Получите токен бота (сохраните его)

### Шаг 2: Создайте файл бота (bot.py)
```python
from flask import Flask, request, jsonify
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, CallbackQueryHandler, ContextTypes
import os

app = Flask(__name__)

# Вставьте ваш токен здесь
TOKEN = "YOUR_BOT_TOKEN"

# Ссылка на ваш хостинг (из способа 1 или 2)
GAME_URL = "https://ваш-ник.github.io/имя-репозитория/"

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    keyboard = [
        [InlineKeyboardButton("🎮 Играть в Крестики-Нолики", web_app=WebAppInfo(url=GAME_URL))]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    await update.message.reply_text(
        "Добро пожаловать! Нажмите кнопку ниже, чтобы начать игру:",
        reply_markup=reply_markup
    )

async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Нажмите /start для начала игры!")

if __name__ == "__main__":
    application = Application.builder().token(TOKEN).build()
    application.add_handler(CommandHandler("start", start))
    application.add_handler(CommandHandler("help", help_command))
    application.run_polling()
```

### Шаг 3: Запустите бота
```bash
pip install python-telegram-bot flask
python bot.py
```

---

## Как создать кнопку запуска в боте

1. Откройте @BotFather
2. Выберите вашего бота
3. Отправьте `/mybots`
4. Выберите бота → Edit → Edit Bot Button
5. Выберите "Menu Button" → Configure Menu Button
6. Создайте команду запуска (например, `/play`)

---

## Как протестировать Mini App

1. Откройте вашего бота в Telegram
2. Нажмите кнопку "Играть"
3. Игра откроется внутри Telegram как Mini App

---

## Полезные ссылки

- Telegram Web Apps Docs: https://core.telegram.org/bots/webapps
- GitHub Pages: https://pages.github.com
- Vercel: https://vercel.com

---

## Troubleshooting

**Игра не открывается?**
- Убедитесь, что ссылка начинается с `https://`
- Проверьте, что GitHub Pages включен

**Бот не отвечает?**
- Проверьте токен бота
- Убедитесь, что бот запущен

**Haptic Feedback не работает?**
- Работает только на мобильных устройствах iOS/Android
