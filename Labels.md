Overview
--------

Describes the agreed-upon way to use labels to identify and manage issues across the repositories.


Process
-------

Labels are used to track issues. Once we establish a good set of working labels and have issues tagged to them, I recommend we don't delete any obsolete labels; instead, we establish a convention and rename labels to set a designated prefix to indicate they're obslete. Maybe `[OBE]` or `[obsolete]`.

Initial uppercase labels are legacy labels imported from Google Code that no longer appear to be needed. Need to discuss and remove eventually.
* `Component-...` - With GitHub we have issue trackers for each repository, so these tags are no longer necessary as we migrate open issues to their respective repositories.
* `OS-...` - I really didn't see any need for these since we were tracking with the `Component-...` labels. I believe most of these were given to us by Google Code.


Core Labels
-----------

We propose keeping the set of core labels consistent across all repositories.

We propose the following core labels:

* **Required Labels** - One label from each of these sets is required on every issue.
    * `state...` - These labels need to be reviewed and agreed-upon for our workflow. We probably don't need all of these.
        * (no state) - All newly-created issues start in the **submitted** state and taken from there. Anything past this state needs to have an assignee set.
        * `2-in-work` - Indicates the issue is being worked, whether it is currently under investigation or a known fix is being implemented.
        * `3-resolved` - Indicates work has been completed and the author believes it will work. The Pull Request continues further work necessary prior to merging the code changes.
    * `type...` - Indicates the type of the issue.
    * `priority...` - Supply this as a best guess when creating a new issue. Labels can be changed at any time as priorities shift.
        * Most issues should be `medium` priority unless there is a reason to go higher or lower.
        * Anything that's `low`-priority is OK to slip to the next release, i.e. we can get by without it for the current year's challenge. This applies to any bells and whistles as well as anything with a known and documented workaround.
    * `est ...h` - Estimates how much effort is required to work this issue. The best time to set this is when creating a new issue. No single issue should exceed 15 hours of estimated time.
* **Additional Labels** - The following labels are required on an issue as-needed.
    * `duplicate` - The issue is being closed due to being a duplicate of another issue. The comments for the duplicate must reference the issue number to which this one is being closed. Also in the parent issue, reference the duplicate also.
    * `partial` - Used to indicate there is work involved in other repositories in order to complete the effort described in this issue. The related issues in the other repositories must also be marked `partial`, and the parent issue needs to reference the children.
    * `design-required` - Needs up-front design and buy-in from the team for across teams before proceeding with implementation. For HMI changes, need to see mock-ups or screenshots.
    * `discuss-internally` - **Deprecated**. Use `question` instead.
    * `discuss-externally` - Needs discussion outside a single team.
    * `question` - Indicates someone has a question that impacts progress on this issue. It is recommended that these get addressed and discussed as soon as possible in order to unblock the individual asking the question.
    * `maintainability` - Indicates the existing implementation might work as-is, but could be improved to help future maintainers. Use this for issues against lack of commenting, code smells, and perhaps some documentation updates.
    * `performance` - Indicates the existing implementation might work as-is, but its runtime can be improved or must be improved in order to meet the requirements of the current year's delivery.
    * `security` - Indicates the existing implementation might work as-is, but might need improvement to enhance security.
    * `usability` - Indicates the existing implementation might work as-is, but the human-machine interface (HMI) might need improvement.
