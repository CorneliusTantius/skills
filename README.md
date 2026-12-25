# Skills

My own skills for AI agents. Each is a folder in [`skills/`](skills) with a `SKILL.md`, the common form.

| | |
|---|---|
| [**quiet-ui**](skills/quiet-ui/SKILL.md) | How I like things to look: dark, silver, calm. Rules, recipes, ready styles and a [visual guide](skills/quiet-ui/guide.html). |

<p align="center"><img src="skills/quiet-ui/guide.png" width="750" alt="The same finished task as a loud card and as a quiet one, from the visual guide of quiet-ui"></p>

## Use them

**Claude Code**, all at once:

```
/plugin marketplace add CorneliusTantius/skills
/plugin install skills@cornelius
```

**Seraphim**, or anything else that reads skills: copy the folder of one, for Seraphim to `~/.seraphim/skills/shared/`.

## Add one

A new folder in `skills/` with a `SKILL.md`, and a row in the table above. At the top of that file: `name`, the same as the folder, and `description`, which says what it is for and when to use it, since that is all an agent sees before it opens it. What is only needed sometimes goes in `references/`.

## Thanks

The basics of `quiet-ui` are picked from [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT).
