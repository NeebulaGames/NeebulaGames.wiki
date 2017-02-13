# Neebula Games C++ conventions

Here are collected different C++ conventions used in our non-UE4 projects.

## Naming conventions

- All the names use camelCase style.
- Variables:
  * **Public**: `VariableName`.
  * **Protected**: `variableName`.
  * **Private**: `_variableName`.
- Parameters follow lowerCamelCase style (*parameterName*).
- Functions:
  * **Public**: `FunctionName`.
  * **Protected**: `functionName`.
  * **Private**: `functionName`.
- Never use prefixes, just use _ for private variables.

Variable, method, and class names should be clear, unambiguous, and descriptive. The greater the scope of the name, the greater the importance of a good, descriptive name. Avoid over-abbreviation.

All variables should be declared one at a time so that a comment on the meaning of the variable can be provided.

All functions that return a bool should ask a true/false question, such as `IsVisible()` or `ShouldClearBuffer()`.

A procedure (a function with no return value) should use a strong verb followed by an Object. An exception is if the Object of the method is the Object it is in; then the Object is understood from context.

## Const correctness

*const* is documentation as much as it is a compiler directive, so all code should strive to be const-correct.

This includes passing function arguments by const pointer or reference if those arguments are not intended to be modified by the function, flagging methods as const if they do not modify the object, and using const iteration over containers if the loop isn't intended to modify the container.

```c++
void SomeMutatingOperation(T1& OutResult, const vector<int>& InArray); // InArray will not be modified by SomeMutatingOperation, but OutResult probably will be`

void T1::SomeNonMutatingOperation() const {} // This function won't modify the type it is invoked in

vector<string> StringArray;
for (const string& : StringArray)
{
    // The body of this loop will not modify StringArray
}
```

Put the const keyword on the end when making a pointer itself const (rather than what it points to). References cannot be 'reassigned' anyway, and so cannot be made const in the same way.

```c++
// Const pointer to non-const object - pointer cannot be resassigned, but T can still be modified
T* const Ptr = ...;

// Illegal
T& const Ref = ...;
```

## Code Formatting

### Braces `{ }`

Braces are not required in single-statements, but the statement must be placed in a new line. The opening brace must be also placed in a new line.

```c++
if (condition) // Single-statement
    Statement();

if (condition) // Multi-statement
{
    Statement1();
    Statement2();
}
```

### Tabs

- Indent code by execution block.
- Use tabs instead of spaces.