# Mapping Properties to Options
You can map almost any data type to command line option.

## Scalars
Scalar values are mapped using OptionAttribute type. Let's define a string option.

```csharp
class Options
{
  [Option("p", "person-to-greet", DefaultValue="World")]
  public string PersonToGreet { get; set; }
}
```

Everything passed to ``-p`` or ``--person-to-great`` option will be loaded into ``Options::PersonToGreat`` instance property. This option is not required (default ``Required = false``), so if not specified the property will contain the string "World".

Both ``app -p Jhonny`` and app ``--person-to-great Jhonny`` will be accepted.

You can map without problems also enum and nullable values:

```csharp
enum GreetType
{
  Hello,
  Bye,
  Regards
}

class Options
{
  [Option("g", "greet-type")]
  public GreetType SpecifiedGreetType { get; set; }

  [Option("t", "times-to-greet")]
  public int? TimesToGreet { get; set; }
}
```

When specifying enum values, you don't need to respect case. Both ``app -g bye`` and ``app --greet-type REGARDS`` are allowed.

## Arrays
To map an array you need to use OptionArrayAttribute type as in following sample:

[to be continued...]