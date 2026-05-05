## Version 1.0.0
- inputs to syntax matching
- render pretty help screen, with syntax and descriptions given
- dynamic script imports and execution
- documentation started, not yet finished

## Version 1.0.1 (WIP)
- debugging messages for pattern matching (set debug to True when running ```match()```)
- returns with statuscode
    - 0 = everythings fine
    - 1 = something not quite right, display hepl notice
    - print returned string with filename
- scripts dependencies (but still not very beautiful)
- print syntax similarities on missspellings
    - checks from left to right
    - NOT the structure or overall amount of similar characters
- when matching but not enough args, show whats missing
    - amount
    - which args specifically
    - shows you the syntax closest to whats given
- import todo: update docs