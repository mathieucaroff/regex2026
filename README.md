# Regular Expressions — From Zero to Hero

A ~2h45 hands-on [Slidev](https://sli.dev) workshop on regular expressions, with 18 exercises and challenges.

## Run

```bash
npm install
npm run dev        # http://localhost:3030 — presenter mode at /presenter
npm run build      # static site in dist/
npm run export     # PDF (uses playwright-chromium)
```

## Structure

| Part | Content | Time |
|---|---|---|
| 0 | Why regex, tools (regex101…) | 10 min |
| 1 | Literals, classes, quantifiers, greedy/lazy, anchors | 35 min |
| 🏋️ | Exercises 1.1 – 1.5 | 15 min |
| 2 | Alternation, groups, back-references, search & replace | 25 min |
| 🏋️ | Exercises 2.1 – 2.5 | 15 min |
| ☕ | Break | 10 min |
| 3 | Lookarounds, flags, Unicode | 20 min |
| 🏋️ | Exercises 3.1 – 3.3 | 10 min |
| 4 | Flavors, JS / Python / Java / C#, grep & sed, ReDoS, good practices | 25 min |
| 🏆 | Final challenges, cheat sheet, Q&A | 20 min |

Each exercise slide has a **"Try it on regex101"** link (test data pre-loaded); the solution
and its own regex101 link appear on the next click.

## Components

- `<R101 regex="…" test="line 1\nline 2" flags="gm" subst="$1" flavor="pcre2" />` — link to regex101 with
  everything pre-filled (`\n` in `test` becomes a newline).
  Add `show-test` to also display the test data as a code block above the link
  (avoids repeating it in a separate code block).
- `<RegexPlayground pattern="…" flags="g" text="…" />` — live, editable regex tester inside a slide
  (JavaScript engine), shows matches and capture groups.

Tip: in `slides.md`, keep regexes inside backticks, code blocks or component attributes —
bare `$1 … $2` would be rendered as LaTeX and `<name>` as HTML.
