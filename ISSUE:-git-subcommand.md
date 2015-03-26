It is (apparently) pretty easy to add git subcommands just by having scripts named git-custom-command that can be executed. See http://blogs.atlassian.com/2013/04/extending-git/

Not sure how / if this would work for Windows.

Would probably want to put all the quince subcommands under a single top level git subcommand to avoid excessive namespace pollution and to make it easier to reuse git subcommand names. e.g. `git quince push` or `git sparql push` if we wanted to be boring :)