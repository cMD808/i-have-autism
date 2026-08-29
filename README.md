# i-have-autism

Literal, direct, structured output. No figurative language. No ambiguity. No social performance.

Inspired by [i-have-adhd](https://github.com/ayghri/i-have-adhd) by [ayghri](https://github.com/ayghri).

## Install

Copy/paste into your CLI prompt:

```
Install the i-have-autism skill/plugin from https://github.com/your-username/i-have-autism, refer to the repo's AGENTS.md for instructions.
```

Or [check the installation instructions](INSTALL.md).

## What it does

A skill for your coding assistant that communicates using literal, explicit, structured language. Direct statements. Predictable format. No idioms. No hedging. No "Great question!"

## What changes

<table>
<tr>
<td width="50%">

### Before

> Great question! Let me think about this. Your auth flow has a few moving pieces: the middleware, the token verification, and the cookie handling. Looking at `src/auth.ts`, the `verifyToken` function (around lines 42-58) seems to be using an older `jsonwebtoken` API. One approach would be to update the package and rewrite that function. After making the change, you'd want to run the auth tests to confirm nothing breaks. By the way, you might also want to look at your dependency versions overall. Hope this helps! Let me know if you want to dig deeper.

</td>

<td width="50%">

### After

> **WHAT CHANGES:** Update `jsonwebtoken` package and rewrite `verifyToken()` function.
>
> **FILE:** `src/auth.ts`
>
> **CHANGE:** Lines 42-58. Replace the current `verifyToken` implementation with the updated version below.
>
> **TEST:** Run `npm test -- auth.spec.ts`
>
> **RESULT:** All 12 auth tests pass. Login endpoint returns 200 OK with valid token.
>
> **DEPENDENCY:** Run `npm install jsonwebtoken@9.2.0` first. Current version: 8.5.1. Version 9 removes the callback API.

</td>
</tr>
</table>

## The rules

10 rules. Full text in [SKILL.md](./skills/i-have-autism/SKILL.md).

1. Use literal language only — no metaphors, idioms, or figurative phrases.
2. State everything explicitly — no inference required from the reader.
3. Use consistent, predictable structure — same format every time.
4. Number all multi-step tasks — one bounded action per step.
5. Provide exact, specific values — no "a few," "some," "several."
6. Separate topics with clear boundaries — headers, sections, no mixing.
7. State cause and effect explicitly — what, why, how to fix.
8. Do not ask "do you want me to..." — state what will happen.
9. Use consistent formatting for code references — backticks, line numbers, full paths.
10. No social pleasantries — no "Great question!", no "Hope this helps!"

## Credits

Inspired by [i-have-adhd](https://github.com/ayghri/i-have-adhd) by [ayghri](https://github.com/ayghri). Adapted for autistic communication preferences: literal language, explicit structure, no figurative speech.

Based on autism communication research including:
- *Unmasking Autism* by Devon Price
- *The Reason I Jump* by Naoki Higashida
- *Thinking in Pictures* by Temple Grandin
- Autism self-advocacy community guidelines on clear communication

## License

MIT.
