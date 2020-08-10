# Style Guide
Any time more than a single author is involved in a project, differences in preference can diminish the code's readability. Here is the place to read up on all stylistic choices that we agree upon.

## Function and Variable Names
In order to make functions and variables immediately distinguishable, function names are written in [camelCase](https://en.wikipedia.org/wiki/Camel_case) while variable names are written in [snake_case](https://en.wikipedia.org/wiki/Snake_case).

```c++
double addNumbers(double first_number, double second_number){
  return (first_number + second_number);
}
```

## Indents
Two-space indentation is used. Make sure you are not using tabs.

## Commit messages
Much of this section is based on [this article](https://www.freecodecamp.org/news/writing-good-commit-messages-a-practical-guide/) written by Bolaji Ayodeji.

Commit messages consist of a summary line and - if necessary - a body that contains further explanation. Summary line and body **must** be separated by an empty line, in order to allow processing by external programs.
### Summary Line
* Contains a short and precise summary of the changes
* No longer than 50 characters, unless clarity can be greatly improved
* Written in the imperative, i.e., `Fix issue` rather than `Fixed issue` or `Fixes issue`, in order to keep commit messages consistent with automatically generated commit messages, for instance `Merge pull request...`
* Always begins with a verb, typically but not exclusively "fix", "add", "remove", "change"
### Body
* Contains information on the changes
* Wraps after about 72 characters

When committing via the console, `git commit` will open the default editor and allow writing a commit message. Alternatively, `git commit -m "Summary Line"` or `git commit -m "Summary Line" -m "Body"` can be used.