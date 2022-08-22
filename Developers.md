# For developers

## About the bot

### Language
YourApps is written in typescript. It uses tsc to compile the typescript into the `out` folder, which is then run by nodejs.

### Framework
YourApps uses the sapphire framework and discord.js to interact with the discord API. All commands are slash commands, registered by the sapphire framework itself.

### Database
YourApps uses postgresql as it's database, and Prisma as an ORM to interact with it. All database schemas are in the file `prisma/schema.prisma`. Prisma is also used to handle database migrations.

## Code structure

### File structure
- `prisma` A folder containing everything prisma related, like schemas and migrations.
- `src` The folder containing all the bot's actual source code
  - `commands` The actual commands of the bot, loaded and registered by sapphire. All commands are in a subdirectory grouping them into categories, for better organization. These command files should be all camelCase, and named the same as the command (`ping.ts` or `help.ts`)
  - `modules` A folder containing the modules of the bot (more info below)
  - `structures` A folder containing different structures like the ModuleStore that are used throughout the bot

### Module system
In order to keep the code organized, almost all functionality that is not a command is put into a 'module'. Modules are automatically loaded and initialized by `@sapphire/pieces`, just like commands are, so all you need to do is write the module class and then fetch it using pieces. The traditional way of fetching them is by using the `container`, like so:
```ts
import { container } from "@sapphire/pieces";
import type { ExampleModule } from "../../modules/example.ts";
// ...
const module = container.stores.get("modules").get("example-module") as ExampleModule
```

However, there is also a simple dependency injection system made using typescript decorators, which can be used like so:
```ts
import { ModuleInjection } from "../../modules/utils/devUtils.ts";
import type { ExampleModule } from "../../modules/example.ts";

@ApplyOptions(/* ... */)
@ModuleInjection({
    moduleName: "example-module",
    propertyName: "exampleModule"
})
export class ExampleCommand extends Command {
    declare exampleModule: ExampleModule;

    // ...
}
```