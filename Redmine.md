To get commit URLs working, you need to configure commit url pattern for the hook.

Assuming your Redmine instance is available at `http://developer.example.com/` and your project is named `myproject`, links work with the following pattern

    $ git config flowdock.commit-url-pattern "http://developer.example.com/projects/myproject/repository/revisions/%s"
