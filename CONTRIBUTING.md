# Contributing

Thanks for your interest in contributing prompts! Here's how to add yours.

## Prompt Format

Every prompt lives in `prompts/` as its own Markdown file. Follow this structure:

```markdown
# Prompt Name

**Category:** (ideation | technical | polishing | workflow | testing)
**Tags:** comma, separated, tags
**Version:** x.y.z

## Description

One-liner explaining what the prompt does.

## When to Use

- Bullet list of scenarios

## The Prompt

\```
The actual prompt text with [INSERT ...] placeholders.
\```

## Tips

- Usage tips and advice

## Example (optional)

Show a sample seed and what kind of output to expect.
```

## Submitting

1. Fork the repo
2. Create a branch (`git checkout -b add-my-prompt`)
3. Add your prompt file to `prompts/`
4. Update the prompt table in `README.md`
5. Open a PR with a brief description of what the prompt does and why it's useful

## Guidelines

- **One prompt per file** -- keep them focused
- **Include `[INSERT ...]` placeholders** -- make it clear where users plug in their context
- **Be specific** -- vague prompts produce vague output
- **Test it** -- run your prompt at least a few times before submitting to make sure it produces consistently good results
- **No filler** -- every sentence should earn its place
