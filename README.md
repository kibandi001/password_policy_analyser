# Password Policy Analyser

A lightweight, single-file browser tool that evaluates password strength and policy compliance in real time. No dependencies, no build step — just open the HTML file.

---
 
analyser

## Features

- Real-time analysis as you type
- Entropy estimation in bits
- Weighted score (0–100) with letter grade (A–F)
- 10 individual policy checks with pass/fail indicators
- Prioritized security recommendations (high / medium / low)
- Show/hide password toggle
- Zero external dependencies — runs fully offline

---

## Usage

```bash
# No installation needed — just open the file
open password_policy_analyser.html
```

Or double-click `password_policy_analyser.html` in your file manager. It runs in any modern browser (Chrome, Firefox, Safari, Edge).

---

## Policy Checks

| Check | Criteria |
|---|---|
| Min length | At least 8 characters |
| Good length | 12+ characters |
| Strong length | 16+ characters |
| Uppercase letter | At least one A–Z |
| Lowercase letter | At least one a–z |
| Digit | At least one 0–9 |
| Special character | At least one of `!@#$%^&*` etc. |
| Not a common password | Not in a known-bad password list |
| No excessive repeats | No character repeated 3+ times (e.g. `aaa`) |
| No sequences | No runs like `123`, `abc`, `qwe`, `zxc` |

---

## Scoring

Each check carries a weight. Passing all checks yields a score of 100.

| Check | Weight |
| --- | --- |
| Good length (12+) | 15 |
| Special character | 15 |
| Not a common password | 15 |
| Strong length (16+) | 10 |
| Min length (8+) | 10 |
| Uppercase | 10 |
| Lowercase | 10 |
| Digit | 10 |
| No sequences | 8 |
| No repeats | 7 |
| **Total** | **100** |

### Grade bands

| Score | Grade | Label |
| --- | --- | --- |
| 90–100 | A | Excellent |
| 75–89 | B | Strong |
| 55–74 | C | Moderate |
| 35–54 | D | Weak |
| 0–34 | F | Very weak |

---

## Entropy Calculation

Entropy is estimated using:

```
entropy = length × log₂(charspace)
```

Where `charspace` is the sum of active character set sizes:

| Set | Size |
| --- | --- |
| Lowercase a–z | 26 |
| Uppercase A–Z | 26 |
| Digits 0–9 | 10 |
| Special characters | 32 |

A higher entropy value means the password is harder to brute-force. As a rough guide: 40 bits is weak, 60 bits is moderate, 80+ bits is strong.

---

## Project Structure

```
password_policy_Analyser.html
│
├── <style>          # All CSS — layout, metric cards, check grid, report panel
├── <body>           # HTML structure — input, score row, bar, checks, report
└── <script>
    ├── COMMON       # Set of known common passwords
    ├── CHECKS_DEF   # Check metadata (id, display name, description)
    ├── WEIGHTS      # Score weight per check
    ├── SEQ_PATTERNS # Keyboard/alphabetic sequence strings to detect
    ├── analyse(pwd) # Core analysis function — returns checks, score, grade, entropy, recs
    └── render(pwd)  # DOM update function — called on every input event
```

---

## Extending

**Add more common passwords** — append entries to the `COMMON` set in the script:

```js
const COMMON = new Set([
  "password", "123456", ...,
  "yournewentry"
]);
```

**Add a new policy check** — three steps:

1. Add an entry to `CHECKS_DEF` with a unique `id`, `name`, and `desc`
2. Add the check logic inside `analyse()` under the `checks` object
3. Add its weight to `WEIGHTS` (adjust others so the total remains 100)

**Change grade thresholds** — edit the `if/else` ladder in `analyse()`:

```js
if      (score >= 90) { grade = "A"; ... }
else if (score >= 75) { grade = "B"; ... }
// etc.
```

---

## License

MIT — free to use, modify, and distribute.
