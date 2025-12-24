# Telegram Chatbot with OpenAI Integration

A Telegram bot that integrates with OpenAI's GPT-3.5-turbo model to provide intelligent conversational responses. The bot maintains conversation context and allows users to interact naturally through Telegram.

## Features

- 🤖 **AI-Powered Conversations**: Uses OpenAI's GPT-3.5-turbo model for intelligent responses
- 💬 **Context Awareness**: Maintains conversation context across messages
- 🧹 **Clear Command**: Reset conversation history with `/clear` command
- 📱 **Telegram Integration**: Seamless integration with Telegram messaging platform
- 🔒 **Secure**: Uses environment variables for API keys

## Prerequisites

- Python 3.7 or higher
- OpenAI API key
- Telegram Bot Token (obtain from [@BotFather](https://t.me/botfather))

## Installation

1. Clone the repository:
```bash
git clone https://github.com/ultronop592/Telegram-Chatbot.git
cd Telegram-Chatbot
```

2. Install the required dependencies:
```bash
pip install -r requirements.txt
```

3. Create a `.env` file in the root directory and add your API keys:
```
OpenAI_API_KEY=your_openai_api_key_here
TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
```

## Usage

Run the bot using:
```bash
python main.py
```

Once the bot is running, you can interact with it on Telegram by:
1. Finding your bot on Telegram (using the username you set with BotFather)
2. Sending `/start` to begin a conversation
3. Sending any message to get an AI-powered response
4. Using `/clear` to reset the conversation context
5. Using `/help` to see available commands

## Commands

- `/start` - Start the conversation with the bot
- `/help` - Display help menu with available commands
- `/clear` - Clear the previous conversation and context

## Project Structure

```
Telegram-Chatbot/
├── main.py              # Main bot implementation with OpenAI integration
├── requirements.txt     # Python dependencies
├── .gitignore          # Git ignore file
├── README.md           # Project documentation
└── research/
    └── echo_bot.py     # Simple echo bot (research/example code)
```

## Dependencies

- `aiogram` - Asynchronous Telegram Bot framework
- `openai==0.28` - OpenAI API client library
- `python-dotenv` - Environment variable management

## Configuration

The bot uses the following environment variables:
- `OpenAI_API_KEY`: Your OpenAI API key
- `TELEGRAM_BOT_TOKEN`: Your Telegram bot token

Make sure to keep your `.env` file secure and never commit it to version control.

## Notes

- The bot maintains conversation context using a `Reference` class that stores the previous response
- The default model used is `gpt-3.5-turbo`
- All user messages and bot responses are printed to the console for debugging

## Author

Created by Bappy

## License

This project is open source and available for use.

