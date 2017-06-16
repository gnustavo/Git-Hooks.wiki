=head1 Introduction

Gerrit is a Git server but since it uses L<JGit|http://eclipse.org/jgit/>
instead of standard Git, it doesn't support the standard Git hooks. It
supports its L<own
hooks|https://gerrit-review.googlesource.com/Documentation/config-hooks.html>
instead.

Git::Hooks supports just three of the many Gerrit hooks so far:
C<ref-update>, C<patchset-created>, and C<draft-published>. The first one is
much like the standard hooks C<pre-receive> and C<update> in that it can
reject pushes when the commits being pushed don't comply. However, since
Gerrit's revision process takes place before the commits are integrated,
it's more useful to enable just the other two.

First, you have to create the same driver script as L<described for the
server|/Server Driver Script>. There is a catch though. Gerrit undefines the
C<HOME> environment variable when it runs, so that when we invoke the C<git>
command inside one of our hooks it won't be able to read the global
configuration file F<$HOME/.gitconfig>. So, you should define HOME in the script
like this (obviously, using the correct value in the assignment):

    #!/usr/bin/env perl
    BEGIN { $ENV{HOME} = '/home/gerrit' }
    use Git::Hooks;
    run_hook($0, @ARGV);

Then we must create the symlinks from the hook names to the driver
script. However, in Gerrit there's a single F<hooks> directory per server,
instead of one per repository. Normally, when you install Gerrit, the hooks
directory isn't created. It should be created below the Gerrit's site
directory. Create it and the two symlinks like so:

    $ cd .../gerrit-site
    $ mkdir hooks
    $ cd hooks
    $ ln -s /usr/local/bin/githooks.pl patchset-created
    $ ln -s /usr/local/bin/githooks.pl draft-published

The C<patchset-created> hook is invoked when you push a patchset to Gerrit
for revision, but Git::Hooks only enable it for non-draft patchsets, because
draft patchsets can only be reviewed by their onwners and invited
reviewers. The C<draft-published> hook is invoked when you publish a
draft-patchset. Both hooks run asynchronously so that they can't reject the
push. Instead, they review the patchset as a normal reviewer would, casting
a positive or negative vote, depending on the result of the checks made by
the enabled plugins.

All the (standard) Git::Hooks plugins that attach to the C<pre-receive> and
C<update> hooks also attach themselves to both the C<patchset-created> and
the C<draft-published> hooks, so that you can use the L<same configuration
we did above|/Server Configuration>.

You have to do a little extra configuration in the C<githooks.gerrit>
section:

    [githooks "gerrit"]
            url  = https://gerrit.cpqd.com.br
            username = gerrit
            password = a-very-large-and-difficult-to-crack-password
            votes-to-approve = Verification+1
            votes-to-reject = Verification-1

The three options C<url>, C<username>, and C<password> tell where to connect
to Gerrit and with which user's credentials. This is the user that will
appear to be making comments and reviewing the patchsets.

Then you have to tell Git::Hooks how it should vote to approve and to reject
a change using the options C<votes-to-approve> and C<votes-to-reject>. In
the example above you tell Git::Hooks to cast a +1 in the C<Verification>
label to approve the change and to cast a -1 in the same label to reject
it. You may cast multiple votes in multiple labels by separating the vote
specifications with commas.

Gerrit has a notion of a hierarchy of repositories (called 'projects' in
Gerrit). Gerrit's own configuration uses this hierarchy so that child
repositories inherit their ancestor's configuration. Git's own configuration
mechanism has no such notion, but you can fake it using the same L<include
mechanism discussed above|/Distributed configuration>. But you have to do it
manually, though.

