import logging
import asyncio
import os
from aiogram import Bot, Dispatcher, types
from aiogram.filters import Command

# Токен бота (будет взят из переменных окружения на хостинге)
TOKEN = os.getenv("BOT_TOKEN")

# Настройка логирования
logging.basicConfig(level=logging.INFO)

# Создаем бота и диспетчер
bot = Bot(token=TOKEN)
dp = Dispatcher()

# Товары
items = {
    "1": {"name": "📱 Чехол для iPhone", "price": "500 руб"},
    "2": {"name": "🔋 Повербанк 10000mAh", "price": "1500 руб"},
    "3": {"name": "🎧 Наушники Bluetooth", "price": "800 руб"}
}

# Команда /start
@dp.message(Command("start"))
async def cmd_start(message: types.Message):
    kb = [
        [types.KeyboardButton(text="🛍 Каталог")],
        [types.KeyboardButton(text="📞 Контакты")]
    ]
    keyboard = types.ReplyKeyboardMarkup(keyboard=kb, resize_keyboard=True)
    
    await message.answer(
        f"👋 Привет, {message.from_user.first_name}!\nЯ бот-магазин. Выбирай:",
        reply_markup=keyboard
    )

# Кнопка "Каталог"
@dp.message(lambda msg: msg.text == "🛍 Каталог")
async def show_catalog(message: types.Message):
    text = "🛍 Наши товары:\n\n"
    for item_id, item in items.items():
        text += f"{item['name']} — {item['price']}\n"
    text += "\nДля заказа напишите @admin"
    await message.answer(text)

# Кнопка "Контакты"
@dp.message(lambda msg: msg.text == "📞 Контакты")
async def show_contacts(message: types.Message):
    await message.answer(
        "📞 Связь с нами:\n"
        "Телефон: +7 (999) 123-45-67\n"
        "Email: shop@example.com"
    )

# Команда /info
@dp.message(Command("info"))
async def cmd_info(message: types.Message):
    await message.answer(f"Ваш ID: {message.from_user.id}")

# Запуск бота
async def main():
    print("✅ Бот запущен и готов к работе!")
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())