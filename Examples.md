# Welcome. 
See below for examples of using FluentGit.

# Add some remotes to a repo

``` csharp
    var remotes = new FluentRepo().Load("c:/myrepo/.git")
                                         .Remotes.Add(a =>
                                             a.WithName("fluentgit")
                                              .WithUrl("https://github.com/dazinator/FluentGit.git"))
                                                 .Add(a =>
                                             a.WithName("libgit2sharp")
                                              .WithUrl("https://github.com/libgit2/libgit2sharp.git"));
```