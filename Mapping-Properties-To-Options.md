# Mapping Properties to Options
You can map almost any data type to command line option.

## Scalar
Scalar values are mapped using OptionAttribute type. Let's define a string option.

```csharp
class Options
{
  [Option("p", "person-to-greet", DefaultValue="World")]
  public string PersonToGreet { get; set; }
}
```

Everything passed to ``-p`` or ``--person-to-great`` option will be loaded into ``Options::PersonToGreat`` instance property. This option is not required (default ``Required = false``) ...

[to complete...]