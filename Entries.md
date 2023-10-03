# Key

The keys of every entry in each localization file follows a rule:

## Separator
- The Key should be seperated by `.`:

Examples:
```C#
"Game.Item.Coin.name" // seperated to Game->Item->Coin->name
"Game-Item-Coin-name" // valid, but consider the entire string (`Game-Item-Coin-name`)
                      // as the name of the first and only class
```

## First class name (top domain name)
- All First class should have the same name

The name of the top domain can be set up in Localization Manager

Examples:

Consider the First class of all keys are defined as "Game":
```C#
"Game.Item.Coin.name" // seperated to Game->Item->Coin->name
"Other.Item.Coin.name" // Will not be recognized when building Trie for the translation keys
```


# Value

## Escapes

### Color Pattern

### Content Reference

### Dynamic Value
