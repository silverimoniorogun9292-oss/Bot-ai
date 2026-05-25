import os

from telegram import (
    Update,
    InlineKeyboardButton,
    InlineKeyboardMarkup
)

from telegram.constants import ChatAction

from telegram.ext import (
    ApplicationBuilder,
    CommandHandler,
    CallbackQueryHandler,
    MessageHandler,
    ContextTypes,
    filters
)

from openai import OpenAI

# ==========================================
# CONFIG
# ==========================================

BOT_TOKEN = "8661584944:AAGS0tudY3OK_WDAf7VRSL3gzJspKCCcf3g"
OPENAI_API_KEY ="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"

client = OpenAI(api_key=OPENAI_API_KEY)

# ==========================================
# DATA STORAGE
# ==========================================

premium_users = set()
user_memory = {}

# ==========================================
# START MENU
# ==========================================

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):

    keyboard = [
        [InlineKeyboardButton("💬 Regular Chat", callback_data="regular")],
        [InlineKeyboardButton("❤️ Girlfriend Reply", callback_data="gf")],
        [InlineKeyboardButton("💙 Boyfriend Reply", callback_data="bf")],
        [InlineKeyboardButton("🧑‍💼 Professional Mode", callback_data="pro")],
        [InlineKeyboardButton("💎 Premium AI", callback_data="premium")]
    ]

    await update.message.reply_text(
        "🤖 Smart AI Assistant\n\nChoose a mode:",
        reply_markup=InlineKeyboardMarkup(keyboard)
    )

# ==========================================
# BUTTON HANDLER
# ==========================================

async def button_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):

    query = update.callback_query
    await query.answer()

    data = query.data

    if data == "premium":
        await query.edit_message_text(
            "💎 PREMIUM AI\n\n"
            "✔ Better emotional replies\n"
            "✔ Advanced intelligence\n"
            "✔ Faster smart responses\n"
            "✔ More human-like text\n\n"
            "Contact admin to activate premium."
        )
        return

    context.user_data["mode"] = data

    messages = {
        "regular": "💬 Regular Mode ON",
        "gf": "❤️ Girlfriend Reply Mode ON",
        "bf": "💙 Boyfriend Reply Mode ON",
        "pro": "🧑‍💼 Professional Mode ON"
    }

    await query.edit_message_text(messages[data])

# ==========================================
# PROMPT BUILDER
# ==========================================

def build_system_prompt(mode, premium=False):

    base = {
        "gf": "You are a romantic assistant. Write sweet emotional girlfriend replies.",
        "bf": "You are a calm relationship assistant. Write caring boyfriend replies.",
        "pro": "You are a professional writing assistant. Write formal business replies.",
        "regular": "You are a smart helpful assistant."
    }

    prompt = base.get(mode, base["regular"])

    if premium:
        prompt += (
            " Make responses more human, emotional, intelligent, "
            "and highly natural."
        )

    return prompt

# ==========================================
# TEXT MESSAGE HANDLER
# ==========================================

async def handle_message(update: Update, context: ContextTypes.DEFAULT_TYPE):

    user_id = update.message.from_user.id
    text = update.message.text

    mode = context.user_data.get("mode", "regular")
    is_premium = user_id in premium_users

    await context.bot.send_chat_action(
        chat_id=update.effective_chat.id,
        action=ChatAction.TYPING
    )

    if user_id not in user_memory:
        user_memory[user_id] = []

    user_memory[user_id].append({"role": "user", "content": text})
    user_memory[user_id] = user_memory[user_id][-10:]

    try:

        system_prompt = build_system_prompt(mode, is_premium)

        messages = [
            {"role": "system", "content": system_prompt},
            *user_memory[user_id]
        ]

        model = "gpt-4o-mini"
        if is_premium:
            model = "gpt-4.1"

        response = client.chat.completions.create(
            model=model,
            messages=messages,
            temperature=0.9,
            max_tokens=500
        )

        reply = response.choices[0].message.content

        user_memory[user_id].append(
            {"role": "assistant", "content": reply}
        )

        if is_premium:
            reply = "💎 PREMIUM AI\n\n" + reply

        await update.message.reply_text(reply)

    except Exception as e:
        await update.message.reply_text(f"⚠️ Error:\n{e}")

# ==========================================
# VOICE MESSAGE HANDLER (WHISPER)
# ==========================================

async def voice_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):

    user_id = update.message.from_user.id

    await context.bot.send_chat_action(
        chat_id=update.effective_chat.id,
        action=ChatAction.TYPING
    )

    voice = update.message.voice

    file = await context.bot.get_file(voice.file_id)

    audio_path = f"{user_id}.ogg"

    await file.download_to_drive(audio_path)

    try:

        # Whisper transcription
        with open(audio_path, "rb") as audio_file:

            transcript = client.audio.transcriptions.create(
                model="whisper-1",
                file=audio_file
            )

        text = transcript.text

        await update.message.reply_text(
            f"🎙 Voice text:\n\n{text}"
        )

        mode = context.user_data.get("mode", "regular")
        is_premium = user_id in premium_users

        if user_id not in user_memory:
            user_memory[user_id] = []

        user_memory[user_id].append(
            {"role": "user", "content": text}
        )

        user_memory[user_id] = user_memory[user_id][-10:]

        system_prompt = build_system_prompt(mode, is_premium)

        messages = [
            {"role": "system", "content": system_prompt},
            *user_memory[user_id]
        ]

        model = "gpt-4o-mini"
        if is_premium:
            model = "gpt-4.1"

        response = client.chat.completions.create(
            model=model,
            messages=messages,
            temperature=0.9,
            max_tokens=500
        )

        reply = response.choices[0].message.content

        user_memory[user_id].append(
            {"role": "assistant", "content": reply}
        )

        await update.message.reply_text(reply)

    except Exception as e:
        await update.message.reply_text(f"⚠️ Voice Error:\n{e}")

    finally:
        if os.path.exists(audio_path):
            os.remove(audio_path)

# ==========================================
# PREMIUM COMMAND (SIMPLE)
# ==========================================

async def premium(update: Update, context: ContextTypes.DEFAULT_TYPE):

    await update.message.reply_text(
        "💎 Premium gives better AI replies, emotional intelligence, and faster responses."
    )

# ==========================================
# APP SETUP
# ==========================================

app = ApplicationBuilder().token(BOT_TOKEN).build()

app.add_handler(CommandHandler("start", start))
app.add_handler(CommandHandler("premium", premium))

app.add_handler(CallbackQueryHandler(button_handler))

app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_message))

app.add_handler(MessageHandler(filters.VOICE, voice_handler))

print("Bot is running...")

app.run_polling()
