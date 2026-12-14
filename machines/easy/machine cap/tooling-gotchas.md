# Dec 15 2026

Common Pitfalls in Regex & Shell Commands

Pitfall 1: Unquoted regex with bracket expressions

bash

Copy
# BAD - vulnerable to glob expansion
grep ^[0-9] file.txt

# GOOD - safe
grep '^[0-9]' file.txt
Pitfall 2: Split quotes breaking regex

bash

Copy
# BAD - splits into two arguments
grep ^'[0-9]' file.txt

# GOOD - single quoted entire pattern
grep '^[0-9]' file.txt
Pitfall 3: Confusing -E with glob protection

bash

Copy
# BAD - -E doesn't prevent glob expansion
grep -E ^[0-9] file.txt

# GOOD - quotes prevent glob expansion
grep -E '^[0-9]' file.txt
Pitfall 4: Assuming pipe protects from glob expansion

bash

Copy
# BAD - shell expands before pipe executes
nmap ... | grep ^[0-9]

# GOOD - quotes prevent expansion
nmap ... | grep '^[0-9]'
Pitfall 5: Thinking regex metacharacters are shell metacharacters

^, $, ., +, ? (in regex) are NOT special to shell
*, ?, [, ], (, ), |, ;, &, <, > ARE special to shell
Overlap characters need quoting when used as regex

---
