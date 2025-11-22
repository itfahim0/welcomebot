Welcomer Discord Bot — README

A friendly, configurable Discord welcome bot built with discord.js v14 (JavaScript).
This README gives you a full setup guide, usage examples, deployment tips, troubleshooting, and ideas for new features.

Features

Send welcome messages when a user joins.

Optional role assignment for new members.

Configurable welcome channel and message template (supports simple placeholders like {user}, {guild}).

Ready for both prefix-commands or slash-commands (examples included).

Lightweight, easy to extend.

Requirements

Node.js 18+ (recommended)

npm (or yarn)

A Discord bot token (from the Discord Developer Portal)

A server where you can invite the bot with appropriate permissions (Manage Roles / Send Messages / View Channels)

Quick start (local)

Clone the repo

git clone https://github.com/itfahim0/welcomebot.git
cd welcomebot


Install dependencies

npm install


Create a .env file (example below).

Start the bot

npm start


or (development)

node index.js

Example .env
# Discord app/bot
BOT_TOKEN=your_bot_token_here
CLIENT_ID=your_bot_application_client_id
GUILD_ID=optional_guild_id_for_dev_only

# Bot settings
PREFIX=!
WELCOME_CHANNEL_ID=123456789012345678
WELCOME_MESSAGE=Welcome {user} to {guild}! Please read the rules.
AUTO_ROLE_ID=987654321098765432   # optional: role to add to new members

How it works (core ideas)

The bot listens for guildMemberAdd to detect joins.

When a new member arrives, the bot resolves the welcome channel (by ID or name), fills a template message and sends it.

If configured, it assigns an AUTO_ROLE_ID to the new member.

Minimal example code (discord.js v14 — join handler)

Place this into your existing bot code (e.g. index.js or events/guildMemberAdd.js). Adjust structure to your project.

const { Client, GatewayIntentBits, Partials } = require('discord.js');
require('dotenv').config();

const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMembers,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent
  ],
  partials: [Partials.Channel] 
});

const WELCOME_CHANNEL_ID = process.env.WELCOME_CHANNEL_ID;
const WELCOME_MESSAGE = process.env.WELCOME_MESSAGE || 'Welcome {user} to {guild}!';

client.on('ready', () => {
  console.log(`Logged in as ${client.user.tag}`);
});

client.on('guildMemberAdd', async (member) => {
  try {
    const channel = member.guild.channels.cache.get(WELCOME_CHANNEL_ID) || member.guild.systemChannel;
    if (!channel) return console.warn('Welcome channel not found');

    const message = WELCOME_MESSAGE
      .replace('{user}', `<@${member.id}>`)
      .replace('{guild}', member.guild.name);

    await channel.send({ content: message });

    // Auto role
    if (process.env.AUTO_ROLE_ID) {
      const role = member.guild.roles.cache.get(process.env.AUTO_ROLE_ID);
      if (role) await member.roles.add(role).catch(console.error);
    }
  } catch (err) {
    console.error('Error in guildMemberAdd handler:', err);
  }
});

client.login(process.env.BOT_TOKEN);

Commands / Usage
Prefix-based commands (example)

!setwelcome #channel — set welcome channel (store in DB or file)

!setmessage Welcome {user} to {guild} — set the message template

!setautorole @Role — set auto-role

!testwelcome — test the welcome message in configured channel

Slash-commands (recommended for modern bots)

/welcome set-channel

/welcome set-message

/welcome set-autorole

/welcome test

If your repo currently uses message commands, you can add slash-commands using @discordjs/rest and discord-api-types to register commands.

Example placeholders you can support

{user} — user mention

{username} — username without mention

{guild} — server name

{membercount} — guild member count

Persisting config

Options:

Simple JSON file (for small single-server bots)

SQLite (local, lightweight)

MongoDB (for multi-server)

Redis (if you want fast ephemeral config)

Example: keep a config.json keyed by guild ID:

{
  "guildId123": {
    "welcomeChannelId": "111111111",
    "message": "Hello {user}!",
    "autoRoleId": "22222222"
  }
}

Permissions / Bot Invite URL

When generating an invite for testing or deployment, the bot will typically need:

Send Messages

Manage Roles (if auto-role)

View Channels

Embed Links (optional)

Use Slash Commands (applications.commands)

Example OAuth2 scopes & permissions:

Scopes: bot and applications.commands

Bot Permissions (bits): SEND_MESSAGES, MANAGE_ROLES, VIEW_CHANNEL, EMBED_LINKS, READ_MESSAGE_HISTORY

You can create an invite link in the Developer Portal or use a permission calculator (Discord docs).

Deployment
Using PM2 (recommended for simple production)
npm install -g pm2
pm2 start index.js --name welcomebot
pm2 save
pm2 startup

Docker (optional)

Create Dockerfile:

FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --production
COPY . .
CMD ["node", "index.js"]


Build and run:

docker build -t welcomebot .
docker run -d --env-file .env --name welcomebot welcomebot

Troubleshooting & Notes

Bot shows ready but guildMemberAdd not firing:

Ensure you enabled Server Members Intent in the Developer Portal and in your client:
GatewayIntentBits.GuildMembers

Auto-role fails:

Bot must be higher than the role to assign (role hierarchy).

Bot needs Manage Roles permission.

Welcome channel ID undefined:

Check .env or persisted config. Use channel ID not channel name for reliability.

Slash commands not visible:

Register them with Discord (global commands can take up to 1 hour; guild commands appear instantly).

Rate limits:

Avoid sending too many messages at once; batch or queue if you have many joins.

Tests

!testwelcome command should send the configured message in the configured channel.

Invite the bot to a test server and simulate a new member (use a throwaway account) to confirm role assignment + message formatting.

Suggested improvements / Feature ideas

Rich embed support (customizable embed title, description, thumbnail, color).

Welcome images: create a welcome card (canvas) with member avatar and username.

Leave/goodbye messages with retention stats.

Welcome DM (optionally DM new members a resource/links message).

Reaction roles on join (send a message with reactions that assign roles).

Rate-limited bulk join handling (queue + cooldown).

Multi-language templates per guild (i18n).

Web dashboard to configure settings (Node + Express, or use an external dashboard).

Logging/moderation: log joins/leaves in a private channel.

If you want, I can generate:

the code for an embed-based welcome message,

the !setwelcome command implementation,

a small web dashboard mockup or API.

How you can extend this repo — developer prompts

Use these prompts when asking me to write code:

“Add !setwelcome and !setmessage commands that save settings in a JSON file and validate channel/role IDs.”

“Create a guildMemberAdd handler that sends an embed with the user’s avatar and a generated welcome image (canvas).”

“Add slash commands /welcome set-channel and /welcome test and register them for a guild.”

“Create a small Express dashboard for changing the welcome message and viewing logs.”

Contributing

Fork the repo

Create a feature branch (git checkout -b feature/awesome)

Commit changes and open a PR

Follow code style, add tests for major features, and keep changes modular

License

Choose a license (MIT recommended):

MIT License
Copyright (c) 2025 iT Fahim

Permission is hereby granted...

Contact / Support

If you want I can:

Write the README directly into your repository (PR).

Implement any feature from the “Suggested improvements” list.

Convert message commands to fully-fledged slash commands.

Add code samples specific to the repo structure you have.

Tell me which of the following you want next:

Full README file as README.md (ready-to-commit).

Implement !setwelcome, !testwelcome commands in JavaScript and show the code.

Add an embed-based welcome + canvas image generator.

Register slash commands and examples to your repo.

Pick a number (or say multiple) and I'll add it right away.
