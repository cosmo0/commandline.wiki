## Strict Parsing
If your application cannot recover after a failed parsing, entrust strict parsing.
```csharp
var options = new Options();
// Parse in 'strict mode', success or quit
if (CommandLineParser.Default.ParseArgumentsStrict(args, options))
{
  // Domain logic here
}
```
