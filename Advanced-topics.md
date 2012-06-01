## Multi-Culture Support
The parser is culture-aware. The the **args[]** array passed to **ParseArguments** is a string array, so when the parser loads data into target instance every string undergoes a conversion.
The conversion subdues to current thread culture.

Now suppose you define a target class like this:

```csharp
class Options {
  [Option("v", "value")]
  public double SomeValue { get; set; }
}
```

If your system use a dot as decimal separator and you type the following command line:

```csharp
$ app -v 10,4
```


[TO BE CONTINUED...]