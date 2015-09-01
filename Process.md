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

## Issue Process

### References:

* https://guides.github.com/features/issues/
* https://github.com/blog/1506-closing-issues-via-pull-requests

### Creating an issue:

1. Press **New Issue**.
1. Enter the title and comment. For defects, it helps to provide enough information so you don't get asked questions later, for instance including steps to reproduce the issue as well as anything significant about your situation such as running on a test system or your own personal development hardware.
1. Click **Labels** on the right-hand side and select at least the following. (See below for more information on labels.)
    * One `type` label.
    * One `priority` label (generally `medium`).
    * One `est` label.
    * Briefly look through the remaining labels and apply any that are appropriate using the guidance below.
1. Press **Submit new issue**.

### Working an issue:

1. Modify the issue.
1. Set the **Assignee** to yourself.
1. Apply the `state:2-in-work` label.
1. Briefly look through the remaining labels and apply any that are appropriate using the guidance below.
1. Add an additional comment only if necessary.
1. Clone the repository if you have not done so already. See **Listing 1** below for example commands.
1. Configure your name, e-mail, and push.default as shown in **Listing 1** if not already done.
1. Create an issue branch for your issue and switch to it with `git checkout -b`. This branch is local to your clone, so it will not appear on the GitHub repository browser.
1. Work the issue. Commit and push changes as you go.
1. When you have fixed the issue, commit changes with the following commit message: `Fixed Issue #nn` This format is important for GitHub to track commits to automatically close issues. (TODO: This might not be necessary here because we supply a comment for the pull request as well. If we don't need this, then remove from Listing 1 as well.)
1. Test your changes sufficiently to make sure they work.

**Listing 1**: Example commands to set up for working Issue 9876.
```
$ git clone https://github.com/brata-hsdc/brata.masterserver.git
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
$ git config --global push.default current
$ git checkout -b fix_pebkac_error_issue9876
$ nano -w path/to/file.txt
$ git add path/to/file.txt
$ git commit -m 'Fixed Issue #9876: Added else case.'
$ git push origin
$ nano -w path/to/file.txt
$ git add path/to/file.txt
$ git commit -m 'Fixed Issue #9876: Forgot a comma.'
$ git push origin
```

### Completing an issue:

1. Edit the issue in the issue tracker.
1. Remove the `state:2-in-work` label and apply the `state:3-resolved` label.
1. Briefly look through the remaining labels and apply any that are appropriate using the guidance below.
1. Add any additional comments as necessary.
1. In the repository browser, switch to your issue branch.
1. Press the green *Compare & pull request** button.
1. Supply a comment in the following format before creating the pull request: `Fixed Issue #<nn>: <summarize changes>` This format is important for GitHub to track commits to automatically close issues.
1. Review your own changes to make sure you're happy with them.
    * Proofread commit messages.
    * Check file headers.
    * Ensure you don't have any sensitive words.
1. Press the green **Create pull request** button.
1. Wait for folks to review the pull request. Incorporate review comments as they come up on the same issue branch. Additional commits that are pushed will automatically be added to the pull request.
1. Move onto the next issue and let the integration branch maintainer pull your branch.

# Labels

Labels are used to track issues. Once we establish a good set of working labels and have issues tagged to them, I recommend we don't delete any obsolete labels; instead, we establish a convention and rename labels to set a designated prefix to indicate they're obslete. Maybe `[OBE]` or `[obsolete]`.

Initial uppercase labels are legacy labels imported from Google Code that no longer appear to be needed. Need to discuss and remove eventually.
* `Component-...` - With GitHub we have issue trackers for each repository, so these tags are no longer necessary as we migrate open issues to their respective repositories.
* `OS-...` - I really didn't see any need for these since we were tracking with the `Component-...` labels. I believe most of these were given to us by Google Code.

## Core Labels

We propose keeping the set of core labels consistent across all repositories.

We propose the following core labels:

* **Required Labels** - One label from each of these sets is required on every issue.
    * `state...` - These labels need to be reviewed and agreed-upon for our workflow. We probably don't need all of these.
        * (no state) - All newly-created issues start in the **submitted** state and taken from there. Anything past this state needs to have an assignee set.
        * `in work` - Indicates the issue is being worked, whether it is currently under investigation or a known fix is being implemented.
        * `resolved` - Indicates work has been completed and the author believes it will work. The Pull Request continues further work necessary prior to merging the code changes.
    * `type...` - Indicates the type of the issue.
    * `priority...` - Supply this as a best guess when creating a new issue. Labels can be changed at any time as priorities shift.
        * Most issues should be `medium` priority unless there is a reason to go higher or lower.
        * Anything that's `low`-priority is OK to slip to the next release, i.e. we can get by without it for the current year's challenge. This applies to any bells and whistles as well as anything with a known and documented workaround.
    * `est ...h` - Estimates how much effort is required to work this issue. The best time to set this is when creating a new issue. No single issue should exceed 15 hours of estimated time.
* **Additional Labels** - The following labels are required on an issue as-needed.
    * `duplicate` - The issue is being closed due to being a duplicate of another issue. The comments for the duplicate must reference the issue number to which this one is being closed. Also in the parent issue, reference the duplicate also.
    * `partial` - Used to indicate there is work involved in other repositories in order to complete the effort described in this issue. The related issues in the other repositories must also be marked `partial`, and the parent issue needs to reference the children.
    * `design-required` - Needs up-front design and buy-in from the team for across teams before proceeding with implementation. For HMI changes, need to see mock-ups or screenshots.
    * `discuss internally` - Needs discussion within the team.
    * `discuss externally` - Needs discussion outside a single team.
    * `question` - Indicates someone has a question that impacts progress on this issue. It is recommended that these get addressed and discussed as soon as possible in order to unblock the individual asking the question.
    * `maintainability` - Indicates the existing implementation might work as-is, but could be improved to help future maintainers. Use this for issues against lack of commenting, code smells, and perhaps some documentation updates.
    * `performance` - Indicates the existing implementation might work as-is, but its runtime can be improved or must be improved in order to meet the requirements of the current year's delivery.
    * `security` - Indicates the existing implementation might work as-is, but might need improvement to enhance security.
    * `usability` - Indicates the existing implementation might work as-is, but the human-machine interface (HMI) might need improvement.

# Wiki

## Inline Images

A couple observations until someone else tries and succeeds:

* (TODO: Are we standardizing on graphml files for our sources?)
* We can't link to images stored in the repository using relative paths; need to use absolute paths.
* We can't link to SVG files; the graphml files need to be saved as PNG files to show up in the wiki.
