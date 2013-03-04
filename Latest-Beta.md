This page is currently a stub, since no beta version is currently available (on ``master`` branch).

## Future Versions
The founding principle for future evolution is **continuous simplification** for providing the better **API usage** experience to our developers.

Curious? There's a development branch now, [develop-1.9.8-beta](https://github.com/gsscoder/commandline/tree/develop-1.9.8-beta). Anyway due to adaption of [semantic versioning](http://semver.org/) this version will be a ``2.0.*``.

## Current Status

# Stability
To my opinion the library in the development branch is quite stable. A good effort was put in internal refactoring with two common targets: increase stability, increase maintainability since new features are often requested.

# Performance
Since refactoring (both of main and test assemblies) is still not complete, I'm not concerned with performance. Just few numbers 172 tests (some data-driven): less than 6 secs; a single test with verb commands (two parsing passes): few milliseconds...

# Public API
The new version will be **oversimplified** in lot internal and external aspects. It will not be another library, just the same but better and even simpler to use (I hope!)

The new ``CommandLine.Parser`` class is defined as:

```csharp
class Parser
{
public T ParseArguments<T>(string[] args, Action onFail)
  where T : new()

public T ParseArguments<T>(string[] args, Action<string, object> onVerbCommand, Action onFail)
  where T : new()
}
```

As you can seed normal and strict parsing are converged.

Here a common usage scenario without verbs:

```csharp
class Options {
  [Option]
  public bool Verbose { get; set; }

  [Option]
  public string FileName { get; set; }
}

var parser = new Parser(with => {
  with.HelpWriter = Console.Error;
  // allow you to skip the definition of GetUsage with AutoBuild
  with.DynamicAutoBuild = true;
})

var options = parser.ParseArguments<Options>(args, () => Environment.Exit(-1));

// here you can be confident that Option type is properly built up with parsed values
if (options.Verbose)
{
  Console.WriteLine("I'll modify {0}...", options.FileName);
}
```

The new convention of not supplying a prebuilt instance is applied also to verb commands parsing.

If you want know more about what let to this, read [this issue](https://github.com/gsscoder/commandline/issues/59).