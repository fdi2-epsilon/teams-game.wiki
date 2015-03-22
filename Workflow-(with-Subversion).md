# Introduction
The [GitHub flow] is not something new and it is adopted by various open source and **private** projects in the world using Git as a DVCS.
Also, companies that offer team collaboration tools for commercial software suggest [migrating to Git][migrating] for newer projects and provide support for this kind of flow.

However, if you don't fully understand Distributed Version Control and often forget to push changes upstream, you may prefer to remain on Subversion.

> This guide is for those who want to collaborate using Subversion, if you want to use Git instead, [[click me|Workflow-(with-Git)]]!

*You can also check out [this guide][SVN flow] from GitHub about collaborating with SVN.*

[GitHub flow]:https://guides.github.com/introduction/flow/
[migrating]:https://www.atlassian.com/git/tutorials/migrating-overview
[SVN flow]:https://github.com/blog/1178-collaborating-on-github-with-subversion

# Let's go!

#### Checkout
Start with an empty checkout of the repository, this allows you to later download only what you need.
If you don't do so by omitting `-depth empty` everything will be checked out, including a bunch of unneeded branches made by others for themselves.

```
$ svn co --depth empty https://github.com/fdi2-epsilon/teams-game
Checked out revision 1.
$ cd teams-game
```

> **WAT?** `svn co` is a shortcut for `svn checkout`.

Now, get the main branch with its content, called `trunk`, by using `svn up` (shortcut for `svn update`).
This is mapped to the branch where we have the `HEAD` in Git.

```
$ svn up trunk
A    trunk
A    trunk/README.md
Updated to revision 1.
```

Get an empty checkout of the `branches` directory, this is where all the non-`HEAD` branches live, and where you'll be making your new feature branch.

```
$svn up --depth empty branches
Updated to revision 1.
```

#### Start working on a feature / bugfix
Now you have to create a different branch.
Doing so you won't alter the main branch (`trunk` in SVN), which *should* always compile and pass all the tests.

> Usually, working in your IDE allows you to take these steps without even touching the command line.
> However, you have to know what you are doing to avoid common problems.

Try to embed related issues IDs in your branch name (like `123-fix-bug` or `bug-fix#123`) to allow tools such as [Waffle.io](https://waffle.io) to automatically give issues the "In Progress" status; look at here for more infos: <https://github.com/waffleio/waffle.io/wiki/FAQs#branch-moving>


#### Pushing changes
*todo*

## Need help?
*No problemo!* [[Take a look here|Where-do-I-post-questions?]] for info on how to post a question.