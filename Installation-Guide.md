Challonge-Snap is a self-hosted bot. You will need a machine (Local PC, VPS, or Raspberry Pi) to keep it online.

## Prerequisites

1. **Python 3.14+:** The bot utilizes features from the latest Python versions
2. **Discord Bot Token:** Created via the [Discord Developer Portal](https://discord.com/developers/applications)

<br>

**Optional:**
1. **Challonge API Key:** Found in your [Challonge Developer Settings](https://challonge.com/settings/developer) (Required for auto-update feature)

## Setup Steps

1. **Clone the Repository**
```Bash
git clone https://github.com/JuneMinazuki/Challonge-Snap.git
cd Challonge-Snap
```

2. **Install Dependencies**
```Bash
pip install -r requirements.txt
```

3. **Environment Configuration Create a file named `.env` in the root folder:**
```Code snippet
DISCORD_BOT_TOKEN=your_discord_token_here
CHALLONGE_API_KEY=your_challonge_api_key_here
```

4. Launch the Bot
```Bash
python main.py
```