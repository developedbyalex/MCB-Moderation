# MCB Moderation Bot

A Discord moderation bot for the r/MinecraftBuddies server.

## Features

- Warning system with context menu integration
- Configurable warning reasons
- Staff-only commands
- Warning tracking (TODO)

## Setup

1. Clone this repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure the bot in `config.yml`:
   - Replace `your_bot_token_here` with your Discord bot token
   - Replace `your_client_id_here` with your bot's client ID
   - Replace `your_guild_id_here` with your server's ID
   - Replace `your_staff_role_id_here` with your staff role ID
   - Adjust warning reasons and maximum warnings as needed

4. Start the bot:
   ```bash
   npm start
   ```

## Usage

### Warning Users

There are two ways to warn users:

1. Using the slash command `/warn @user`
2. Right-click on a user's message → Apps → "Warn User"

The bot will show a confirmation embed with a dropdown menu of warning reasons. Staff members can select a predefined reason or choose "Other" to enter a custom reason.

## Development

To run the bot in development mode with auto-restart:
```bash
npm run dev
```

## License

MIT 