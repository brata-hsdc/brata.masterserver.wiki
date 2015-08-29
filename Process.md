# HSDC Repository Maintenance and Upkeep

Here is, we hope, just a small amount of process to help keep our brata-hsdc repositories organized.  Please read.  If you have any suggestions, they can be discussed in *`put link to issue here if you start one`*.

## Issues
Track your tasks, bugs, and features/enhancements with the GitHub issue tracking mechanism.  Older issues have been ported over from the Google Code site.  See below for how to handle them on GitHub.

### General

* Attach issues to the repository to which they pertain.
* Create general issues in the `brata-hsdc/brata` repository.
* Create issues that apply to more than one Brata subsystem in each repo, with the `partial` tag and a references to its sister issues.

### Migrating Pre-existing Issues

This pertains to pre-existing issues that were ported from the Google Code site. It could also apply
to issues that would be more appropriately associated with a different repo from the one in which they
were created.

* Create a new issue in the target repo, preferably with the same title as the original issue.
* Add a comment in the original issue that points to the new issue.
    * This is done by typing `brata-hsdc/<reponame>#issueNum` in the comment.
* Start the new issue with a comment that points to the old issue.
    * Again type `brata-hsdc/<reponame>#issueNum` in the comment.
