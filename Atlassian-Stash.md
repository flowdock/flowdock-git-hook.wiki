* Copy the post-receive hook to $REPO_DIR/hooks/post-receive.d/30_flowdock_notify
* Edit the hook file by changing the
```Flowdock::Git.background_post(ref, before, after)``` to ```Flowdock::Git.background_post(ref, before, after, is_bare: true)```
