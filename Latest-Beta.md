This page is currently a stub, since no beta version is currently available (on ``master`` branch).

## Future Versions
The founding principle for future evolution is **continuous simplification** for providing the better **API usage** experience to our developers.

Curious? There's a development branch now, [develop-1.9.8-beta](https://github.com/gsscoder/commandline/tree/develop-1.9.8-beta). Anyway due to adaption of [semantic versioning](http://semver.org/) this version will be a ``2.0.*``.

## Current Status

# Read this first
- Since the development branch is in place, I'll not remove this page.
- The development branch was abandoned as explained [here](https://github.com/gsscoder/commandline/issues/67).
- _A new kernel is actively written_ (outside the repository) and will in the `master` branch as soon as possibile (it will be ``2.0.*``).

# Warning
At the moment heavy refactoring is occurring, the the latest feature branch (e.g. __kernel-refactXXX__) could also be in a not buildable state. __develop-1.9.8-beta instead will be buildable.__

# Stability
To my opinion the library in the development branch is quite stable. A good effort was put in internal refactoring with two common targets: increase stability and maintainability since new features are often requested.

# Performance
Since refactoring (both of main and test assemblies) is still incomplete, I'm not concerned with performance. Just few numbers, 172 tests (some data-driven): less than 6 secs; a single test with verb commands (two parsing passes): few milliseconds...

# Public API
The new version will be **oversimplified** in various internal and external aspects. This will not lead to a brand new library, just the same but better and even simpler to use (I hope!).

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

As you can see normal and strict parsing are converged.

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

## Get It

```
$ git clone -b develop-1.9.8-beta https://github.com/gsscoder/commandline.git commandline-198beta
```

I've not time to check the rake script in this branch, the project will be always buildable from VisualStudio or MonoDevlop.