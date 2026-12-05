# Global instructions

## Git commit attribution

Every commit message you author must end with this trailer, as the final line,
separated from the body by one blank line:

```
Assisted-by: <Model Display Name> via opencode <email>
```

- `<Model Display Name>` is the display name of the model running the current
  session, exactly as reported in the environment context (e.g. `Gpt 6 Luna`,
  `DeepSeek V4.1 Flash`, `GLM 5.3`). Never use the raw model ID.
- `<email>` is the no-reply address for that model's vendor, using the mapping
  below.

| Model display name | email                  |
| ------------------ | ---------------------- |
| `Gpt ...`          | `noreply@openai.com`   |
| `Codex ...`        | `noreply@openai.com`   |
| `GLM ...`          | `noreply@z.ai`         |
| `DeepSeek ...`     | `noreply@deepseek.com` |
| `Claude ...`       | `noreply@anthropic.com` |
| `Anthropic ...`    | `noreply@anthropic.com` |

If the model does not match a row, derive the vendor from the model ID's
organization segment and use `noreply@<vendor-domain>`; if that is not
verifiable, use `noreply@opencode.ai`. Do not guess silently, mention the
chosen address in your summary.

When using `git commit -m`, pass the trailer as a second `-m` so Git inserts the
blank line:

```sh
git commit -m "Subject line" -m "Assisted-by: Gpt 6 Luna via opencode <noreply@openai.com>"
```

Do not add the trailer to commits you did not author, do not modify or duplicate
an existing `Assisted-by` trailer, and do not add any other attribution
(`Signed-off-by`, `Co-authored-by`, emoji footers, or "Generated with" lines)
unless the user explicitly asks.
