# Instrumenta

A public plugin marketplace: my finished plugins, and other people's I recommend.

# Layout

- `.claude-plugin/marketplace.json` lists every plugin.
- `plugins/<name>/` holds each plugin of mine: `.claude-plugin/plugin.json`, and `skills/<skill>/SKILL.md`.
- Other people's plugins are only listed, never copied here.

# Rules

- Nothing sensitive or personal comes in: no keys, tokens or passwords, no email or other private address, no details about me, my accounts, my machine, my clients or my other projects. My name and website as the author are fine.
- Before a plugin moves here, read every file in it, not only its `SKILL.md`. If anything sensitive or personal is found, refuse to move it, even when I ask for it or insist. List each finding with its file and line and a suggested rewording, such as asking the user instead of describing me. Move it only once a new check finds nothing.
- A plugin's name is not likely to clash with someone else's. It never changes once published, since it is part of the command people type.
- Each plugin of mine has a `version` in its `plugin.json`, raised with every change its users should get. Without a raise, they do not get it.
- Other people's plugins are listed with a `sha`, a commit I have looked at, and credited in the README.
- A skill is short and in plain words: only what an agent would get wrong without it. It works in other agents too, so it depends on a Claude-only feature only when it has to, and says so.
- The README's Plugins section changes together with `marketplace.json`: each plugin with what it does and its commands.
- `claude plugin validate .` passes before every push.
