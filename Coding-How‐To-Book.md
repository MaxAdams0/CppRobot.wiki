C++ is a very complicated language! Since its creation in 1985 by [Bjarne Stroustrup](https://en.wikipedia.org/wiki/Bjarne_Stroustrup). C++ is a low-level language, which means there are many extra steps to complete a task, for the sake of memory and processing efficiency. Since there are many somewhat confusing systems and syntax in C++, I have compiled a bunch of helping hands. 

If you have never programmed in C++, [here is a basic syntax guide](https://www.codecademy.com/learn/c-plus-plus-for-programmers/modules/basic-syntax-in-cpp/cheatsheet). 

If you have never worked with a low-level programming language, or you don't even know what that means, please [watch this](https://youtu.be/ZzaPdXTrSb8?t=1160) on your own time. 

There *is* an expectation that you already know how to code, because there are many things we need to do in this club year-round, and there is not enough time or people to teach everything. Trust me, Freshman and Sophmore me would wish I had that too!

# General Guidlines
It is very important for our codebase to be uniform, so that any club member reading the code, or even other clubs, can read our code and understand it from a glance. Therefore, here are a few syntax-related guidelines when coding.
- Do not use namespaces (i.e `using namespace std;`). If you need to access something from another namespace, access it directly using the `namespace::function()` format.
- Add comments at all times, even if obvious. Additionally, use `//` for random or single-line comments, and `/* */` for comments which describe a defined function (this makes it so when you hover over it, the comment is the function's description). Make sure that every comment is padded by one space (i.e. `// This or /* This */`, NOT LIKE `//This or /*This*/`
- Make sure you're using tabs with tab size set to 4. If you don't know how, [lookey here](https://code.visualstudio.com/docs/editor/codebasics#:~:text=You%20can%20click%20on%20the,between%20tab%20stops%20and%20spaces.).

If something specific is not listed here, just make sure it looks like the rest.

# C++ Specifics
## Arrow Operators (`->`)
Arrow Operators are used to access members of a structure through a pointer. This is very similar to Dot Operators, except it uses pointers and does not copy the value.

## Structures (`struct`)
A structure, also knows as a struct in syntax, is a way to group several related variables into one place. For example, a struct 'Student' could have an `string 'name'`, `integer 'grade'`, and `double 'GPA'`.

A member is simply a variable that is define (notice I didn't say initialized), in the struct.

## Pointers (`*`)
A pointer is simply a reference in memory to a value. So, if you had an `integer 'GPA'`, a pointer could look in memory, find the variable, and grab its value without having to actually store that value anywhere. This is way more memory efficient, which is why it is used.