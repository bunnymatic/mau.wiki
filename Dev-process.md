## Story Lifecycle

Stories and Bugs in Pivotal Tracker have several states - un-estimated, un-started, started, finished, delivered, accepted/rejected, done.  Chores have 3 states - un-started, started, finished.

Each state should indicate something about where the development/acceptance process is.  This is the breakdown.

| story state | button state | description |
| ----------- | ------------ | ----------- |
| un-started  | start |	Nothing has been done.  No one owns the story yet.  If there are no blockers, this story is ready to be worked on.
| started	| finish	| This story is actively being worked on.  Code is happening.  Discussions are happening.  There is probably an associated feature branch in git.|
|finished | deliver	| The implementation is done and the branch has been pushed and there is an associated pull request.  It is under review and may need more modifications before it is finished (based on discussions in the PR). |
| delivered |	accept/reject	| The branch has been merged into master and is deployed on a server (likely staging) where it has been verified by the developer.  At this stage the developer(s) should have added a note to product that the story is ready to accept and if needed acceptance criteria should be spelled out in the story comments (if they are not already clear from the story description). |
| done	|	| We're all done.|
| rejected	| restart |	Product has found that the feature does not work as expected or has found issues with the implementation.  This story will (when restarted) run back through the same cycle starting with "started". |