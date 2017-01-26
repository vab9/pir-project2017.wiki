# General workflow
* All tasks that need working on should have their own Issue on the Repos. If you don't know what to work on pick an Issue, preferably the one with the highest priority. If you notice that you want to start coding on something which doesn't have it's own issue yet, create it first and self-assign it.
* If you notice that something's missing or you found a bug that has nothing to do with what you're currently working on, create an Issue. Assign labels as detailed below. Bug-Fixes of code already included in the master branch should have their own branch to make sure that changes will be pushed quickly. 
* All issues you work on should have you assigned to it (when someone has a question about it they know whom to ask).
* Make sure to write comments. Yes, I know. Do it anyway.
* At least once a day tell the others what you've done today if you made any progress at all. Just a very short message in the update channel on Slack should suffice.
* Once you've completed your work mark the issue as done and update the wiki project progress page with a short report of what you've done.

# Github Workflow
Repeat for each issue you work on:

1. Pull master (updating it)
2. Create a new branch for you to work on (make sure to branch out from master)
3. Write your code (this should be the easiest step)
4. Go back to master, pull again
5. Go back to your branch, merge the master into it
6. __MAKE SURE EVERYTHING WORKS PERFECTLY__, no known bugs (except maybe very uncritical stuff), no compiler warnings
7. Create a new pull request from your branch to be merged into master, maybe leave a message on slack that something needs reviewing

Everyone can accept pull request, but please do actually read through the code and check for correctness and formatting before doing so.

(Steps 4 & 5 could be accomplished by just pulling the remote master into your working branch as well. However, if you want to start working on another issue while waiting for someone to approve your PR, you will have to update your local master anyway. In the end, it's up to you how to do this stuff as long as the end result looks the same.)

## On Labels
Each issue should have a Priority- and a sub-project label assigned. 
### Priority Labels
* `P-High` means that this task should be solved as soon as possible. If you don't know what to work on, pick one of these.
* `P-Normal` are normal subfeatures or non-crucial bugs.
* `P-Low` are Nice-To-Have improvements that do not need any urgent solving. Stuff that can be done if you're bored on your weekend or if we still have time towards the end of the project.

### Sub-project labels
* `I/O` is self-explaining. Everything that interacts with the world.
* `NN-Structures` are data structures like the way we store our neurons, the net itself and the training data once it's been parsed.
* `NN-Learning` concerns the way we let the net actual learn.