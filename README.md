```python
import asyncio
import sqlite3
from aiogram import Bot, Dispatcher, types, F
from aiogram.filters import Command
from aiogram.fsm.context import FSMContext
from aiogram.fsm.state import State, StatesGroup
from aiogram.fsm.storage.memory import MemoryStorage
from aiogram.types import ReplyKeyboardMarkup, KeyboardButton

# ================== Настройки ==================
API_TOKEN = "8184991511:AAG3UVQhZr5cH4vVbpseUGxZg5oR3tsffU8"
ADMINS = [1268753138, 1877913167, 784013155]
DB_FILE = "registrations.db"

SEED_EVENTS = [
    "Vocabulary monsters for beginners", "Alias Party",
    "Разговорный клуб на английском для начинающих и elementary",
    "😎 The Assembly", "FRENCH ALIAS", "News Talk",
    "Girls Talk", "Vocabulary monsters", "Speed dating"
]

# ================== Инициализация ==================
bot = Bot(token=API_TOKEN)
storage = MemoryStorage()
dp = Dispatcher(storage=storage)


# ================== FSM состояния ==================
class Registration(StatesGroup):
    waiting_for_participants_count = State()
    waiting_for_name = State()
    waiting_for_phone = State()
    waiting_for_level = State()
    waiting_for_event = State()
    confirm_previous_data = State()


class AdminEvents(StatesGroup):
    adding_name = State()
    deleting_choose = State()
    renaming_choose_old = State()
    renaming_enter_new = State()
    viewing_event = State()


# ================== База данных ==================
def db_conn():
    return sqlite3.connect(DB_FILE)


def init_db():
    conn = db_conn()
    cur = conn.cursor()

    # Создаем таблицу registrations с нужными колонками
    cur.execute("""
        CREATE TABLE IF NOT EXISTS registrations (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            user_id INTEGER,
            name TEXT NOT NULL,
            phone TEXT NOT NULL,
            level TEXT,
            event TEXT NOT NULL,
            participants_count INTEGER DEFAULT 1,
            created_at DATETIME DEFAULT CURRENT_TIMESTAMP
        )
    """)

    # Создаем таблицу пользователей для запоминания данных
    cur.execute("""
        CREATE TABLE IF NOT EXISTS users (
            user_id INTEGER PRIMARY KEY,
            name TEXT NOT NULL,
            phone TEXT NOT NULL,
            level TEXT,
            created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
            updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
        )
    """)

    # Проверяем существование колонки level и добавляем если нужно
    try:
        cur.execute("SELECT level FROM registrations LIMIT 1")
    except sqlite3.OperationalError:
        print("Добавляем колонку level в таблицу registrations...")
        cur.execute("ALTER TABLE registrations ADD COLUMN level TEXT")

    # Проверяем существование колонки participants_count и добавляем если нужно
    try:
        cur.execute("SELECT participants_count FROM registrations LIMIT 1")
    except sqlite3.OperationalError:
        print("Добавляем колонку participants_count в таблицу registrations...")
        cur.execute("ALTER TABLE registrations ADD COLUMN participants_count INTEGER DEFAULT 1")

    # Проверяем существование колонки user_id и добавляем если нужно
    try:
        cur.execute("SELECT user_id FROM registrations LIMIT 1")
    except sqlite3.OperationalError:
        print("Добавляем колонку user_id в таблицу registrations...")
        cur.execute("ALTER TABLE registrations ADD COLUMN user_id INTEGER")

    # Создаем таблицу events
    cur.execute("""
        CREATE TABLE IF NOT EXISTS events (
            name TEXT PRIMARY KEY
        )
    """)

    # Заполняем событиями если таблица пуста
    cur.execute("SELECT COUNT(*) FROM events")
    if cur.fetchone()[0] == 0:
        cur.executemany("INSERT OR IGNORE INTO events (name) VALUES (?)",
                        [(e,) for e in SEED_EVENTS])

    conn.commit()
    conn.close()
    print("База данных инициализирована")


def get_user_data(user_id):
    """Получаем данные пользователя из базы"""
    conn = db_conn()
    cur = conn.cursor()
    cur.execute("SELECT name, phone, level FROM users WHERE user_id = ?", (user_id,))
    row = cur.fetchone()
    conn.close()

    if row:
        return {
            "name": row[0],
            "phone": row[1],
            "level": row[2]
        }
    return None


def save_user_data(user_id, name, phone, level=None):
    """Сохраняем или обновляем данные пользователя"""
    conn = db_conn()
    cur = conn.cursor()

    if level:
        cur.execute("""
            INSERT OR REPLACE INTO users (user_id, name, phone, level, updated_at) 
            VALUES (?, ?, ?, ?, CURRENT_TIMESTAMP)
        """, (user_id, name, phone, level))
    else:
        cur.execute("""
            INSERT OR REPLACE INTO users (user_id, name, phone, updated_at) 
            VALUES (?, ?, ?, CURRENT_TIMESTAMP)
        """, (user_id, name, phone))

    conn.commit()
    conn.close()


def save_registration(user_id, name, phone, level, event, participants_count=1):
    conn = db_conn()
    cur = conn.cursor()
    cur.execute(
        "INSERT INTO registrations (user_id, name, phone, level, event, participants_count) VALUES (?, ?, ?, ?, ?, ?)",
        (user_id, name, phone, level, event, participants_count)
    )
    conn.commit()
    conn.close()


def get_all_registrations():
    conn = db_conn()
    cur = conn.cursor()
    cur.execute("SELECT name, phone, level, event, participants_count FROM registrations ORDER BY id DESC")
    rows = cur.fetchall()
    conn.close()
    return rows


def get_registrations_by_event(event_name):
    conn = db_conn()
    cur = conn.cursor()
    cur.execute("""
        SELECT name, phone, level, participants_count 
        FROM registrations 
        WHERE event = ? 
        ORDER BY name
    """, (event_name,))
    rows = cur.fetchall()
    conn.close()
    return rows


def fetch_events():
    conn = db_conn()
    cur = conn.cursor()
    cur.execute("SELECT name FROM events ORDER BY name COLLATE NOCASE")
    rows = [r[0] for r in cur.fetchall()]
    conn.close()
    return rows


def add_event(name):
    conn = db_conn()
    cur = conn.cursor()
    cur.execute("INSERT OR IGNORE INTO events (name) VALUES (?)", (name,))
    conn.commit()
    conn.close()


def delete_event(name):
    conn = db_conn()
    cur = conn.cursor()
    cur.execute("DELETE FROM events WHERE name = ?", (name,))
    conn.commit()
    conn.close()


def rename_event(old_name, new_name):
    conn = db_conn()
    cur = conn.cursor()
    cur.execute("UPDATE events SET name = ? WHERE name = ?", (new_name, old_name))
    conn.commit()
    conn.close()


def is_valid_phone(phone: str) -> bool:
    digits = phone[1:] if phone.startswith("+") else phone
    return digits.isdigit() and 10 <= len(digits) <= 15


# ================== Клавиатуры ==================
def get_user_keyboard():
    return ReplyKeyboardMarkup(
        keyboard=[[
            KeyboardButton(text="🎫 Зарегистрироваться")
        ]],
        resize_keyboard=True,
        input_field_placeholder="Выберите действие..."
    )


def get_admin_keyboard():
    return ReplyKeyboardMarkup(
        keyboard=[
            [KeyboardButton(text="📈 Статистика"), KeyboardButton(text="📂 Мероприятия")],
            [KeyboardButton(text="👥 Участники"), KeyboardButton(text="✨ Добавить мероприятие")],
            [KeyboardButton(text="🗑️ Удалить мероприятие"), KeyboardButton(text="✏️ Переименовать")],
            [KeyboardButton(text="👤 Обычный режим")]
        ],
        resize_keyboard=True,
        input_field_placeholder="Выберите действие..."
    )


def get_participants_count_keyboard():
    return ReplyKeyboardMarkup(
        keyboard=[
            [KeyboardButton(text="1 человек"), KeyboardButton(text="2 человека")],
            [KeyboardButton(text="3 человека"), KeyboardButton(text="4 человека")],
            [KeyboardButton(text="5 человек")]
        ],
        resize_keyboard=True,
        one_time_keyboard=True,
        input_field_placeholder="Выберите количество..."
    )


def get_confirm_keyboard():
    return ReplyKeyboardMarkup(
        keyboard=[
            [KeyboardButton(text="✅ Использовать мои данные"), KeyboardButton(text="✏️ Ввести новые данные")]
        ],
        resize_keyboard=True,
        one_time_keyboard=True
    )


def get_level_keyboard():
    levels = [
        ["🎯 Уровень 1", "🎯 Уровень 2", "🎯 Уровень 3"],
        ["🎯 Уровень 4", "🎯 Уровень 5", "🎯 Уровень 6"]
    ]
    return ReplyKeyboardMarkup(
        keyboard=[[KeyboardButton(text=lvl) for lvl in row] for row in levels],
        resize_keyboard=True,
        one_time_keyboard=True,
        input_field_placeholder="Выберите ваш уровень..."
    )


def get_events_keyboard():
    events = fetch_events()
    keyboard = []
    # Разбиваем мероприятия на ряды по 2 кнопки для лучшего вида
    for i in range(0, len(events), 2):
        row = events[i:i + 2]
        keyboard.append([KeyboardButton(text=f"🏆 {event}") for event in row])

    if not keyboard:
        keyboard = [[KeyboardButton(text="📭 Пока нет мероприятий")]]

    return ReplyKeyboardMarkup(
        keyboard=keyboard,
        resize_keyboard=True,
        input_field_placeholder="Выберите мероприятие..."
    )


def get_events_for_management_keyboard():
    events = fetch_events()
    keyboard = []
    for i in range(0, len(events), 2):
        row = events[i:i + 2]
        keyboard.append([KeyboardButton(text=f"📌 {event}") for event in row])

    if not keyboard:
        keyboard = [[KeyboardButton(text="📭 Пока нет мероприятий")]]

    return ReplyKeyboardMarkup(
        keyboard=keyboard,
        resize_keyboard=True,
        one_time_keyboard=True,
        input_field_placeholder="Выберите мероприятие..."
    )


def get_cancel_keyboard():
    return ReplyKeyboardMarkup(
        keyboard=[[KeyboardButton(text="❌ Отмена")]],
        resize_keyboard=True,
        one_time_keyboard=True
    )


# ================== Проверка админа ==================
def is_admin(user_id: int) -> bool:
    return user_id in ADMINS


# ================== Команды ==================
@dp.message(Command("start"))
async def cmd_start(message: types.Message, state: FSMContext):
    if is_admin(message.from_user.id):
        kb = get_admin_keyboard()
        await message.answer(
            "👑 <b>Режим администратора</b>\n\n"
            "Выберите действие из меню ниже:",
            reply_markup=kb,
            parse_mode="HTML"
        )
    else:
        kb = get_user_keyboard()
        await message.answer(
            "👋 <b>Добро пожаловать!</b>\n\n"
            "Я бот для регистрации на мероприятия Homy Chat.\n"
            "Подробнее о мероприятиях: https://t.me/homychatclub\n\n"
            "Нажмите кнопку ниже чтобы начать регистрацию:",
            reply_markup=kb,
            parse_mode="HTML"
        )


@dp.message(Command("admin"))
async def cmd_admin(message: types.Message, state: FSMContext):
    if not is_admin(message.from_user.id):
        await message.answer("❌ У вас нет прав администратора.")
        return

    kb = get_admin_keyboard()
    await message.answer("👑 <b>Режим администратора активирован</b>",
                         reply_markup=kb, parse_mode="HTML")


# ================== Обработчики админских кнопок ==================
@dp.message(F.text == "📈 Статистика")
async def show_statistics(message: types.Message):
    if not is_admin(message.from_user.id):
        return

    registrations = get_all_registrations()
    events = fetch_events()

    if not registrations:
        await message.answer("📊 <b>Статистика</b>\n\nНет зарегистрированных участников.",
                             parse_mode="HTML")
        return

    # Статистика по мероприятиям
    event_stats = {}
    total_participants = 0
    for reg in registrations:
        event = reg[3]
        count = reg[4]  # participants_count
        event_stats[event] = event_stats.get(event, 0) + count
        total_participants += count

    stats_text = "📈 <b>Статистика регистраций</b>\n\n"
    stats_text += f"• 📝 Всего регистраций: <b>{len(registrations)}</b>\n"
    stats_text += f"• 👥 Общее количество участников: <b>{total_participants}</b>\n\n"
    stats_text += "<b>По мероприятиям:</b>\n"

    for event, count in event_stats.items():
        stats_text += f"• 🏆 {event}: <b>{count} чел.</b>\n"

    # Последние 5 регистраций
    stats_text += "\n<b>Последние регистрации:</b>\n"
    for i, reg in enumerate(registrations[:5], 1):
        name, phone, level, event, count = reg
        count_text = f" (+{count - 1})" if count > 1 else ""
        stats_text += f"{i}. 👤 {name}{count_text} - {event} (уровень: {level}/6)\n"

    await message.answer(stats_text, parse_mode="HTML")


@dp.message(F.text == "📂 Мероприятия")
async def show_events_list(message: types.Message):
    if not is_admin(message.from_user.id):
        return

    events = fetch_events()
    registrations = get_all_registrations()

    # Статистика по мероприятиям
    event_stats = {}
    for reg in registrations:
        event = reg[3]
        count = reg[4]  # participants_count
        event_stats[event] = event_stats.get(event, 0) + count

    if not events:
        await message.answer("📂 <b>Список мероприятий</b>\n\nСписок пуст.", parse_mode="HTML")
        return

    events_text = "📂 <b>Список мероприятий</b>\n\n"
    for i, event in enumerate(events, 1):
        count = event_stats.get(event, 0)
        events_text += f"{i}. 🏆 {event}\n   👥 Зарегистрировано: <b>{count} чел.</b>\n\n"

    events_text += f"Всего мероприятий: <b>{len(events)}</b>"

    await message.answer(events_text, parse_mode="HTML")


@dp.message(F.text == "👥 Участники")
async def show_event_participants_start(message: types.Message, state: FSMContext):
    if not is_admin(message.from_user.id):
        return

    events = fetch_events()
    if not events:
        await message.answer("❌ Нет мероприятий для просмотра.")
        return

    kb = get_events_for_management_keyboard()
    await message.answer("📋 Выберите мероприятие для просмотра участников:", reply_markup=kb)
    await state.set_state(AdminEvents.viewing_event)


@dp.message(F.text == "✨ Добавить мероприятие")
async def add_event_start(message: types.Message, state: FSMContext):
    if not is_admin(message.from_user.id):
        return

    await message.answer(
        "✨ <b>Добавление нового мероприятия</b>\n\n"
        "Введите название нового мероприятия:",
        reply_markup=get_cancel_keyboard(),
        parse_mode="HTML"
    )
    await state.set_state(AdminEvents.adding_name)


@dp.message(F.text == "🗑️ Удалить мероприятие")
async def delete_event_start(message: types.Message, state: FSMContext):
    if not is_admin(message.from_user.id):
        return

    events = fetch_events()
    if not events:
        await message.answer("❌ Нет мероприятий для удаления.")
        return

    kb = get_events_for_management_keyboard()
    await message.answer("🗑️ Выберите мероприятие для удаления:", reply_markup=kb)
    await state.set_state(AdminEvents.deleting_choose)


@dp.message(F.text == "✏️ Переименовать")
async def rename_event_start(message: types.Message, state: FSMContext):
    if not is_admin(message.from_user.id):
        return

    events = fetch_events()
    if not events:
        await message.answer("❌ Нет мероприятий для переименования.")
        return

    kb = get_events_for_management_keyboard()
    await message.answer("✏️ Выберите мероприятие для переименования:", reply_markup=kb)
    await state.set_state(AdminEvents.renaming_choose_old)


@dp.message(F.text == "👤 Обычный режим")
async def user_mode(message: types.Message, state: FSMContext):
    if not is_admin(message.from_user.id):
        return

    kb = get_user_keyboard()
    await message.answer("👤 <b>Обычный режим активирован</b>",
                         reply_markup=kb, parse_mode="HTML")


# ================== Обработчики состояний админа ==================
@dp.message(AdminEvents.adding_name)
async def add_event_finish(message: types.Message, state: FSMContext):
    if message.text == "❌ Отмена":
        await message.answer("❌ Добавление мероприятия отменено.",
                             reply_markup=get_admin_keyboard())
        await state.clear()
        return

    event_name = message.text.strip()
    if not event_name:
        await message.answer("❌ Название не может быть пустым. Попробуйте еще раз:")
        return

    add_event(event_name)
    await message.answer(
        f"✅ <b>Мероприятие добавлено!</b>\n\n«{event_name}»",
        reply_markup=get_admin_keyboard(),
        parse_mode="HTML"
    )
    await state.clear()


@dp.message(AdminEvents.deleting_choose)
async def delete_event_finish(message: types.Message, state: FSMContext):
    event_name = message.text.replace("📌 ", "").strip()
    events = fetch_events()

    if event_name not in events:
        await message.answer("❌ Пожалуйста, выберите мероприятие из списка:")
        return

    delete_event(event_name)
    await message.answer(
        f"✅ <b>Мероприятие удалено!</b>\n\n«{event_name}»",
        reply_markup=get_admin_keyboard(),
        parse_mode="HTML"
    )
    await state.clear()


@dp.message(AdminEvents.renaming_choose_old)
async def rename_event_choose_old(message: types.Message, state: FSMContext):
    event_name = message.text.replace("📌 ", "").strip()
    events = fetch_events()

    if event_name not in events:
        await message.answer("❌ Пожалуйста, выберите мероприятие из списка:")
        return

    await state.update_data(old_name=event_name)
    await message.answer(
        f"✏️ Введите новое название для мероприятия «{event_name}»:",
        reply_markup=get_cancel_keyboard()
    )
    await state.set_state(AdminEvents.renaming_enter_new)


@dp.message(AdminEvents.renaming_enter_new)
async def rename_event_finish(message: types.Message, state: FSMContext):
    if message.text == "❌ Отмена":
        await message.answer("❌ Переименование отменено.",
                             reply_markup=get_admin_keyboard())
        await state.clear()
        return

    new_name = message.text.strip()
    if not new_name:
        await message.answer("❌ Название не может быть пустым. Попробуйте еще раз:")
        return

    data = await state.get_data()
    old_name = data['old_name']

    rename_event(old_name, new_name)
    await message.answer(
        f"✅ <b>Мероприятие переименовано!</b>\n\n«{old_name}» → «{new_name}»",
        reply_markup=get_admin_keyboard(),
        parse_mode="HTML"
    )
    await state.clear()


@dp.message(AdminEvents.viewing_event)
async def show_event_participants_finish(message: types.Message, state: FSMContext):
    event_name = message.text.replace("📌 ", "").strip()
    events = fetch_events()

    if event_name not in events:
        await message.answer("❌ Пожалуйста, выберите мероприятие из списка:")
        return

    participants = get_registrations_by_event(event_name)

    if not participants:
        await message.answer(
            f"👥 <b>Участники мероприятия</b>\n\n«{event_name}»\n\n"
            "Пока никто не зарегистрирован.",
            reply_markup=get_admin_keyboard(),
            parse_mode="HTML"
        )
        await state.clear()
        return

    participants_text = f"👥 <b>Участники мероприятия</b>\n\n«{event_name}»\n\n"
    total_participants = 0

    for i, participant in enumerate(participants, 1):
        name, phone, level, count = participant
        total_participants += count
        count_text = f" (+{count - 1})" if count > 1 else ""
        participants_text += f"{i}. 👤 <b>{name}</b>{count_text}\n"
        participants_text += f"   📞 {phone}\n"
        participants_text += f"   🎯 Уровень: {level}/6\n\n"

    participants_text += f"📊 <b>Итого:</b>\n"
    participants_text += f"• Записей: {len(participants)}\n"
    participants_text += f"• Участников: {total_participants}"

    # Разбиваем сообщение если оно слишком длинное
    if len(participants_text) > 4000:
        parts = []
        current_part = ""
        lines = participants_text.split('\n')

        for line in lines:
            if len(current_part + line + '\n') > 4000:
                parts.append(current_part)
                current_part = line + '\n'
            else:
                current_part += line + '\n'

        if current_part:
            parts.append(current_part)

        for part in parts:
            await message.answer(part, parse_mode="HTML")
    else:
        await message.answer(participants_text, parse_mode="HTML")

    await message.answer("Выберите следующее действие:", reply_markup=get_admin_keyboard())
    await state.clear()


# ================== Регистрация ==================
@dp.message()
async def handle_message(message: types.Message, state: FSMContext):
    current_state = await state.get_state()

    # Количество участников
    if current_state == Registration.waiting_for_participants_count.state:
        if message.text == "❌ Отмена":
            await message.answer("❌ Регистрация отменена.", reply_markup=get_user_keyboard())
            await state.clear()
            return

        text_to_count = {
            "1 человек": 1,
            "2 человека": 2,
            "3 человека": 3,
            "4 человека": 4,
            "5 человек": 5
        }

        participants_count = text_to_count.get(message.text)
        if participants_count is None:
            await message.answer("❌ Пожалуйста, выберите количество из предложенных вариантов:")
            return

        await state.update_data(participants_count=participants_count)

        # Проверяем, есть ли данные пользователя в базе
        user_data = get_user_data(message.from_user.id)
        if user_data:
            # Пользователь уже регистрировался ранее
            await state.update_data(
                name=user_data["name"],
                phone=user_data["phone"],
                level=user_data["level"]
            )
            await message.answer(
                f"👋 <b>С возвращением, {user_data['name']}!</b>\n\n"
                f"Мы нашли ваши предыдущие данные:\n"
                f"• 👤 Имя: <b>{user_data['name']}</b>\n"
                f"• 📞 Телефон: <b>{user_data['phone']}</b>\n"
                f"• 🎯 Уровень: <b>{user_data['level']}/6</b>\n\n"
                f"Хотите использовать эти данные для регистрации?",
                reply_markup=get_confirm_keyboard(),
                parse_mode="HTML"
            )
            await state.set_state(Registration.confirm_previous_data)
        else:
            # Новый пользователь
            await message.answer(
                f"🎯 <b>Регистрация {participants_count} человек(а)</b>\n\n"
                "Введите ваше имя:",
                reply_markup=get_cancel_keyboard(),
                parse_mode="HTML"
            )
            await state.set_state(Registration.waiting_for_name)
        return

    # Подтверждение использования предыдущих данных
    if current_state == Registration.confirm_previous_data.state:
        if message.text == "✅ Использовать мои данные":
            # Используем сохраненные данные, переходим к выбору мероприятия
            data = await state.get_data()
            await message.answer(
                "🏆 <b>Выберите мероприятие:</b>",
                reply_markup=get_events_keyboard(),
                parse_mode="HTML"
            )
            await state.set_state(Registration.waiting_for_event)
        elif message.text == "✏️ Ввести новые данные":
            # Запрашиваем новые данные
            await message.answer(
                "✏️ <b>Введите новые данные</b>\n\n"
                "Введите ваше имя:",
                reply_markup=get_cancel_keyboard(),
                parse_mode="HTML"
            )
            await state.set_state(Registration.waiting_for_name)
        else:
            await message.answer("❌ Пожалуйста, выберите один из вариантов:",
                                 reply_markup=get_confirm_keyboard())
        return

    # Имя
    if current_state == Registration.waiting_for_name.state:
        if message.text == "❌ Отмена":
            await message.answer("❌ Регистрация отменена.", reply_markup=get_user_keyboard())
            await state.clear()
            return

        await state.update_data(name=message.text.strip())
        await message.answer(
            "📞 Введите ваш номер телефона:",
            reply_markup=get_cancel_keyboard()
        )
        await state.set_state(Registration.waiting_for_phone)
        return

    # Телефон
    if current_state == Registration.waiting_for_phone.state:
        if message.text == "❌ Отмена":
            await message.answer("❌ Регистрация отменена.", reply_markup=get_user_keyboard())
            await state.clear()
            return

        phone = message.text.strip()
        if not is_valid_phone(phone):
            await message.answer("❌ Некорректный номер. Введите корректный номер телефона:")
            return
        await state.update_data(phone=phone)
        await message.answer(
            "🎯 <b>Оцените ваш уровень английского:</b>\n\n"
            "1\n"
            "2\n"
            "3\n"
            "4\n"
            "5\n"
            "6",
            reply_markup=get_level_keyboard(),
            parse_mode="HTML"
        )
        await state.set_state(Registration.waiting_for_level)
        return

    # Уровень
    if current_state == Registration.waiting_for_level.state:
        if message.text == "❌ Отмена":
            await message.answer("❌ Регистрация отменена.", reply_markup=get_user_keyboard())
            await state.clear()
            return

        level_map = {
            "🎯 Уровень 1": "1",
            "🎯 Уровень 2": "2",
            "🎯 Уровень 3": "3",
            "🎯 Уровень 4": "4",
            "🎯 Уровень 5": "5",
            "🎯 Уровень 6": "6"
        }

        level = level_map.get(message.text)
        if not level:
            await message.answer("❌ Пожалуйста, выберите уровень из предложенных вариантов:",
                                 reply_markup=get_level_keyboard())
            return

        await state.update_data(level=level)
        await message.answer(
            "🏆 <b>Выберите мероприятие:</b>",
            reply_markup=get_events_keyboard(),
            parse_mode="HTML"
        )
        await state.set_state(Registration.waiting_for_event)
        return

    # Мероприятие
    if current_state == Registration.waiting_for_event.state:
        if message.text == "❌ Отмена":
            await message.answer("❌ Регистрация отменена.", reply_markup=get_user_keyboard())
            await state.clear()
            return

        event = message.text.replace("🏆 ", "").strip()
        events = fetch_events()
        if event not in events:
            await message.answer("❌ Пожалуйста, выберите мероприятие из списка ниже.",
                                 reply_markup=get_events_keyboard())
            return

        data = await state.get_data()
        name, phone, level = data["name"], data["phone"], data["level"]
        participants_count = data.get("participants_count", 1)

        try:
            # Сохраняем регистрацию
            save_registration(message.from_user.id, name, phone, level, event, participants_count)
            # Сохраняем данные пользователя для будущих регистраций
            save_user_data(message.from_user.id, name, phone, level)
        except Exception as e:
            print("DB Error:", e)
            await message.answer("❌ Ошибка при сохранении в базу данных.")
            await state.clear()
            return

        # Формируем сообщение о успешной регистрации
        if participants_count > 1:
            success_text = (
                f"✅ <b>Регистрация завершена!</b>\n\n"
                f"👤 <b>Имя:</b> {name}\n"
                f"📞 <b>Телефон:</b> {phone}\n"
                f"🎯 <b>Уровень английского:</b> {level}/6\n"
                f"🏆 <b>Мероприятие:</b> {event}\n"
                f"👥 <b>Количество участников:</b> {participants_count}\n\n"
                f"Спасибо за регистрацию! Ждем вас на мероприятии! 🎉"
            )
        else:
            success_text = (
                f"✅ <b>Регистрация завершена!</b>\n\n"
                f"👤 <b>Имя:</b> {name}\n"
                f"📞 <b>Телефон:</b> {phone}\n"
                f"🎯 <b>Уровень английского:</b> {level}/6\n"
                f"🏆 <b>Мероприятие:</b> {event}\n\n"
                f"Спасибо за регистрацию! Ждем вас на мероприятии!🎉 для подтверждения оплаты отправьте чек на этот аккаунт ..."
            )

        await message.answer(success_text, reply_markup=get_user_keyboard(), parse_mode="HTML")
        await state.clear()
        return

    # Начало регистрации
    if message.text == "🎫 Зарегистрироваться":
        await message.answer(
            "👥 <b>Регистрация на мероприятие</b>\n\n"
            "Сколько человек вы хотите зарегистрировать (включая себя)?",
            reply_markup=get_participants_count_keyboard(),
            parse_mode="HTML"
        )
        await state.set_state(Registration.waiting_for_participants_count)
        return

    await message.answer("Пожалуйста, используйте кнопки меню или команду /start для начала.")


# ================== Запуск ==================
async def main():
    print("Бот запущен...")
    init_db()
    await dp.start_polling(bot)


if __name__ == "__main__":
    asyncio.run(main())
```
