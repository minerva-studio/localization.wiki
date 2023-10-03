# Key

The keys of every entry in each localization file follows a rule:

- The Key should be seperated by `.`:

Examples:
```C#
"Game.Item.Coin.name" // seperated to Game->Item->Coin->name
"Game-Item-Coin-name" // valid, but consider the entire string (`Game-Item-Coin-name`)
                      // as the name of the first and only class
```
- All 