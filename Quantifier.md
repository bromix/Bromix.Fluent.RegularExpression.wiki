# ZeroOrMore

Represents zero or more occurrences of the previous element.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.ZeroOrMore);
```

Result: `\d*`

# ZeroOrMoreLazy

Represents zero or more occurrences of the previous element, matched lazily.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.ZeroOrMoreLazy);
```

Result: `\d*?`

# OneOrMore

Represents one or more occurrences of the previous element.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.OneOrMore);
```

Result: `\d+`

# OneOrMoreLazy

Represents one or more occurrences of the previous element, matched lazily.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.OneOrMoreLazy);
```

Result: `\d+?`

# Optional

Represents zero or one occurrences of the previous element.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.Optional);
```

Result: `\d?`

# Exactly

Represents exactly the specified number of occurrences of the previous element.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.Exactly(4));
```

Result: `\d{4}`

In the case of exactly one, the API will omit the quantifier.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.Exactly(1));
```

Result: `\d`

# AtLeast

Represents at least the specified number of occurrences of the previous element.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.AtLeast(4));
```

Result: `\d{4,}`

In the case of at leaset zero, the API will use the quantifier for `ZeroOrMore`.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.AtLeast(0));
```

Result: `\d*`

In the case of at leaset one, the API will use the quantifier for `OneOrMore`.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.AtLeast(1));
```

Result: `\d+`

# AtMost

Represents at most the specified number of occurrences of the previous element.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.AtMost(4));
```

Result: `\d{,4}`

In the case of at leaset one, the API will use the quantifier for `Optional`.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.AtMost(1));
```

Result: `\d?`

# Range

Represents a specific range of occurrences of the preceding element.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.Range(1,4));
```

Result: `\d{1,4}`

In the case that min and max are equal, the API will use the quantifier for `Exactly`.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.Range(2,2));
```

Result: `\d{2}`

In the case of a range from 0 to 1, the API will use the quantifier for `Optional`.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.Range(0,1));
```

Result: `\d?`

In the case of a range from 0 to any value, the API will use the quantifier for `AtLeast`.

```csharp
var pattern = Pattern
    .With()
    .Digit(Quantifier.Range(0,10));
```

Result: `\d{,10}`
