# For developers

## About the bot

### Language
YourApps is written in typescript. It uses tsc to compile the typescript into the `out` folder, which is then run by nodejs.

### Framework
YourApps uses the sapphire framework and discord.js to interact with the discord API. All commands are slash commands, registered by the sapphire framework itself.

### Database
YourApps uses postgresql as it's database, and Prisma as an ORM to interact with it. All database schemas are in the file `prisma/schema.prisma`. Prisma is also used to handle database migrations.
