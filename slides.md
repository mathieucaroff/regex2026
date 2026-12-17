---
theme: default
title: Regular Expressions — From Zero to Hero
info: |
  A 2h30–3h hands-on workshop on regular expressions, with exercises.
  Links open regex101.com with the exercise pre-loaded.
class: text-center
transition: slide-left
colorSchema: light
drawings:
  persist: false
---

# Regular Expressions

## From zero to hero

<div class="mt-8 text-xl opacity-80">

`/^(?<skill>regex)+$/`

</div>

<div class="mt-12 opacity-60">
A hands-on workshop · ~2h45 · bring a laptop
</div>

<!--
Welcome. Ask the room: who has used a regex this week? Who copy-pasted one from StackOverflow without understanding it? That's our starting point.
-->

---

# Agenda

| # | Part | Time |
|---|------|------|
| 0 | Why regex? Tools | 10 min |
| 1 | The basics: literals, classes, quantifiers, anchors | 35 min |
| 🏋️ | **Exercises 1** | 15 min |
| 2 | Groups, alternation, back-references, search & replace | 25 min |
| 🏋️ | **Exercises 2** | 15 min |
| ☕ | Break | 10 min |
| 3 | Lookarounds, flags, Unicode | 20 min |
| 🏋️ | **Exercises 3** | 10 min |
| 4 | Regex in the real world: flavors, languages, CLI, performance, good practices | 25 min |
| 🏆 | **Final challenges** + Q&A | 20 min |

<!--
Total ≈ 2h45. Parts can be shortened by skipping the "bonus" questions of the exercises.
-->

---
layout: section
---

# Part 0
## Why regular expressions?

---

# What is a regular expression?

A **pattern** describing a set of strings — a tiny language to **search**, **validate**, **extract** and **replace** text.

```text
\b\d{4}-\d{2}-\d{2}\b       →   any ISO date like 2026-12-17
```

<v-clicks>

- **Search**: find every TODO in a codebase, every error in a log
- **Validate**: is this a postal code? an identifier? a version number?
- **Extract**: get the IP, URL and status code out of an access log
- **Replace / refactor**: rename, reformat dates, convert `snake_case` → `camelCase`
- **Split / tokenize**: break a line on commas, semicolons *or* tabs

</v-clicks>

<v-click>

> "Some people, when confronted with a problem, think 'I know, I'll use regular expressions.' Now they have two problems." — *Jamie Zawinski, 1997*

We'll learn to have **one** problem. 😉

</v-click>

---

# Where you'll meet them

<div class="grid grid-cols-2 gap-8">
<div>

**Every language**

- JavaScript, TypeScript
- Python, Java, C#, Go, Rust, PHP, Ruby…
- SQL (`REGEXP_LIKE`, `~` in PostgreSQL)

**Every tool**

- `grep`, `sed`, `awk`, `ripgrep`, `find -regex`
- VS Code / JetBrains find & replace (`Alt+R` / `.*`)
- Log tools: Splunk, Kibana, Grafana Loki

</div>
<div>

**Every config**

- `.gitignore`-like rules, CI path filters
- nginx / Apache `location ~ ...`, rewrite rules
- Input validation (HTML `pattern=""`, schemas)
- Linters, code owners, routers…

**A little history**

- 1951 — Kleene: *regular events*
- 1968 — Ken Thompson puts them in an editor
- 1973 — `grep` (*g/re/p*)
- 1987 — Perl makes them mainstream
- 1997 — PCRE: "Perl-compatible" everywhere

</div>
</div>

---

# Your toolbox

<div class="grid grid-cols-2 gap-6">
<div>

**Test & debug**

- 🥇 [regex101.com](https://regex101.com) — explanation, match info, **debugger**, flavors, substitution, unit tests, code generator
- [regexr.com](https://regexr.com) — nice cheat-sheet & community patterns
- [debuggex.com](https://www.debuggex.com) — visual + live

**Visualize**

- [regexper.com](https://regexper.com) — railroad diagrams
- [regex-vis.com](https://regex-vis.com) — editable graph

</div>
<div>

**Learn & play**

- [regexone.com](https://regexone.com) — interactive lessons
- [regexlearn.com](https://regexlearn.com) — step-by-step
- [regexcrossword.com](https://regexcrossword.com) — puzzles 🧩
- [alf.nu/RegexGolf](https://alf.nu/RegexGolf) — shortest regex wins ⛳

**Reference**

- [regular-expressions.info](https://www.regular-expressions.info)
- MDN — *Regular expressions* guide
- Python `re` docs

</div>
</div>

---

# regex101 in 60 seconds

<div class="grid grid-cols-2 gap-6">
<div>

1. Pick the **flavor** (left): PCRE2, JavaScript, Python, Java, .NET, Go, Rust
2. Type the **regex** (top) and **flags** (right of the regex)
3. Paste the **test string**
4. Read the **explanation** (top right) ← your best teacher
5. Inspect **match information** (groups!)
6. Open **Substitution** to test a replace
7. `Tools → Debugger` to watch the engine backtrack

</div>
<div>

Every exercise in this deck has a link like this one:

<R101 regex="a.*b" test="xx a123b yy\naxxxxb\nno match here" />

It opens regex101 with the **test data pre-loaded**.

<br>

And in some slides we have a **live playground** (JavaScript flavor) — edit it during the talk:

<RegexPlayground pattern="a.*b" text="xx a123b yy\naxxxxb\nno match here" />

</div>
</div>

---
layout: section
---

# Part 1
## The basics

---

# Literals

Most characters simply **match themselves**.

<RegexPlayground pattern="cat" text="The cat scattered the catalog.\nCAT? Cat! concatenate" />

<v-clicks>

- A regex finds matches **anywhere** in the text (not whole words!) → `cat` matches in *scattered*, *catalog*, *concatenate*
- It's **case-sensitive** by default → `CAT` and `Cat` don't match (until the `i` flag)
- The `g` flag = find **all** matches, not just the first one

</v-clicks>

---

# Metacharacters — the special ones

These 14 characters have a special meaning:

<div class="text-3xl text-center my-6 font-mono">

`.` `^` `$` `*` `+` `?` `(` `)` `[` `]` `{` `}` `|` `\`

</div>

To match them **literally**, escape them with a backslash:

| You want | Write |
|---|---|
| a literal dot `.` | `\.` |
| a literal `$` | `\$` |
| `1+1=2` | `1\+1=2` |
| `C:\temp` | `C:\\temp` |
| `(yes)` | `\(yes\)` |

<v-click>

⚠️ Escaping a character that doesn't need it is *usually* harmless (`\-`, `\/`) — but **not always** (`\d`, `\b`, `\w` mean something!).

</v-click>

---

# The dot `.` — any character

`.` matches **any single character except a newline** (`\n`).

<RegexPlayground pattern="h.t" text="hat hot hit hht htt h t h.t\nht heat h\nt" />

<v-clicks>

- `h.t` = "h, then *one* character, then t"
- Does **not** match `heat` (two chars) nor `h⏎t` (newline)
- With the `s` flag (*dotAll*), `.` matches newlines too
- 🪤 Classic bug: `192.168.1.1` as a regex also matches `192x168y1z1` → write `192\.168\.1\.1`

</v-clicks>

---

# Character classes `[...]`

Match **one** character from a set.

| Pattern | Matches |
|---|---|
| `[aeiou]` | one vowel |
| `[0-9]` | one digit |
| `[a-zA-Z]` | one ASCII letter |
| `[a-z0-9_-]` | lowercase, digit, `_` or `-` (put `-` first/last) |
| `[^0-9]` | one character that is **not** a digit (`^` *inside* = negation) (this includes newlines) |
| `[.$*]` | a literal `.` `$` or `*` (most metachars are literal inside `[]`) |

<RegexPlayground pattern="gr[ae]y" text="gray grey griy graey GREY" />

<!--
Inside a class, only ] \ ^ - are special (and only in some positions).
-->

---

# Shorthand classes

| Shorthand | Meaning | Equivalent (ASCII) |
|---|---|---|
| `\d` | digit | `[0-9]` |
| `\w` | "word" character | `[A-Za-z0-9_]` |
| `\s` | whitespace | `[ \t\r\n\f\v]` |
| `\D` `\W` `\S` | the **negation** of each | `[^0-9]`, … |
| `.` | anything but newline | `[^\n]` |

<v-click>

Tricks:

- `[\s\S]` or `[\d\D]` = **really** any character (incl. newline) — common in JavaScript
- They combine inside a class: `[\d.,]` = a digit, a dot or a comma
- POSIX tools (`grep`, `sed`) use `[[:digit:]]`, `[[:alpha:]]`, `[[:space:]]`…
- With Unicode modes, `\d` / `\w` may also match `٣` or `é` (language-dependent!)

</v-click>

---

# Quantifiers — how many?

| Quantifier | Meaning |
|---|---|
| `*` | 0 or more |
| `+` | 1 or more |
| `?` | 0 or 1 (optional) |
| `{3}` | exactly 3 |
| `{2,5}` | between 2 and 5 |
| `{2,}` | 2 or more |

A quantifier applies to the **preceding element only**: `ab+` = `a` then one or more `b`.

<RegexPlayground pattern="colou?r|\d{2,4}" text="color colour colouur\n7 42 2026 123 456" />

---

# Quantifiers in action

```text
\d+            one or more digits                 42, 2026, 7
-?\d+          optionally negative integer        -3, 15
\d+\.\d{2}     a price with 2 decimals            19.99
https?://      http:// or https://
\w+@\w+\.\w+   a (naive!) email                   bob@mail.com
[A-Z]{2}-\d{3}-[A-Z]{2}   French plate            AB-123-CD
```

<RegexPlayground pattern="[A-Z]{2}-\d{3}-[A-Z]{2}" text="Plates: AB-123-CD, ab-123-cd, ZZ-9999-ZZ, XY-001-ZT" />

---

# Greedy vs lazy

Quantifiers are **greedy**: they eat as much as possible, then give back (backtrack) if needed.

<RegexPlayground pattern="<.+>" text="<b>bold</b> and <i>italic</i>" />

<v-clicks>

- `<.+>` matches the **whole line** — from the first `<` to the *last* `>` 😱
- Add `?` to make it **lazy** (as little as possible): `<.+?>` → `<b>`, `</b>`, `<i>`, `</i>`
- Lazy versions: `*?` `+?` `??` `{2,5}?`
- Often better: a **negated class** → `<[^>]+>` — faster and clearer intent

</v-clicks>

<!--
Live: change the pattern to <.+?> then to <[^>]+>.
-->

---

# How the engine works (simplified)

Most engines (PCRE, JS, Python, Java, .NET) are **backtracking** engines:

```text
Regex:  <.+>         Text: <b>bold</b>

1. '<' matches '<'
2. '.+' grabs everything: "b>bold</b>"   (greedy!)
3. '>' fails at end of string → give back one char → '>' matches!
   Match = "<b>bold</b>"
```

<v-clicks>

- The engine tries each **starting position** left to right; the **first** position that works wins
- At each choice point (quantifier, alternation), it remembers where to come back
- 👉 regex101 → *Tools → Regex Debugger* shows each step

</v-clicks>

<v-click>

<R101 regex="<.+>" test="<b>bold</b> and <i>italic</i>" label="See the steps on regex101 (Debugger)" />

</v-click>

---

# Anchors — positions, not characters

| Anchor | Matches the position… |
|---|---|
| `^` | at the start of the string (or of each **line** with `m`) |
| `$` | at the end of the string (or of each **line** with `m`) |
| `\b` | at a **word boundary** (between `\w` and `\W`) |
| `\B` | not at a word boundary |
| `\A`, `\z` | very start / very end of string (PCRE, Python `\Z`, Java, .NET, Ruby) |

<RegexPlayground pattern="\bcat\b" text="The cat scattered the catalog. cat!" />

<v-click>

- Anchors are **zero-width**: they consume no characters
- Validation **must** be anchored: `\d{5}` matches inside `abc123456xyz`; `^\d{5}$` doesn't

</v-click>

---

# `^` and `$` with the multiline flag

<div class="grid grid-cols-2 gap-6">
<div>

Without `m`: the **whole input** is one string

```text
/^\w+$/      on "foo\nbar"  → no match
```

With `m`: `^` and `$` work **per line**

```text
/^\w+$/m     on "foo\nbar"  → foo, bar
```

</div>
<div>

<RegexPlayground pattern="^\d+$" flags="gm" text="123\n45a\n6789\n 10" />

Remove the `m` flag → 0 match.

</div>
</div>

<v-click>

🪤 In many flavors `$` also matches **before a final `\n`**: `^\d+$` accepts `"123\n"` in Python/PCRE/Java. Use `\z` (or Python `re.fullmatch`) for strict validation.

</v-click>

---

# Summary of part 1

<div class="grid grid-cols-3 gap-4 text-sm">
<div>

**Characters**

| | |
|---|---|
| `abc` | literal |
| `.` | any (but `\n`) |
| `\.` | a literal dot |
| `[abc]` | one of |
| `[^abc]` | none of |
| `[a-z]` | range |

</div>
<div>

**Shorthands**

| | |
|---|---|
| `\d` `\D` | digit / not |
| `\w` `\W` | word / not |
| `\s` `\S` | space / not |
| `\t` `\n` | tab / newline |

</div>
<div>

**Quantifiers & anchors**

| | |
|---|---|
| `*` `+` `?` | 0+ / 1+ / 0-1 |
| `{n,m}` | n to m |
| `*?` `+?` | lazy |
| `^` `$` | start / end |
| `\b` | word boundary |

</div>
</div>

---
layout: section
---

# 🏋️ Exercises 1
## 15 minutes — open each link, write the regex

---

# Exercise 1.1 — Hex colors

Find all **hex colors** `#RRGGBB`: `#` followed by exactly **6** hex digits.

<div class="grid grid-cols-2 gap-6">
<div>

<R101 show-test test="✅ Should match\n#1e90ff\n#ABCDEF\n#C0FFEE\n#a1B2c3\ncolor: #000000;\n❌ Should NOT match\n#fff        ← 3 digits\n#12345      ← 5 digits\n#1234567    ← 7 digits\n#abcd       ← 4 digits\n#EEFFGG     ← g is not hex\n#12g456     ← g is not hex\n# fff       ← space after #\nfff000      ← no #" />

</div>
<div>

<v-click>

**Solution**

```text
#[0-9a-fA-F]{6}\b
#[0-9a-f]{6}\b        + flag i    same, shorter
```

Why `\b`? Without it, `#1234567` would match its first 6 digits.

Note: CSS also accepts `#RGB`, `#RGBA` and `#RRGGBBAA` — out of scope here.

<R101 regex="#[0-9a-f]{6}\b" flags="gmi" test="✅ Should match\n#1e90ff\n#ABCDEF\n#C0FFEE\n#a1B2c3\ncolor: #000000;\n❌ Should NOT match\n#fff        ← 3 digits\n#12345      ← 5 digits\n#1234567    ← 7 digits\n#abcd       ← 4 digits\n#ggg        ← g is not hex\n#12g456     ← g is not hex\n# fff       ← space after #\nfff000      ← no #" label="Solution" />

</v-click>

</div>
</div>

---

# Exercise 1.2 — Identifiers

Match the lines that are **valid identifiers**: a letter or `_`, followed by letters, digits or `_`. The **whole line** must be an identifier.

<div class="grid grid-cols-2 gap-6">
<div>

<R101 show-test test="✅ Should match\nfoo\n_bar42\nx\ncamelCase\nMAX_SIZE\n❌ Should NOT match\n42abc\nmy-var\nhas space\n$price\ncafé" />

</div>
<div>

<v-click>

**Solution** (flags `gm`)

```text
^[A-Za-z_]\w*$
```

Without `^…$` you'd match parts of `42abc` and `my-var`!

`café`: `é` is not in `\w` (ASCII) — see *Unicode* in part 3.

<R101 regex="^[A-Za-z_]\w*$" test="✅ Should match\nfoo\n_bar42\nx\ncamelCase\nMAX_SIZE\n❌ Should NOT match\n42abc\nmy-var\nhas space\n$price\ncafé" label="Solution" />

</v-click>

</div>
</div>

---

# Exercise 1.3 — Four-letter words & numbers

<div class="grid grid-cols-2 gap-6">
<div>

**a)** Find all words of **exactly 4 letters**.

<R101 show-test test="✅ Should match\nThis code runs fast\nKeep your test data\nJava, Ruby, Perl\n❌ Should NOT match\na cat on the mat\nRegular expressions everywhere\npizza42 R2D2 x86_64" />

<v-click>

```text
\b[a-zA-Z]{4}\b
```

<R101 regex="\b[a-zA-Z]{4}\b" test="✅ Should match\nThis code runs fast\nKeep your test data\nJava, Ruby, Perl\n❌ Should NOT match\na cat on the mat\nRegular expressions everywhere\npizza42 R2D2 x86_64" label="Solution a" />

</v-click>

</div>
<div>

**b)** Find **numbers**: optional `-`, digits, optional `.` and digits.

<R101 show-test test="✅ Should match\n42   -7   2026\n3.14   -0.5\n❌ Should NOT match\nforty-two   N/A   -\n🤔 Matches, but is it what we want?\n1.     ← the dot is kept\n.5     ← the dot is lost" />

<v-click>

```text
-?\d+\.?\d*
```

A regex is a **precise spec**: should `1.` keep its dot? Should `.5` be found?

<R101 regex="-?\d+\.?\d*" test="✅ Should match\n42   -7   2026\n3.14   -0.5\n❌ Should NOT match\nforty-two   N/A   -\n🤔 Matches, but is it what we want?\n1.     ← the dot is kept\n.5     ← the dot is lost" label="Solution b" />

</v-click>

</div>
</div>

---

# Exercise 1.4 — Quoted strings

Extract each **double-quoted string** (with its quotes).

<div class="grid grid-cols-2 gap-6">
<div>

<R101 show-test test="✅ Should match\nsay &quot;hello&quot; and &quot;goodbye&quot;\nan empty string: &quot;&quot;\n&quot;it's fine&quot;\n❌ Should NOT match\nno quotes here\n'single quotes'\nan &quot;unclosed quote" />

</div>
<div>

<v-click>

**Solutions**

```text
".*"        ❌ greedy: 2 strings → 1 match
".*?"       ✅ lazy
"[^"]*"     ✅ negated class — clearer & faster
```

<R101 regex="&quot;[^&quot;]*&quot;" test="✅ Should match\nsay &quot;hello&quot; and &quot;goodbye&quot;\nan empty string: &quot;&quot;\n&quot;it's fine&quot;\n❌ Should NOT match\nno quotes here\n'single quotes'\nan &quot;unclosed quote" label="Solution" />

</v-click>

</div>
</div>

---

# Exercise 1.5 — Dates & times

<div class="grid grid-cols-2 gap-6">
<div>

**a)** Find ISO dates `YYYY-MM-DD`.

<R101 show-test test="✅ Should match\n2026-12-17\ndeployed on 1999-01-01.\n❌ Should NOT match\n20261217\n2026-1-5\n17/12/2026\n🤔 Matches, but not a real date\n2026-13-01\n2026-12-45" />

<v-click>

```text
\b\d{4}-\d{2}-\d{2}\b
```

<R101 regex="\b\d{4}-\d{2}-\d{2}\b" test="✅ Should match\n2026-12-17\ndeployed on 1999-01-01.\n❌ Should NOT match\n20261217\n2026-1-5\n17/12/2026\n🤔 Matches, but not a real date\n2026-13-01\n2026-12-45" label="Solution a" />

</v-click>

</div>
<div>

**b)** Find times `H:MM` or `HH:MM`.

<R101 show-test test="✅ Should match\n9:05\n10:28\nlunch at 12:30 sharp\n❌ Should NOT match\n1028\n10h28\n10:5\n123:45\n🤔 Matches, but not a real time\n25:00\n12:60" />

<v-click>

```text
\b\d{1,2}:\d{2}\b
```

<R101 regex="\b\d{1,2}:\d{2}\b" test="✅ Should match\n9:05\n10:28\nlunch at 12:30 sharp\n❌ Should NOT match\n1028\n10h28\n10:5\n123:45\n🤔 Matches, but not a real time\n25:00\n12:60" label="Solution b" />

</v-click>

</div>
</div>

<v-click>

🤔 Rejecting month `13` or minute `60` needs **alternation** (`|`) — coming in part 2!

</v-click>

---
layout: section
---

# Part 2
## Groups, alternation, back-references & replace

---

# Alternation `|`

`|` means **OR** — and has the **lowest** priority.

<RegexPlayground pattern="cat|dog|bird" text="cat, dog, bird, fish, hotdog, catalog" />

<v-clicks>

- `^cat|dog$` means `(^cat)` **or** `(dog$)` — not "the line is cat or dog"!
- → use a group: `^(cat|dog)$`
- Order matters: the engine tries alternatives **left to right**: `Java|JavaScript` on `JavaScript` matches only `Java`
- Prefer a class for single chars: `[abc]` rather than `a|b|c`

</v-clicks>

---

# Groups `( … )`

Parentheses do **three** things:

<v-clicks>

1. **Group** for quantifiers: `(ha)+` → `ha`, `haha`, `hahaha`
2. **Limit** alternation: `gr(a|e)y`, `^(cat|dog)$`
3. **Capture** the matched text into numbered groups: `$1` / `\1`, `$2`…

</v-clicks>

<v-click>

<RegexPlayground pattern="(\d{4})-(\d{2})-(\d{2})" text="Release 2026-12-17, hotfix 2027-01-05" />

Groups are numbered by their **opening parenthesis**, left to right.

</v-click>

---

# Non-capturing & named groups

| Syntax | Name | Use |
|---|---|---|
| `( … )` | capturing group | extract / reuse a part |
| `(?: … )` | non-capturing group | group only — no number assigned, slightly faster |
| `(?<name> … )` | named group | readable! `(?P<name>…)` in Python |

<RegexPlayground pattern="(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})" text="Release 2026-12-17, hotfix 2027-01-05" />

<v-click>

```text
https?://(?:www\.)?(?<domain>[\w.-]+)      → (?:…) only to make "www." optional
```

</v-click>

---

# Back-references

Inside the regex, `\1` means "**the same text** that group 1 matched".

<RegexPlayground pattern="\b(\w+)\s+\1\b" flags="gi" text="This is is a test of the the regex.\nParis in the the spring. Is is it?" />

<v-clicks>

- Find doubled words — a classic typo hunter
- Matching quotes: `(["'])(.*?)\1` → `"…"` or `'…'` but not `"…'`
- Named: `\k<name>` (PCRE/JS/.NET/Java), `(?P=name)` (Python)
- ⚠️ Not supported by **RE2** (Go, Google tools) — linear-time engines can't do it

</v-clicks>

---

# Search & replace

In the replacement string, refer to groups:

| Context | Group 1 | Named | Whole match |
|---|---|---|---|
| JavaScript, .NET, Java, regex101 | `$1` | `$<name>` / `${name}` (.NET) | `$&` / `$0` |
| Python `re.sub` | `\1` or `\g<1>` | `\g<name>` | `\g<0>` |
| `sed`, Vim | `\1` | — | `&` |
| VS Code | `$1` | — | `$0` |

<v-click>

Example: reformat dates `DD/MM/YYYY` → `YYYY-MM-DD`

```text
Find:     (\d{2})/(\d{2})/(\d{4})
Replace:  $3-$2-$1
```

<R101 regex="(\d{2})/(\d{2})/(\d{4})" subst="$3-$2-$1" test="Invoice 17/12/2026, due 15/01/2027" label="Try the substitution" />

</v-click>

---

# Replace in your editor

**VS Code**: `Ctrl+H`, then enable `.*` (`Alt+R`). Works across files with `Ctrl+Shift+H`.

```text
Find:     console\.log\((.*)\);
Replace:  logger.debug($1);
```

```text
Find:     import (\w+) from '(.+)';
Replace:  const $1 = require('$2');
```

<v-click>

VS Code also supports case changes in replacements:

| | |
|---|---|
| `\u$1` / `\l$1` | upper/lower-case the **next** char |
| `\U$1` / `\L$1` | upper/lower-case the **whole** group |

`get_user_name` → find `_([a-z])`, replace `\u$1` → `getUserName`

</v-click>

<v-click>

💡 Tip: first **search only**, check the matches count, **then** replace. And commit before a big replace!

</v-click>

---
layout: section
---

# 🏋️ Exercises 2
## 15 minutes — use the Substitution panel

---

# Exercise 2.1 — Swap names

Turn `Last, First` into `First Last`. Lines without a comma must stay unchanged.

<div class="grid grid-cols-2 gap-6">
<div>

<R101 show-test subst="" test="✅ Should match\nTuring, Alan\nHopper,Grace\nLovelace,   Ada\nvan Rossum, Guido\n❌ Should NOT match\nAlan Turing\nLinus Torvalds" />

</div>
<div>

<v-click>

**Solution** (flags `gm`)

```text
Find:     ^([^,\n]+),\s*(.+)$
Replace:  $2 $1
```

`\w+` wouldn't work for `van Rossum` → `[^,\n]+` = "everything up to the comma".

🪤 Why `\n`? A negated class also matches **newlines**: `[^,]+` would start on the line above!

<R101 regex="^([^,\n]+),\s*(.+)$" subst="$2 $1" test="✅ Should match\nTuring, Alan\nHopper,Grace\nLovelace,   Ada\nvan Rossum, Guido\n❌ Should NOT match\nAlan Turing\nLinus Torvalds" label="Solution" />

</v-click>

</div>
</div>

---

# Exercise 2.2 — Doubled words

Find (and fix) **repeated words**, case-insensitively.

<div class="grid grid-cols-2 gap-6">
<div>

<R101 show-test subst="" test="✅ Should match\nThis is is a test.\nParis in the the spring.\nIt was THE the end.\n❌ Should NOT match\nThe theme is fine.\nYes, yes, I know.\n🤔 Matches, but is it a typo?\nThat that is, is." />

</div>
<div>

<v-click>

**Solution** (flags `gmi`)

```text
Find:     \b(\w+)\s+\1\b
Replace:  $1
```

Without the final `\b`: `The theme` would match (`The` + `the`…me) 😉

`That that is` is correct English: a regex doesn't understand meaning!

<R101 regex="\b(\w+)\s+\1\b" flags="gmi" subst="$1" test="✅ Should match\nThis is is a test.\nParis in the the spring.\nIt was THE the end.\n❌ Should NOT match\nThe theme is fine.\nYes, yes, I know.\n🤔 Matches, but is it a typo?\nThat that is, is." label="Solution" />

</v-click>

</div>
</div>

---

# Exercise 2.3 — Parse log lines

Capture **date**, **time**, **level**, **module** and **message** with **named groups**.

<R101 show-test test="✅ Should match\n2026-12-17 10:28:01 [ERROR] db: connection lost\n2026-12-17 10:28:03 [WARN] http: slow response (2300 ms)\n2026-12-17 10:29:00 [INFO] scheduler: job &quot;backup&quot; done\n❌ Should NOT match\n2026-12-17 10:28 [ERROR] db: no seconds\n[ERROR] db: no timestamp\n2026-12-17 10:30:00 ERROR db: no brackets\n2026-12-17 10:31:00 [error] db: lowercase level" />

<v-click>

```text
^(?<date>\d{4}-\d{2}-\d{2}) (?<time>[\d:]{8}) \[(?<level>[A-Z]+)\] (?<module>\w+): (?<msg>.*)$
```

**Bonus**: only `ERROR` or `WARN` lines → `\[(?<level>ERROR|WARN)\]`

<R101 regex="^(?<date>\d{4}-\d{2}-\d{2}) (?<time>[\d:]{8}) \[(?<level>[A-Z]+)\] (?<module>\w+): (?<msg>.*)$" test="✅ Should match\n2026-12-17 10:28:01 [ERROR] db: connection lost\n2026-12-17 10:28:03 [WARN] http: slow response (2300 ms)\n2026-12-17 10:29:00 [INFO] scheduler: job &quot;backup&quot; done\n❌ Should NOT match\n2026-12-17 10:28 [ERROR] db: no seconds\n[ERROR] db: no timestamp\n2026-12-17 10:30:00 ERROR db: no brackets\n2026-12-17 10:31:00 [error] db: lowercase level" label="Solution" />

</v-click>

---

# Exercise 2.4 — Markdown links → HTML

Convert `[text](url)` into `<a href="url">text</a>`.

<R101 show-test subst="" test="✅ Should match\nSee [the docs](https://example.com/docs).\n[regex101](https://regex101.com) and [MDN](https://developer.mozilla.org)\n❌ Should NOT match\n[brackets] (parens)\n[empty]()\n[spaces](not a url)\n(parens)[reversed]" />

<v-click>

```text
Find:     \[([^\]]+)\]\(([^)\s]+)\)
Replace:  <a href="$2">$1</a>
```

Lots of escaping: `\[` `\]` `\(` `\)` are literal; `[^\]]` and `[^)\s]` are classes.

<R101 regex="\[([^\]]+)\]\(([^)\s]+)\)" subst="<a href=&quot;$2&quot;>$1</a>" test="✅ Should match\nSee [the docs](https://example.com/docs).\n[regex101](https://regex101.com) and [MDN](https://developer.mozilla.org)\n❌ Should NOT match\n[brackets] (parens)\n[empty]()\n[spaces](not a url)\n(parens)[reversed]" label="Solution" />

</v-click>

---

# Exercise 2.5 — Image files

Match lines that are **image file names** (`png`, `jpg`, `jpeg`, `gif`, `webp`), any case. Capture the **base name**.

<div class="grid grid-cols-2 gap-6">
<div>

<R101 show-test test="✅ Should match\nlogo.png\nphoto.JPEG\nscan.jpg\nanim.gif\nmy-cat_01.webp\n❌ Should NOT match\narchive.tar.gz\nnotes.txt\n.png\nicon.png.bak\npng" />

</div>
<div>

<v-click>

**Solution** (flags `gmi`)

```text
^([\w.-]+)\.(?:png|jpe?g|gif|webp)$
```

`jpe?g` covers `jpg` and `jpeg`; `(?:…)` groups without capturing.

<R101 regex="^([\w.-]+)\.(?:png|jpe?g|gif|webp)$" flags="gmi" test="✅ Should match\nlogo.png\nphoto.JPEG\nscan.jpg\nanim.gif\nmy-cat_01.webp\n❌ Should NOT match\narchive.tar.gz\nnotes.txt\n.png\nicon.png.bak\npng" label="Solution" />

</v-click>

</div>
</div>

---
layout: center
class: text-center
---

# ☕ Break — 10 minutes

<div class="mt-8 opacity-70">

Meanwhile, try a few levels of [regexcrossword.com](https://regexcrossword.com) 🧩

</div>

---
layout: section
---

# Part 3
## Lookarounds, flags & Unicode

---

# Lookarounds — conditions without consuming

| Syntax | Name | "Match here if…" |
|---|---|---|
| `X(?=Y)` | positive lookahead | X is **followed** by Y |
| `X(?!Y)` | negative lookahead | X is **not followed** by Y |
| `(?<=Y)X` | positive lookbehind | X is **preceded** by Y |
| `(?<!Y)X` | negative lookbehind | X is **not preceded** by Y |

Like anchors, they are **zero-width**: Y is checked but **not part of the match**.

<RegexPlayground pattern="(?<=\$)\d+(?:\.\d{2})?" text="Prices: $42, €13, $7.99, 100 USD, $1000.50" />

<!--
Live: change to \d+(?= USD), then foo(?!bar).
-->

---

# Lookaround examples

```text
\d+(?=px)              "12" in "12px"  (not "12em")
\bfoo(?!bar)           foo, but not foobar
(?<!\.)\b\d+\b         integers not after a dot
(?<=@)[\w.-]+          the domain part of an email
^(?!.*password).*$     lines that do NOT contain "password"
```

<RegexPlayground pattern="^(?!.*password).*$" flags="gm" text="user=bob\npassword=1234\nhost=db.local\nmy_password_hint=cat" />

<v-click>

⚠️ Lookbehind support varies: JS (ES2018+, any length), PCRE/Python (**fixed length** only), Java (bounded), .NET (any), **Go/RE2: none**.

</v-click>

---

# Lookaheads for validation: "AND" in regex

Each lookahead at `^` checks **one rule** over the whole string, without moving:

```text
^(?=.*[a-z])          at least one lowercase
 (?=.*[A-Z])          at least one uppercase
 (?=.*\d)             at least one digit
 (?=.*[^\w\s])        at least one symbol
 .{12,}$              at least 12 characters
```

<RegexPlayground pattern="^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[^\w\s]).{12,}$" flags="gm" text="password\nPassw0rd!\nCorrectHorse42!\nall lowercase 123!\nNOLOWER123456!" />

<v-click>

💬 In real code, separate checks often give **better error messages** ("missing a digit")…

</v-click>

---

# Flags (a.k.a. modifiers)

| Flag | Name | Effect |
|---|---|---|
| `i` | ignore case | `cat` matches `CAT` |
| `g` | global | all matches (JS, regex101); in other languages → `findall`, `matchAll`… |
| `m` | multiline | `^` `$` match at each line |
| `s` | dotAll | `.` matches `\n` too |
| `x` | extended | ignore whitespace, allow `# comments` (not in JS) |
| `u` | unicode | full Unicode (JS); `\p{…}` support |
| `y` | sticky | match exactly at `lastIndex` (JS) |

<v-click>

Inline flags (PCRE, Python, Java, .NET): `(?i)hello`, or scoped: `(?i:hello) World`

</v-click>

---

# The `x` flag — readable regexes

```python
import re

LOG_LINE = re.compile(r"""
    ^(?P<date>  \d{4}-\d{2}-\d{2} ) \s+     # 2026-12-17
     (?P<time>  \d{2}:\d{2}:\d{2} ) \s+     # 10:28:01
    \[(?P<level> [A-Z]+ )\] \s+             # [ERROR]
     (?P<module> \w+ ) : \s*                # db:
     (?P<msg> .* )$                         # the rest
""", re.VERBOSE)

m = LOG_LINE.match("2026-12-17 10:28:01 [ERROR] db: connection lost")
print(m["level"], m["msg"])     # ERROR connection lost
```

<v-click>

- Whitespace in the pattern is **ignored** → use `\s`, `\ `, or `[ ]` for a real space
- JavaScript has no `x` flag: build long regexes from **strings** or use small helper functions

</v-click>

---

# Unicode

<div class="grid grid-cols-2 gap-6">
<div>

`[a-zA-Z]` is **not** "letters":

```text
Zoë, José, Müller, Ångström, Дмитрий, 東京
```

Unicode property escapes:

| | |
|---|---|
| `\p{L}` | any letter (any script) |
| `\p{Lu}` / `\p{Ll}` | upper / lower case letter |
| `\p{N}` | any number |
| `\p{Script=Greek}` | Greek characters |
| `\P{L}` | **not** a letter |

</div>
<div>

<RegexPlayground pattern="\p{L}+" flags="gu" text="Zoë, José, Müller, Ångström, Дмитрий, 東京, R2-D2" />

- JS: requires the `u` (or `v`) flag
- Python `re`: no `\p` (use the `regex` module); `\w` is Unicode-aware by default
- Emoji 👨‍👩‍👧 = several code points: `.` may match only part of it!

</div>
</div>

---
layout: section
---

# 🏋️ Exercises 3
## 10 minutes — lookarounds

---

# Exercise 3.1 — Dollar amounts

Extract **only the numbers** of amounts in dollars (`$` must **not** be in the match).

<div class="grid grid-cols-2 gap-6">
<div>

<R101 show-test test="✅ Should match\n$42\n$7.99\ntotal: $1000.50\nUS$5\n❌ Should NOT match\n€13\n42\n£7.99\n$ 5      ← space after $\n🎁 Bonus: should match too\n100 USD" />

</div>
<div>

<v-click>

**Solution**

```text
(?<=\$)\d+(?:\.\d{2})?
```

Bonus: also accept `100 USD`

```text
(?<=\$)\d+(?:\.\d{2})?|\d+(?:\.\d{2})?(?= USD)
```

<R101 regex="(?<=\$)\d+(?:\.\d{2})?|\d+(?:\.\d{2})?(?= USD)" test="✅ Should match\n$42\n$7.99\ntotal: $1000.50\nUS$5\n❌ Should NOT match\n€13\n42\n£7.99\n$ 5      ← space after $\n🎁 Bonus: should match too\n100 USD" label="Solution (bonus)" />

</v-click>

</div>
</div>

---

# Exercise 3.2 — Thousands separators

Insert a `,` every 3 digits from the right: `1234567` → `1,234,567`. Numbers under 1000 stay unchanged.

<div class="grid grid-cols-2 gap-6">
<div>

<R101 show-test subst="" test="✅ Should match\n1234567\n1000\n1234567890\n❌ Should NOT match\n999\n42\n0" />

</div>
<div>

<v-click>

**Solution** — match an **empty position**, replace it with `,`

```text
\B(?=(\d{3})+(?!\d))
```

"A position inside a number (`\B`), followed by groups of 3 digits up to the end of the number."

<R101 regex="\B(?=(\d{3})+(?!\d))" subst="," test="✅ Should match\n1234567\n1000\n1234567890\n❌ Should NOT match\n999\n42\n0" label="Solution" />

</v-click>

</div>
</div>

---

# Exercise 3.3 — Config secrets

Match lines with a key ending in `_KEY`, `_TOKEN` or `_SECRET`, **except** those whose value is empty or `changeme`. Capture key and value.

<div class="grid grid-cols-2 gap-6">
<div>

<R101 show-test test="✅ Should match\nAPI_KEY=abc123\nJWT_SECRET=s3cr3t!\nGITHUB_TOKEN=ghp_x1y2z3\n❌ Should NOT match\nDB_HOST=localhost\nSTRIPE_TOKEN=changeme\nAWS_SECRET=\nMONKEY=banana\nKEYBOARD=qwerty" />

</div>
<div>

<v-click>

**Solution** (flags `gm`)

```text
^(\w+_(?:KEY|TOKEN|SECRET))=(?!changeme$)(.+)$
```

`.+` already rejects the empty value; the lookahead rejects `changeme`. The `_` rejects `MONKEY`.

<R101 regex="^(\w+_(?:KEY|TOKEN|SECRET))=(?!changeme$)(.+)$" test="✅ Should match\nAPI_KEY=abc123\nJWT_SECRET=s3cr3t!\nGITHUB_TOKEN=ghp_x1y2z3\n❌ Should NOT match\nDB_HOST=localhost\nSTRIPE_TOKEN=changeme\nAWS_SECRET=\nMONKEY=banana\nKEYBOARD=qwerty" label="Solution" />

</v-click>

</div>
</div>

---
layout: section
---

# Part 4
## Regex in the real world

---

# Flavors — not all regexes are equal

| Feature | PCRE / PHP | JS | Python `re` | Java | .NET | Go (RE2) | POSIX ERE |
|---|---|---|---|---|---|---|---|
| `\d` `\w` `\s` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ `[[:digit:]]` |
| Lazy `*?` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Lookahead | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Lookbehind | fixed | ✅ | fixed | bounded | ✅ | ❌ | ❌ |
| Back-refs `\1` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ⚠️ (GNU) |
| Named groups | `(?<n>)` | `(?<n>)` | `(?P<n>)` | `(?<n>)` | `(?<n>)` | `(?P<n>)` | ❌ |
| Atomic / possessive | ✅ | ❌ | ✅ 3.11+ | ✅ | atomic | ❌ | ❌ |
| `x` flag | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Linear-time guarantee | ❌ | ❌ | ❌ | ❌ | opt-in | ✅ | depends |

👉 Always pick the right **flavor** in regex101 before testing.

---

# JavaScript / TypeScript

```js
const re = /(?<y>\d{4})-(?<m>\d{2})-(?<d>\d{2})/g;
const text = "Release 2026-12-17, hotfix 2027-01-05";

re.test(text);                                   // boolean
text.match(/\d{4}/g);                            // ["2026", "2027"]  (no groups with g!)
for (const m of text.matchAll(re)) {
  console.log(m.index, m[0], m.groups.y);        // 8 "2026-12-17" "2026"
}
text.replace(re, "$<d>/$<m>/$<y>");             // "Release 17/12/2026, ..."
text.replace(/\d+/g, n => String(n * 2));        // callback replacement
"a, b;c".split(/\s*[,;]\s*/);                    // ["a", "b", "c"]
new RegExp(`^${escaped}$`, "i");                 // dynamic regex
```

<v-click>

🪤 A `g` or `y` regex is **stateful** (`lastIndex`): calling `re.test()` twice on the same string can return `true` then `false`!
🪤 Escape user input before `new RegExp(...)`: `RegExp.escape(s)` (ES2025) or `s.replace(/[.*+?^${}()|[\]\\]/g, "\\$&")`.

</v-click>

---

# Python

```python
import re

text = "Release 2026-12-17, hotfix 2027-01-05"
DATE = re.compile(r"(?P<y>\d{4})-(?P<m>\d{2})-(?P<d>\d{2})")   # r"" = raw string!

DATE.search(text)            # first match anywhere  → Match or None
DATE.match(text)             # only at the START     → None here!
DATE.fullmatch("2026-12-17") # whole string          → best for validation
DATE.findall(text)           # [('2026','12','17'), ('2027','01','05')]  ← tuples of groups!
[m["y"] for m in DATE.finditer(text)]       # ['2026', '2027']
DATE.sub(r"\g<d>/\g<m>/\g<y>", text)        # 'Release 17/12/2026, ...'
re.split(r"\s*[,;]\s*", "a, b;c")           # ['a', 'b', 'c']
re.escape(user_input)                       # escape metacharacters
```

<v-click>

🪤 Always use **raw strings** `r"\d+"` — otherwise `"\b"` is a backspace character!
🪤 `findall` returns **groups** if there are any → use `(?:…)` when you want the whole match.

</v-click>

---

# Java & C#

<div class="grid grid-cols-2 gap-4">
<div>

**Java**

```java
Pattern p = Pattern.compile(
    "(?<y>\\d{4})-(?<m>\\d{2})-(?<d>\\d{2})");
Matcher m = p.matcher(text);
while (m.find()) {
    System.out.println(m.group("y"));
}
p.matcher("2026-12-17").matches(); // whole string
text.replaceAll("(\\d+)-(\\d+)-(\\d+)",
                "$3/$2/$1");
```

🪤 Double backslashes in strings — or use text blocks.
🪤 `String.matches()` is **anchored**, `find()` is not.

</div>
<div>

**C#**

```csharp
var re = new Regex(
    @"(?<y>\d{4})-(?<m>\d{2})-(?<d>\d{2})",
    RegexOptions.Compiled,
    TimeSpan.FromMilliseconds(100));

foreach (Match m in re.Matches(text))
    Console.WriteLine(m.Groups["y"].Value);

re.Replace(text, "${d}/${m}/${y}");
```

✅ Verbatim strings `@"..."`
✅ Timeouts against catastrophic backtracking
✅ `[GeneratedRegex]` source generator (.NET 7+)

</div>
</div>

---

# Command line: grep, sed, ripgrep

```bash
grep -n "TODO" src/*.js                  # BRE: basic regex
grep -E "ERROR|WARN" app.log              # ERE: | + ? () {} without backslashes
grep -oE "[0-9]{1,3}(\.[0-9]{1,3}){3}" access.log | sort | uniq -c   # extract IPs
grep -P "(?<=user=)\w+" app.log           # PCRE (GNU grep): lookarounds, \d…
grep -rniw --include="*.py" "password" .  # recursive, line numbers, ignore case, whole word

sed -E 's/([0-9]{2})\/([0-9]{2})\/([0-9]{4})/\3-\2-\1/g' dates.txt
sed -i.bak -E 's/^(\s*)console\.log/\1logger.debug/' *.js   # in-place, with backup

rg -o "https?://[^\s\"']+" docs/          # ripgrep: fast, Rust regex (RE2-like)
```

<v-click>

| Mode | `+` `?` `\|` `()` `{}` | `\d` |
|---|---|---|
| BRE (`grep`, `sed`) | need `\` → `\+` `\(…\)` `\{2\}` | ❌ use `[0-9]` |
| ERE (`grep -E`, `sed -E`) | as usual | ❌ use `[0-9]` |
| PCRE (`grep -P`) | as usual | ✅ |

</v-click>

---

# Performance: catastrophic backtracking

Nested quantifiers + a **failing** match = exponential number of attempts.

```text
^(a+)+$      on   "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaa!"     → 2^30 paths 💥
```

<R101 regex="^(a+)+$" test="aaaaaaaaaaaaaaaaaaaaaaaaaaaaaa!" label="See regex101 give up (catastrophic backtracking)" />

<v-clicks>

- **Stack Overflow, July 2016**: a regex trimming whitespace (`\s+$`-like) met a post with ~20 000 spaces → site down for 34 min
- **Cloudflare, July 2019**: a WAF rule containing `.*(?:.*=.*)` pegged CPUs worldwide → global outage (~27 min)
- **ReDoS** = Regular-expression Denial of Service: an attacker sends the evil input

</v-clicks>

---

# Avoiding catastrophic backtracking

<v-clicks>

- Avoid **nested** quantifiers on the same thing: `(a+)+`, `(\w+\s?)*`, `(.*)*`
- Avoid **overlapping alternatives** under a quantifier: `(\d|\d\d)+`, `(a|ab)*`
- Replace `.*` with a **precise negated class**: `"[^"]*"` instead of `".*"`
- **Anchor** your patterns when possible
- Use **atomic groups** `(?>…)` or possessive `a++` (PCRE, Java, Python 3.11+)
- Set **timeouts** (.NET), limit **input length** before matching
- Use a **linear-time engine** for untrusted patterns/inputs: RE2, Go, Rust `regex`, .NET `RegexOptions.NonBacktracking`
- Lint: `eslint-plugin-regexp`, `safe-regex`, CodeQL ReDoS queries

</v-clicks>

---

# Good practices

<div class="grid grid-cols-2 gap-6">
<div>

✅ **Do**

- Be **specific**: `[^,]*` > `.*`
- **Anchor** validations: `^…$` / `fullmatch`
- Use **non-capturing** groups by default, **named** groups when extracting
- **Comment** complex regexes (`x` flag, or split in parts)
- Write **tests** with positive *and* negative cases (regex101 has unit tests!)
- Use **raw strings** / verbatim strings
- **Escape** user input (`re.escape`, `RegExp.escape`)

</div>
<div>

❌ **Don't**

- Parse **HTML / XML / JSON** with regex → use a parser
- Validate **emails** with a 6 000-char regex → `.+@.+\..+` + send a confirmation mail
- Parse **dates, URLs, CSV** by hand → use the standard library
- Write **write-only** code: if you can't explain it, split it
- Trust a regex from the Internet (or an AI!) **without testing it**
- Forget **Unicode**: names, addresses, emoji…

</div>
</div>

---
layout: section
---

# 🏆 Final challenges
## Pick the ones you like — 20 minutes

---

# Challenge 1 — Access log

Extract **IP**, **date**, **method**, **path**, **status** and **size** from each access-log line (Apache/nginx *combined* format).

<R101 show-test test="✅ Should match\n192.168.1.10 - - [17/Dec/2026:10:28:01 +0100] &quot;GET /index.html HTTP/1.1&quot; 200 5123 &quot;-&quot; &quot;Mozilla/5.0&quot;\n10.0.0.7 - bob [17/Dec/2026:10:28:03 +0100] &quot;POST /api/login HTTP/1.1&quot; 401 87 &quot;-&quot; &quot;curl/8.4&quot;\n203.0.113.5 - - [17/Dec/2026:10:29:12 +0100] &quot;GET /img/logo.png HTTP/2.0&quot; 304 - &quot;https://example.com/&quot; &quot;Mozilla/5.0&quot;\n❌ Should NOT match\n2026/12/17 10:28:01 [error] 1234#0: open() failed\nServer started on port 8080\n10.0.0.7 - - [17/Dec/2026:10:30:00 +0100] &quot;-&quot; 400 0 &quot;-&quot; &quot;-&quot;" />

<v-click>

```text
^(?<ip>\S+) \S+ \S+ \[(?<date>[^\]]+)\] "(?<method>[A-Z]+) (?<path>\S+) [^"]*" (?<status>\d{3}) (?<size>\d+|-)
```

**Bonus**: only 4xx/5xx → `(?<status>[45]\d\d)`

<R101 regex="^(?<ip>\S+) \S+ \S+ \[(?<date>[^\]]+)\] &quot;(?<method>[A-Z]+) (?<path>\S+) [^&quot;]*&quot; (?<status>\d{3}) (?<size>\d+|-)" test="✅ Should match\n192.168.1.10 - - [17/Dec/2026:10:28:01 +0100] &quot;GET /index.html HTTP/1.1&quot; 200 5123 &quot;-&quot; &quot;Mozilla/5.0&quot;\n10.0.0.7 - bob [17/Dec/2026:10:28:03 +0100] &quot;POST /api/login HTTP/1.1&quot; 401 87 &quot;-&quot; &quot;curl/8.4&quot;\n203.0.113.5 - - [17/Dec/2026:10:29:12 +0100] &quot;GET /img/logo.png HTTP/2.0&quot; 304 - &quot;https://example.com/&quot; &quot;Mozilla/5.0&quot;\n❌ Should NOT match\n2026/12/17 10:28:01 [error] 1234#0: open() failed\nServer started on port 8080\n10.0.0.7 - - [17/Dec/2026:10:30:00 +0100] &quot;-&quot; 400 0 &quot;-&quot; &quot;-&quot;" label="Solution" />

</v-click>

---

# Challenge 2 — IPv4 addresses

Match lines that are **valid IPv4** addresses (each number 0–255, no leading zeros).

<div class="grid grid-cols-2 gap-6">
<div>

<R101 show-test test="✅ Should match\n192.168.1.1\n255.255.255.255\n0.0.0.0\n10.0.0.1\n❌ Should NOT match\n256.1.1.1\n10.0.0\n1.2.3.4.5\n01.2.3.4\n172.16.254.01\n1.2.3.a" />

</div>
<div>

<v-click>

```text
^(?:(?:25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)\.){3}
   (?:25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)$
```

Numeric ranges are painful in regex: 250–255 | 200–249 | 100–199 | 0–99.

In real code: `ipaddress.ip_address()` (Python), `net.ParseIP` (Go), `InetAddress`…

<R101 regex="^(?:(?:25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)\.){3}(?:25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)$" test="✅ Should match\n192.168.1.1\n255.255.255.255\n0.0.0.0\n10.0.0.1\n❌ Should NOT match\n256.1.1.1\n10.0.0\n1.2.3.4.5\n01.2.3.4\n172.16.254.01\n1.2.3.a" label="Solution" />

</v-click>

</div>
</div>

---

# Challenge 3 — Semantic versions

Match valid **SemVer** strings `MAJOR.MINOR.PATCH`, with optional `-prerelease` and `+build`, and capture each part.

<div class="grid grid-cols-2 gap-6">
<div>

<R101 show-test test="✅ Should match\n1.0.0\n2.10.3-beta.1\n0.0.1-rc.2+build.567\n3.4.5+sha.abc123\n❌ Should NOT match\nv1.2.3\n1.2\n01.2.3\n1.2.3.4\n1.2.3-" />

</div>
<div>

<v-click>

```text
^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)
 (?:-([\w.-]+))?(?:\+([\w.-]+))?$
```

(Shown on 2 lines for readability.)

The official regex on semver.org is stricter — and much longer!

<R101 regex="^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)(?:-([\w.-]+))?(?:\+([\w.-]+))?$" test="✅ Should match\n1.0.0\n2.10.3-beta.1\n0.0.1-rc.2+build.567\n3.4.5+sha.abc123\n❌ Should NOT match\nv1.2.3\n1.2\n01.2.3\n1.2.3.4\n1.2.3-" label="Solution" />

</v-click>

</div>
</div>

---

# Challenge 4 — Refactoring in VS Code

Open any project and use **Find & Replace with regex** (`Ctrl+Shift+H`, `Alt+R`):

<v-clicks>

1. Find all `TODO` / `FIXME` comments with an author: `(TODO|FIXME)\((\w+)\)`
2. Find `console.log` calls that are **not** commented out: `^(?!\s*//).*console\.log`
3. Convert `snake_case` variables to `camelCase`: find `([a-z])_([a-z])`, replace `$1\u$2`
4. Find trailing whitespace: `[ \t]+$` → replace with nothing
5. Find duplicated blank lines: `\n{3,}` → replace with `\n\n`

</v-clicks>

<v-click>

In code, use a callback: `s.replace(/_([a-z])/g, (_, c) => c.toUpperCase())`

</v-click>

---

# Challenge 5 — Games 🎮

<div class="grid grid-cols-2 gap-8 mt-8">
<div>

**Regex Crossword** 🧩

Fill a grid so that each row and column matches its regex.

👉 [regexcrossword.com](https://regexcrossword.com)

Start with *Tutorial*, then *Beginner*.

</div>
<div>

**Regex Golf** ⛳

Match all words on the left, none on the right — with the **shortest** regex.

👉 [alf.nu/RegexGolf](https://alf.nu/RegexGolf)

Try *Warmup*, *Anchors*, *Ranges*, *Backrefs*.

</div>
</div>

---

# Cheat sheet

<div class="grid grid-cols-3 gap-4 text-xs">
<div>

**Characters**

| | |
|---|---|
| `.` | any but `\n` |
| `\d \w \s` | digit, word, space |
| `\D \W \S` | negations |
| `[abc]` `[^abc]` | set / not set |
| `[a-z]` | range |
| `\. \* \\` | escaped literals |
| `\p{L}` | Unicode letter |

**Anchors**

| | |
|---|---|
| `^` `$` | start / end (line with `m`) |
| `\b` `\B` | word boundary / not |
| `\A` `\z` | string start / end |

</div>
<div>

**Quantifiers**

| | |
|---|---|
| `*` `+` `?` | 0+, 1+, 0–1 |
| `{n}` `{n,}` `{n,m}` | counts |
| `*?` `+?` `??` | lazy |
| `*+` `++` | possessive |

**Groups**

| | |
|---|---|
| `(…)` | capture |
| `(?:…)` | non-capturing |
| `(?<n>…)` | named |
| `\1` `\k<n>` | back-reference |
| `a\|b` | alternation |
| `(?>…)` | atomic |

</div>
<div>

**Lookarounds**

| | |
|---|---|
| `(?=…)` | followed by |
| `(?!…)` | not followed by |
| `(?<=…)` | preceded by |
| `(?<!…)` | not preceded by |

**Flags**

| | |
|---|---|
| `i` | ignore case |
| `g` | all matches |
| `m` | multiline |
| `s` | dot matches `\n` |
| `x` | verbose |
| `u` | Unicode |

**Replace**: `$1` `$<n>` `$&` · `\1` `\g<n>`

</div>
</div>

---

# Take-aways

<v-clicks>

1. A regex is a **precise specification** — write the positive *and* negative test cases first
2. **Anchor** validations, **escape** metacharacters, prefer **specific classes** over `.*`
3. Use **groups** to extract, **named** groups to stay readable, `(?:…)` otherwise
4. **Lookarounds** add conditions without consuming text
5. Know your **flavor** (JS ≠ Python ≠ grep ≠ Go)
6. Beware of **catastrophic backtracking** on untrusted input
7. **regex101** is your friend: explanation, debugger, substitution, unit tests
8. When it gets too complex → a **parser** or a few lines of code

</v-clicks>

---
layout: center
class: text-center
---

# Questions?

<div class="text-6xl my-8 font-mono">

`/\?+/`

</div>

Keep practicing: [regex101.com](https://regex101.com) · [regexone.com](https://regexone.com) · [regexcrossword.com](https://regexcrossword.com) · [alf.nu/RegexGolf](https://alf.nu/RegexGolf)
