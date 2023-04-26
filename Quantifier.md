# ZeroOrMore

Represents zero or more occurrences of the previous element.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.ZeroOrMore)
```

Result: `\d*`

# ZeroOrMoreLazy

Represents zero or more occurrences of the previous element, matched lazily.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.ZeroOrMoreLazy)
```

Result: `\d*?`

