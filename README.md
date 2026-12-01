# myconfig

Rules and skills that make AI coding agents work like careful engineers. They check facts before agreeing with you, stick to what you asked for, and test their own work.

## What's inside

- **`AGENTS.md`**: the rules your agent follows in every project.
- **`skills/brainstorming`**: turns a rough idea into a clear design before any code is written.
- **`skills/writing-plans`**: breaks a design into small, step-by-step tasks.
- **`skills/pr`**: writes clear pull request titles and descriptions.

## How to use it

1. Copy `AGENTS.md` into the root of your project.
2. Copy the skill folders you want into your agent's skills folder. For Claude Code, that's `.claude/skills/` in your project, or `~/.claude/skills/` to use them in every project.
3. **Claude Code only:** create a `CLAUDE.md` file in your project root containing this one line, so the rules get loaded:

   ```
   @AGENTS.md
   ```

That's it. Your agent picks up the rules and skills the next time you start it.

The brainstorming skill can show designs in your browser. That part needs [Node.js](https://nodejs.org).

## Credits

`brainstorming` and `writing-plans` come from [Superpowers](https://github.com/obra/superpowers) by Jesse Vincent, under the MIT license.

## License

[MIT](LICENSE)
