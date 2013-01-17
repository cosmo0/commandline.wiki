From __Version 1.9.4.91__ you get the opportunity to define a syntax similar to git or other popular command line tools.

```
$ git commit -a
$ git push -u origin commit
$ git tag -a tagname -m 'Tag Description'
```

__commit__, __push__, and __tag_ are all verb commands. The options that follows are options ordinary, defined as specified in [Mapping Properties To Options](Mapping-Properties-To-Options).

To begin we will define three ordinary options class:

```csharp
class CommitSubOptions
{
  [Option('a', "all", HelpText="Tell the command to automatically stage files.")]
  public bool All { get; set; }
  // Remainder omitted
}

class PushSubOptions
{
  // Remainder omitted
}

class TagSubOptions
{
  // Remainder omitted 
}
```

If the remainder were not omitted, ```XXXSubOptions::GetUsage()``` would not have been defined. Now we can define the master options class that will host all these sub options.

```csharp
class Options
{
  public OptionsWithVerbsHelp()
  {
    CommitVerb = new CommitSubOptions {Patch = true};
  }
 
  [VerbOption("commit", HelpText = "Record changes to the repository.")]
  public CommitSubOptions CommitVerb { get; set; }

  [VerbOption("push", HelpText = "Update remote refs along with associated objects.")]
  public PushOptions AddVerb { get; set; }
 
  [VerbOption("tag", HelpText = "Update remote refs along with associated objects.")]
  public TagSubOptions CloneVerb { get; set; }
}
```