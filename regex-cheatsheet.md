# Regex cheat sheet (TypeScript / JavaScript)

## Pieces

| Piece | Means | Example |
|---|---|---|
| `^` `$` | start and end of the string (or line with the `m` flag) | `/^#/` starts with # |
| `\s` `\d` `\w` | whitespace, digit, word character (letter, digit, _) | `\s+` one or more spaces |
| `\S` `\D` `\W` | the opposite of each | `\S+` a run of non-spaces |
| `.` | any character except newline | `a.c` matches abc, a-c |
| `+` `*` `?` | one or more, zero or more, optional | `\d+` a number |
| `{n}` `{n,m}` | exactly n, between n and m times | `#{1,6}` 1 to 6 hashes |
| `+?` `*?` | lazy: as few as possible | `<.+?>` one tag, not all |
| `( )` | capture a group | `(\d{4})-(\d{2})` gives m[1], m[2] |
| `(?: )` | group without capturing | `(?:ab)+` |
| `(?<name> )` | named capture | `m.groups.name` |
| `[abc]` `[^abc]` | any one of, any one not of | `[.!?]` a sentence end |
| `a\|b` | either | `cat\|dog` |
| `(?<=x)` `(?=x)` | right after x, right before x (not consumed) | `split(/(?<=[.!?])\s+/)` keeps the period |
| `\.` `\(` `\[` | escape a special character | `\.` a literal dot |

## Flags

| Flag | Means |
|---|---|
| `g` | all matches (needed for `match` to return every match, and `replace` to replace all) |
| `i` | ignore case |
| `m` | `^` and `$` match at each line |
| `s` | `.` also matches newline |

## Methods

```ts
/^#/.test(line)                          // true or false
/^(#{1,6})\s+(.*)$/.exec(line)           // array of captures, or null
text.match(/\w+/g) ?? []                 // every match (with g)
[...text.matchAll(/(\d+)-(\d+)/g)]       // every match with its captures
text.replace(/\s+/g, " ")                // replace all
text.replace(/(\w+)@/g, "$1 at ")        // use a capture in the replacement
text.split(/\n\s*\n/)                    // split on blank lines
```

## Patterns I may need

| Task | Pattern |
|---|---|
| Markdown heading | `/^(#{1,6})\s+(.+)$/` |
| Code fence line | `/^\s*` + three backticks |
| Blank-line paragraph split | `text.split(/\n\s*\n/)` |
| Collapse whitespace | `text.replace(/\s+/g, " ").trim()` |
| Words | `text.match(/[\w']+/g) ?? []` |
| Sentences (keep punctuation) | `text.split(/(?<=[.!?])\s+/)` |
| ISO date | `/(\d{4})-(\d{2})-(\d{2})/` |
| Email (simple) | `/[\w.+-]+@[\w-]+(\.[\w-]+)+/g` |
| Number with decimals | `/-?\d+(\.\d+)?/` |

## Gotchas

- A regex with `g` keeps `lastIndex` between `test` and `exec` calls. Do not reuse a `g` regex for `test` in a loop.
- `match` without `g` returns the first match and its captures; with `g` it returns all matches but no captures (use `matchAll`).
- Escape a dot: `/v2.5/` also matches `v215`. Write `/v2\.5/`.
- `.` does not match a newline unless you add the `s` flag.

## Habits

1. Prefer `startsWith`, `includes`, `split` when they are enough.
2. Say the pattern in words before typing it.
3. Test it once in `node`: `/^(#{1,6})\s+(.*)$/.exec("## Hi")`.
4. If it gets complicated, switch to a loop and say why.
