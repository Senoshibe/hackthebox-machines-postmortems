#Dec 15 2026

What I Initially Misunderstood

Assumption: Single quotes prevent regex from working

Reality: Quotes protect from shell, grep still interprets regex normally
Only double quotes with variable expansion would interfere
Assumption: -E flag needed for ^ and []

Reality: These are BRE features, work without -E
Only +, ?, |, (), {} require ERE
Assumption: Pipe prevents glob expansion

Reality: Shell expands globs before pipe executes
command1 | grep ^[0-9] still vulnerable if [0-9] matches files
Assumption: Glob expansion causes loud errors

Reality: Silent corruption - grep gets wrong arguments, produces wrong output
No error message, just broken functionality
Assumption: Split quotes (^'[0-9]') are equivalent

Reality: Splits pattern into separate arguments
Changes grep's argument parsing entirely

---
