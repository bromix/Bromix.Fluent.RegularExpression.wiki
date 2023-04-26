# Range

Adds a range of characters to the character class.

```csharp
var pattern = Pattern
    .With()
    .CharacterClass(cc => cc.Range('a', 'z'));
```

Result: `[a-z]`

```csharp
var pattern = Pattern
    .With()
    .CharacterClass(Quantifier.OneOrMore, cc => cc.Range('a', 'z'));
```

Result: `[a-z]+`

# OneOf

Adds a set of characters to the character class.

```csharp
var pattern = Pattern
    .With()
    .CharacterClass(cc => cc.OneOf('a', 'b', '-', '+'));
```

Result: `[az-+]`

```csharp
var pattern = Pattern
    .With()
    .CharacterClass(Quantifier.OneOrMore, cc => cc.OneOf('a', 'b', '-', '+'));
```

Result: `[az-+]+`