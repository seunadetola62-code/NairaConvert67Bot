import os
import logging
import requests
from telegram import Update
from telegram.ext import (
    Application,
    CommandHandler,
    MessageHandler,
    ContextTypes,
    filters,
)

logging.basicConfig(
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    level=logging.INFO,
)
logger = logging.getLogger(__name__)

BOT_TOKEN = os.environ.get("BOT_TOKEN")
RATE_API_URL = "https://open.er-api.com/v6/latest/{base}"

POPULAR_CURRENCIES = ["USD", "GBP", "EUR", "CAD", "AUD", "CNY", "ZAR", "GHS"]


def get_rate_to_naira(base_currency: str):
    """Fetch exchange rate for base_currency -> NGN using a free, keyless API."""
    base_currency = base_currency.upper().strip()
    try:
        resp = requests.get(RATE_API_URL.format(base=base_currency), timeout=10)
        data = resp.json()
        if data.get("result") != "success":
            return None
        rates = data.get("rates", {})
        return rates.get("NGN")
    except Exception as e:
        logger.error(f"Error fetching rate: {e}")
        return None


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = (
        "👋 Welcome to Naira Convert Bot!\n\n"
        "Send me a message like:\n"
        "  50 USD\n"
        "  100 GBP\n"
        "  1 EUR\n\n"
        "And I'll convert it to Naira (₦) using live exchange rates.\n\n"
        "Type /rates to see current rates for popular currencies."
    )
    await update.message.reply_text(text)


async def rates(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Fetching current rates... ⏳")
    lines = []
    for cur in POPULAR_CURRENCIES:
        rate = get_rate_to_naira(cur)
        if rate:
            lines.append(f"1 {cur} = ₦{rate:,.2f}")
        else:
            lines.append(f"1 {cur} = (unavailable)")
    await update.message.reply_text("\n".join(lines))


async def convert(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = update.message.text.strip()
    parts = text.split()

    if len(parts) != 2:
        await update.message.reply_text(
            "Please send in the format: <amount> <currency>\nExample: 50 USD"
        )
        return

    amount_str, currency = parts
    try:
        amount = float(amount_str)
    except ValueError:
        await update.message.reply_text(
            "That doesn't look like a valid amount. Try: 50 USD"
        )
        return

    rate = get_rate_to_naira(currency)
    if rate is None:
        await update.message.reply_text(
            f"Sorry, I couldn't find a rate for '{currency.upper()}'. "
            "Make sure you're using a valid currency code, e.g. USD, GBP, EUR."
        )
        return

    result = amount * rate
    await update.message.reply_text(
        f"💱 {amount:,.2f} {currency.upper()} = ₦{result:,.2f}"
    )


def main():
    if not BOT_TOKEN:
        raise RuntimeError(
            "BOT_TOKEN environment variable not set. "
            "Set it in Railway's Variables tab."
        )

    app = Application.builder().token(BOT_TOKEN).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("rates", rates))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, convert))

    logger.info("Bot starting...")
    app.run_polling(allowed_updates=Update.ALL_TYPES)


if __name__ == "__main__":
    main()
