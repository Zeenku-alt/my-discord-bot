# my-discord-bot

const {
  Client,
  GatewayIntentBits
} = require("discord.js");

const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent
  ]
});

const PREFIX = "!";

client.once("ready", () => {
  console.log(`${client.user.tag} is online!`);
});

client.on("messageCreate", (message) => {
  if (message.author.bot) return;

  if (!message.content.startsWith(PREFIX)) return;

  const args = message.content.slice(PREFIX.length).trim().split(/ +/);
  const command = args.shift().toLowerCase();

  if (command === "help") {
    message.reply(`
📖 **Help Menu**

**Commands**
!help - Show this menu
!ping - Check bot latency
!hello - Say hello
    `);
  }

  if (command === "ping") {
    message.reply("🏓 Pong!");
  }

  if (command === "hello") {
    message.reply(`Hello ${message.author}! 👋`);
  }
});

client.login("MTUyNDA0MzY0NjY5MTgzNjEwNQ.G4tQVd._VKsmxtLCZ2zOlEyZOesTzDiRkpmibFBRUpaQU");
