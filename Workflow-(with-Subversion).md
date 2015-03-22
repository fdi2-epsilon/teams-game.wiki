# Introduction
The [GitHub flow] is not something new and it is adopted by various open source and **private** projects in the world using Git as a DVCS.
Also, companies that offer team collaboration tools for commercial software suggest [migrating to Git][migrating] for newer projects and provide support for this kind of flow.

However, if you don't fully understand Distributed Version Control and often forget to push changes upstream, you may prefer to remain on Subversion.

> This guide is for those who want to collaborate using Subversion, if you want to use Git instead, [[click me|Workflow-(with-Git)]]!

*You can also check out [this wonderful guide][SVN flow] from GitHub about collaborating with SVN.*

[GitHub flow]:https://guides.github.com/introduction/flow/
[migrating]:https://www.atlassian.com/git/tutorials/migrating-overview
[SVN flow]:https://github.com/blog/1178-collaborating-on-github-with-subversion

# Let's go!

#### Checkout
Start with an empty checkout of the repository, this allows you to later download only what you need.
If you don't do so by omitting `-depth empty` everything will be checked out, including a bunch of unnecessary branches made by others for their fixes.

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
$ svn up --depth empty branches
Updated to revision 1.
```

#### Start working on a feature / bugfix
Now you have to create a different branch.
Doing so you won't alter the main branch (`trunk` in SVN), which *should* always compile and pass all the tests.

> Usually, working in your IDE allows you to take these steps without even touching the command line.
> However, you have to know what you are doing to avoid common problems.

Try to embed related issues IDs in your branch name (like `123-fix-bug` or `bug-fix#123`) to allow tools such as [Waffle.io](https://waffle.io) to automatically give issues the "In Progress" status; look at here for more infos: <https://github.com/waffleio/waffle.io/wiki/FAQs#branch-moving>

So... be sure that `trunk` is up to date with `svn up trunk`, then `svn copy` its content to a subfolder of `branches` to create a new branch with the name of that folder.

```
$ svn up trunk
At revision 1.
$ svn copy trunk branches/bug-fix#123
A         branches/bug-fix#123
$ svn commit -m 'Added bug-fix#123 branch'
Adding         branches/bug-fix#123

Committed revision 2.
```

> You can also start writing your own code after you made a branch without committing it.
> This will keep the repository history clean, but other people and services won't see
> your branch until you commit it.

#### Do your changes
Add features, fix bugs and make plenty of commits along the way.

Here we change a file:

```
$ svn status
M       something.txt
$ svn commit -m 'Updated something.txt'
Sending        bug-fix#123/something.txt
Transmitting file data ...
Committed revision 3.
```

And here we add something new:

```
$ svn status
?       test
$ svn add test
A         test
A         test/blabla.txt
$ svn commit -m 'Added random files'
Adding         bug-fix#123/test
Adding         bug-fix#123/test/blabla.txt
Transmitting file data .
Committed revision 4.
```

#### Merging changes
Once you have made your changes and committed them to your branch, you want them to merge into the `trunk` and delete your branch. The best way to do so is to make a Pull Request through the web interface.

> With a Pull Request, the team can review your changes, comment your code and allow them into the `trunk`, CI tools can also make automated builds to verify that the resulting merge will compile and pass tests.

To make a Pull request, do the following, as better explained in the SVN flow guide linked at the beginning:

1. From the web interface, browse to your topic branch and click on the Pull Request button to the right.
2. Fill out the Pull Request with a description of changes in your branch.
3. Discuss the changes with your team, you can also comment single lines inside commit changes and add more commits to the topic branch.
4. Once everything is OK, merge your Pull Request and delete the topic branch from the web interface.

Your changes will now be in the `master` (in Git / GitHub, `trunk` in SVN); use `svn update` to bring your checkout up to date!

## Need help?
*No problemo!* [[Take a look here|Where-do-I-post-questions?]] for info on how to post a question.