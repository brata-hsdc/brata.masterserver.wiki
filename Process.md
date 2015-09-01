HSDC Repository Maintenance and Upkeep
======================================

Here is, we hope, just a small amount of process to help keep our brata-hsdc repositories organized.  Please read.  If you have any suggestions, they can be discussed in *`put link to issue here if you start one`*.

# Issues

Track your tasks, bugs, and features/enhancements with the GitHub issue tracking mechanism.  Older issues have been ported over from the Google Code site.  See below for how to handle them on GitHub.

## General

* Attach issues to the repository to which they pertain.
* Create general issues in the `brata-hsdc/brata` repository.
* Create issues that apply to more than one Brata subsystem in each repo, with the `partial` tag and a references to its sister issues.

## References

Please take advantage of cross-referencing related issues when needed.

* In the same repository, this is done by typing `#issueNum`, where `issueNum` is the number of the related issue.
* To reference an issue in another repository, this is done by typing `brata-hsdc/<reponame>#issueNum` in the comment.

## Migrating Pre-existing Issues

This pertains to pre-existing issues that were ported from the Google Code site. It could also apply
to issues that would be more appropriately associated with a different repo from the one in which they
were created.

* Create a new issue in the target repo, preferably with the same title as the original issue.
* Add a comment in the original issue that points to the new issue.
* Start the new issue with a comment that points to the old issue.

# Issue Process

Moved [here](../Quick-Start).

# Labels

Moved [here](../Labels).

# Wiki

## Inline Images

A couple observations until someone else tries and succeeds:

* (TODO: Are we standardizing on graphml files for our sources?)
* We can't link to images stored in the repository using relative paths; need to use absolute paths.
* We can't link to SVG files; the graphml files need to be saved as PNG files to show up in the wiki.
