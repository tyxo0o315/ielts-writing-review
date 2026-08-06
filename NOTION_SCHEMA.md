# Notion Schema

This skill expects a personal IELTS question bank in Notion. The exact page titles can be changed, but the skill instructions need enough structure to find each task and write feedback back to the right page.

## Minimum Page Shape

```text
IELTS question bank
└── Cambridge 15
    ├── 15-1
    │   ├── Task 1 prompt text
    │   └── Task 1 chart image
    └── 15-2
        └── Task 2 prompt text
```

## Required Fields or Blocks

- A stable book/test identifier, for example `15-1` or `16-2`.
- The full prompt text.
- A chart image for Task 1 when the task depends on visual data.
- A writable area where Claude Code can append review blocks.

## Demo With Redacted Content

```text
15-1
Task 1
The chart below shows [redacted Cambridge prompt].
[image block: local or Notion-hosted chart]

15-2
Task 2
Some people believe that [redacted Cambridge prompt].
```

The repository does not distribute Cambridge IELTS question text or images. Use your own legally obtained materials in your private Notion workspace.

## Common Failure Modes

- Page titles do not match the test identifier used in the prompt.
- Task 1 has prompt text but no chart image, causing incomplete visual analysis.
- The Notion integration lacks permission to read child pages or append review blocks.
- A custom Notion structure is used, but `SKILL.md` has not been updated to describe that structure.
