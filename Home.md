# Git::Hooks

A Perl framework for implementing Git (and Gerrit) hooks.

## What's this about?

[Git hooks](http://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) are programs you install in Git repositories in order to augment Git's functionality.

The Git::Hooks Perl module is a framework that makes it easier to implement and use Git hooks. It comes with a set of plugins already implementing useful functionality for you to make sure your commits comply with your project policies. As a Git user or a Git server administrator you probably don't need to implement any hooks for most of your needs, just to enable and configure some of the existing plugins.

## Installation

Git::Hooks is installed like any other Perl module. It's easier to use a CPAN client, such as `cpanm` or `cpan`, so that dependencies are installed automatically:

```
$ cpanm Git::Hooks
$ cpan Git::Hooks
```

You can even use it directly from a clone of its Git repository. All you have to do is to tell Perl where to find it by using this in your scripts:

```
use lib '/path/to/clone/of/git-hooks/lib';
use Git::Hooks;
```

## Documentation

The main module documents its [usage](https://metacpan.org/pod/Git::Hooks) in detail. Each plugin is implemented as a separate module under the `Git::Hooks::` namespace. The [Git::Hooks distribution](https://metacpan.org/release/Git-Hooks) comes with a set of plugins and you can find more on [CPAN](https://metacpan.org/search?q=module%3AGit%3A%3AHooks). The native plugins provided by the distrubution are these:

* [CheckAcls](https://metacpan.org/pod/Git::Hooks::CheckAcls) - branch/tag access control
* [CheckCommit](https://metacpan.org/pod/Git::Hooks::CheckCommit) - enforce commit policies
* [CheckFile](https://metacpan.org/pod/Git::Hooks::CheckFile) - check file names and contents
* [CheckJira](https://metacpan.org/pod/Git::Hooks::CheckJira) - integrate with [JIRA](https://www.atlassian.com/software/jira), requiring that issues are cited on commits and imposing restrictions on their state
* [CheckLog](https://metacpan.org/pod/Git::Hooks::CheckLog) - enforce log message policies
* [CheckReference](https://metacpan.org/pod/Git::Hooks::CheckReference) - check reference names
* [CheckRewrite](https://metacpan.org/pod/Git::Hooks::CheckRewrite) - protect against unsafe rewrites
* [CheckWhitespace](https://metacpan.org/pod/Git::Hooks::CheckWhitespace) - detect whitespace errors
* [GerritChangeId](https://metacpan.org/pod/Git::Hooks::GerritChangeId) - insert Gerrit's Change-Ids into commit messages

For a gentler introduction you can try ours tutorials. They have instructions for [Git users](Tutorial-for-Git-users), [Git administrators](Tutorial-for-Git-administrators), and [Gerrit administrators](Tutorial-for-Gerrit-administrators).

## Getting Help

In order to ask questions or to report problems, please, [file an issue at GitHub](https://github.com/gnustavo/Git-Hooks/issues).

## Copyright & License

Git::Hooks is copyright (c) 2008-2017 of [CPqD](http://www.cpqd.com.br).

This is free software; you can redistribute it and/or modify it under the same terms as the Perl 5 programming language system itself. About the only thing you can't do is pretend that you wrote code that you didn't.

## Enjoy!

Gustavo Chaves <[gnustavo@cpan.org](mailto:gnustavo@cpan.org)>

