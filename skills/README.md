# Skills

`purria-skills/` is a git submodule pointing to [ccalebcarter/purria-skills](https://github.com/ccalebcarter/purria-skills).

Grok discovers skills via the symlink at `../.claude/skills`.

**Initialize after clone:**

```bash
git submodule update --init --recursive
```

**Update to latest:**

```bash
git submodule update --remote skills/purria-skills
```