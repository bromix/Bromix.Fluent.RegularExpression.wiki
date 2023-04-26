# Literal

Appends a literal string to the current pattern.

```csharp
var pattern = Pattern
    .With()
    .Literal("Hello");
```

Result: `Hello`

# Digit

Returns a pattern that matches any digit character.

```csharp
var pattern = Pattern
    .With()
    .Digit();
```

Result: `\d`

# Word

Returns a pattern that matches any word character.

```csharp
var pattern = Pattern
    .With()
    .Word();
```

Result: `\w`

# Group

Returns a pattern that matches the pattern in the group.

```csharp
var pattern = Pattern
    .With()
    .Group(g => g.Digit(Quantifier.Exactly(4)));
```

Result: `(\d{4})`

# Named Group

Returns a pattern that matches the pattern in the named group.

```csharp
var pattern = Pattern
    .With()
    .Group("Year", g => g.Digit(Quantifier.Exactly(4)));
```

Result: `(?<Year>\d{4})`

# StartOfLine

Appends the "^" anchor to the current pattern to match the start of a line.

```csharp
var pattern = Pattern
    .With()
    .StartOfLine();
```

Result: `^`

# EndOfLine

Appends the "$" anchor to the current pattern to match the end of a line.

```csharp
var pattern = Pattern
    .With()
    .EndOfLine();
```

Result: `$`

# OneOf

## Literals

This function returns a pattern that matches the first, second, or any additional literal provided.

```csharp
var pattern = Pattern
    .With()
    .OneOf("Hello", "World"));
```

Result: `(Hello|World)`

```csharp
var pattern = Pattern
    .With()
    .OneOf(Quantifier.OneOrMore, "Hello", "World"));
```

Result: `(Hello|World)+`

## Character Class

This function returns a pattern that matches the first, second, or any additional characters provided. It is a shorthand
function for a character class.

```csharp
var pattern = Pattern
    .With()
    .OneOf('a', 'b', '-', '+'));
```

Result: `[az-+]`

```csharp
var pattern = Pattern
    .With()
    .OneOf(Quantifier.OneOrZero, 'a', 'b', '-', '+'));
```

Result: `[az-+]+`

## Pattern

It's also possible to create a `OneOf` based on additional patterns.

```csharp
var pattern = Pattern
    .With()
    .OneOf(
        p => p.Digit(),
        p => p.Word()
    ); 
```

Result: `((\d)|(\w))`