# prompt-master (vendored skill)

Prompt-engineering skill vendored into this repository so it is available to
Claude Code sessions working on Vane.

- **Upstream:** https://github.com/Milo-No1/prompt-master
- **Commit:** `d15eabbe5d2122eedc060bae8a771381e9873d1b`
- **Version:** 1.7.0 (per `SKILL.md` frontmatter)
- **License:** MIT — see `LICENSE` in this directory

Files are copied verbatim from upstream. To update, re-copy `SKILL.md` and
`references/` from the upstream repository and bump the commit hash above.

## Layout

```
.claude/skills/prompt-master/
├── SKILL.md                  # skill definition (auto-discovered by Claude Code)
├── references/
│   ├── templates.md          # template library (A–M)
│   └── patterns.md           # 37 credit-killing prompt patterns
├── LICENSE                   # upstream MIT license
└── README.md                 # this file
```

## Usage

The skill is discovered automatically from `.claude/skills/`. It activates only
when asked to write, fix, improve, or adapt a prompt for a specific AI tool; it
stays out of the way for ordinary coding and conversation.
