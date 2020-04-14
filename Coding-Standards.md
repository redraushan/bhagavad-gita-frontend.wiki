## Introduction
This document serves as the complete definition of our coding standards for source code in the JavaScript programming language.

Like other programming style guides, this document focuses primarily on the hard-and-fast rules that we follow universally.

## 1. Source file basics
1.1 File names must be all lowercase and may include underscores `(_)` or dashes `(-)`, but no additional punctuation. Follow the convention that your project uses. Filenames’ extension must be `.js`.

**1.2 File extensions in import paths**
<br />
The `.js` file extension is not optional in import paths and must always be included.
<br /><br />
Incorrect: `import '../directory/file';`

Correct: `import '../directory/file.js';`

**1.3 Importing the same file multiple times**
<br />
Do not import the same file multiple times. This can make it hard to determine the aggregate imports of a file.
Imports have the same path, but since it doesn't align it can be hard to see.

```javascript 
import {short} from './long/path/to/a/file.js';
import {aLongNameThatBreaksAlignment} from './long/path/to/a/file.js';
```

**1.4 Naming module imports** <br />
Module import names `(import * as name)` are lowerCamelCase names that are derived from the imported file name.

```javascript
import * as libString from './lib/string.js';
import * as math from './math/math.js';
import * as vectorMath from './vector/math.js';
```
## 2. Braces
**Braces are used for all control structures** <br />
Braces are required for all control structures (i.e. if, else, for, do, while, as well as any others), even if the body contains only a single statement. The first statement of a non-empty block must begin on its own line.

Disallowed:
```javascript
if (someVeryLongCondition())
  doSomething();

for (let i = 0; i < foo.length; i++) bar(foo[i]);
```
Exception: A simple if statement that can fit entirely on a single line.
```javascript
if (shortCondition()) foo();
```

## 3. Semicolons are required
Every statement must be terminated with a semicolon.

## 4. Local variable declarations
**4.1 Use const and let** <br />
Declare all local variables with either `const` or `let`. Use `const` by default, unless a variable needs to be reassigned. The `var` keyword must not be used.

**4.2 One variable per declaration** <br />
Every local variable declaration declares only one variable: declarations such as `let a = 1, b = 2; `are not used.