* All tasks that need working on should have their own Issue on the Repos. If you notice that you want to start coding on something which doesn't have it's own issue yet, create it first and self-assign it. Assign labels as detailed below.

* All issues you work on should have you assigned to it (when someone has a question about it they know whom to ask).

* Make sure to write comments. Yes, I know. Do it anyway.

* Github-Workflow is pretty straight-forward: Pull master (updating it), branch, do your stuff, go back to master, pull again, merge your new branch, __MAKE SURE EVERYTHING WORKS PERFECTLY__, then push. Might be an idea to tell the other guys not to do anything with the remote master once you prepare to merge.

* Once you've done all that, mark the issue as done and update the wiki project progress page with a short report of what you've done.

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