#Dec 15 2026

Straight off the bat, the nmap command seems to use a variable called $ports which I assume are all of the relevant ports.

In order to create the $port value, it's used another nmap command along with search/filter tools like sed, grep and cut and so on. not sure what tr does. 
It's like nmap-ception. 

I know what most of these tools do, but I have yet to master regex, so was a bit hesitant to get into this one, but I suppose learning it properly was long overdue. 

If I remember correctly, there are two types of regex terms(?) if that's what you call it. Regular expressions and non-regular. For example when I'm filtering logs in macOS I use the grep flag -E so that I can use the | symbol for OR logic. 

EDIT: Woops it's Basic Regular Expression vs Extended Regulat Expression i.e. BRE vs ERE

Regex Understanding

^ = anchor for start of line (works in both BRE and ERE)
[0-9] = character class matching any digit 0-9 (works in both BRE and ERE)
+, ?, |, (), {} = Extended Regular Expression features only
| is the pipe operator when outside quotes (shell syntax)
| is regex OR when inside quotes (grep syntax)
Critical Misunderstanding - Glob Expansion

Initial confusion: thought regex metacharacters work the same regardless of quoting

What I now understand:

Two separate layers: Shell layer and grep layer

Shell processes glob expansion BEFORE any command runs
Grep interprets regex AFTER receiving arguments
Why quoting matters:

[0-9] is BOTH a valid regex class AND a valid glob pattern
Shell sees unquoted [0-9] and tries to match filenames
If files named 0,1,2,3,4,5,6,7,8,9 exist in current directory, shell expands [0-9] to those filenames
Example: grep ^[0-9] could become grep ^0 1 2 3 (searching files 1,2,3 for pattern ^0)
This breaks the command silently - no error, wrong results
Single quotes purpose:

'^[0-9]' tells shell: pass this entire string as one literal word
No glob expansion, no variable substitution
Grep receives exactly ^[0-9] and interprets it as regex
Why split quotes fail:

^'[0-9]' splits into two arguments: ^ and [0-9]
Grep treats [0-9] as a filename, not a pattern
Command fails to work as intended
-E flag misconception:

-E only affects regex syntax interpretation in grep
Does NOT prevent glob expansion (that's a shell operation)
grep -E ^[0-9] still vulnerable to glob expansion
Key Insight Regex metacharacters like ^, [], - are Basic Regular Expressions. They work without -E. The quoting issue is completely separate - it's about protecting the regex from shell interpretation, not about regex dialect.

---


