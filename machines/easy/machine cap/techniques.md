# Dec 15 2026

techniques.md
Learning Process - Regex & Shell Interaction

How I Learned

Initial state: Understood regex syntax but not shell interaction

Knew ^ means start of line
Knew [0-9] means any digit
Didn't understand why quotes mattered
Breakthrough moment: Realized two separate processing layers

Shell: handles glob expansion, variable substitution, quoting
Grep: handles regex pattern matching
These happen sequentially, not simultaneously
Key realization: [0-9] has dual meaning

In regex context: character class for digits
In glob context: bracket expression matching single digits
Shell sees glob context first
Practical understanding: Through concrete examples

Created test files 0,1,2,3 to see glob expansion in action
Observed how command changes after shell processing
Verified quoting prevents expansion
Techniques for Learning Regex/Shell Interaction

Test with actual files to see glob behavior
Use single quotes consistently for regex patterns
Understand which characters are shell metacharacters vs regex metacharacters
Recognize overlap characters: *, ?, [, ], (, ), |
Remember: shell processing happens before command execution

---

