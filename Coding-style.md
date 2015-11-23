The coding style of this project is basically the default Xcode swift style with some personal preferences.
To mention:

- indent by tabs
- open { on the same line as methods or keywords
- leave a space when opening ( of a method that has parameters, and don't leave any space otherwise
- the first line of a method should be empty if: 
    *the code is long and makes it indistinguishable from the method name; 
    *the method has more than 2-3 lines
- 'else {' should be on a new line, unless the code inside 'if else' has only one line. 'else if' always on a new line. Helps for readability, doesn't matter is not consistent
- protocols must be implemented in extensions in the same class where are needed, not with MARKs
- leave an empty line between methods, but two before a MARK and one after
- code should not exceed much the page guideline. long methods should be split in multiple lines
- use RCLog instead print because it shows you the file and line numbers
- do not use 'self' unless you are in a closure and is really necessary