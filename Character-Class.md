# Range

Adds a range of characters to the character class.

```csharp
var pattern = Pattern
    .With()
    .CharacterClass(cc => cc.Range('a', 'z'));
```

Result: `[a-z]`