Overview
--------

Get up and running quickly. Very briefly explains how to create an issue, clone the repository, create an issue branch, and what to do after you've made your changes.


References
----------

* https://guides.github.com/features/issues/
* https://github.com/blog/1506-closing-issues-via-pull-requests


Creating an Issue
-----------------

1. Press **New Issue**.
1. Enter the title and comment. For defects, it helps to provide enough information so you don't get asked questions later, for instance including steps to reproduce the issue as well as anything significant about your situation such as running on a test system or your own personal development hardware.
1. Click **Labels** on the right-hand side and select at least the following. (See below for more information on labels.)
    * One `type` label.
    * One `priority` label (generally `medium`).
    * One `est` label.
    * Briefly look through the remaining labels and apply any that are appropriate using the guidance below.
1. Press **Submit new issue**.


Working an Issue
----------------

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


Completing an Issue
-------------------

1. Edit the issue in the issue tracker.
1. Remove the `state:2-in-work` label and apply the `state:3-resolved` label.
1. Briefly look through the remaining labels and apply any that are appropriate using the guidance below.
1. Add any additional comments as necessary.
1. In the repository browser, switch to your issue branch.
1. Press the green *Compare & pull request** button.
1. Supply a comment in the format shown in **Listing 2** below before creating the pull request. This format is important for GitHub to track commits to automatically close issues, and also to notify the correct reviewers that a pull request is available.
1. Review your own changes to make sure you're happy with them.
    * Proofread commit messages.
    * Check file headers.
    * Ensure you don't have any sensitive words.
1. Press the green **Create pull request** button.
1. Wait for folks to review the pull request. Incorporate review comments as they come up on the same issue branch. Additional commits that are pushed will automatically be added to the pull request.
1. Move onto the next issue and let the integration branch maintainer pull your branch.

**Listing 2**: Example pull request comment
```
Fixed Issue #9876: Corrected LCD timeout error. We were using the wrong Adafruit source file.

/cc @brata-hsdc/ms-devs, @meanmon13
```
