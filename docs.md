### parameters.json - structure, example, explanation
```json
{
    "syntax": [
        ["rm", "<id>"],
        ["rm", "<from>", "<to>"],
        ["<id>"],
        []
    ],
    "description": [],
    "method": [
        "rm",
        "rm",
        "open",
        "list"
    ]
}
```
**"syntax"** describes the possible order of arguments passed and what method they will call. In order to know what method should be run, we use pattern matching. All possibilities of the syntaxes array are matched to the input given, and if one fits, we will call that method. When a pattern of the array is matched, its index is taken and the method in the "method" is called accordingly. Arguments with "<>" around them are placeholders, which will be parameters that get passed to the method where the pattern matching was successful. If no match was found, we display the usage/ help.

**Keep in mind**: we go through the pattern matching process from top to bottom, meaning it can happen that the input matches with something that is not intended. The matching process terminates after it found a match. Design the order of your syntaxes as best as possible. The naming of the placeholders doesnt affect anything in the method or the parameters passed. You can name them just for the help command (usage display) to be prettier.

For **example**, the first element of the array is "", which stands for: if there was no argument passed, then case 0 is called. When we look at the second element, which is "rm <from> <to>", this means that if the input has "rm" as the first argument and any two arguments, this method is called. Easy right?

**"method"** are the methods that get called when a pattern is matched. If there were placeholders used, then we will pass them on. The method that gets called has to handle the parameters passed on their own.

**"description"** is the list of descriptions for every syntax/ option. These are displayed when using "--help" argument. Every element in "syntax" needs a description. The descriptions in the list have to have the same order as the syntaxes, so that e.g. syntax on position 3 has the description in position 3.