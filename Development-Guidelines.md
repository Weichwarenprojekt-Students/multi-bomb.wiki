# Git-flow-Workflow

The master branch only holds working versions of the project. The develop branch is the branch we will be working on. When implementing a new feature you start with a feature branch based on the develop branch.

The name of the feature branch will be feature/name-of-the-issue-in-kebab-case. If you work on an issue named "Project Base" the name of the branch would look like that: `feature/project-base`. If the issue is finished, your feature branch will be merged into the develop branch.

# Commit Style

```
type(scope): message

body
```
* types: feat, fix, style, refactor
* scope: e.g. editor (just the package you are working on) or * for general changes
* message: a short description of the changes
* body: an optional longer description

# Docstrings

Every docstring should contain a general description of the function, a description of the parameters and a description of the return value.

```
/**
 * Add two integers
 *
 * @param param1 description for first parameter
 * @param param2 description for second parameter
 * @return the sum of param1 and param2
 */
public int add(int param1, int param2) {
    return param1 + param2;
}
```

# Line Length
If a function call exceeds the maximum line length, for example:
```
int sum = Math.sum(param1, param2, param3, param4, param5, param6, ...);
```
you should add some linebreaks to make it look like the following:
```
int sum = Math.sum(
    param1,
    param2,
    param3,
    param4,
    param5,
    param6,
    ...
);
```


