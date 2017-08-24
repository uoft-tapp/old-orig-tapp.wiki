# Our team gitflow process

There is a github repository in which we ran through a hotfix, feature and release.

[https://github.com/jmzaleski/gitflow-process-illustration](https://github.com/jmzaleski/gitflow-process-illustration)

A git repo is a graph, right? So it is best illustrated with a graph, a google drawing will have to do, this one with links to commits and PR's in the github repo above.

[google drawing of branch diagram](https://docs.google.com/drawings/d/1XNMSbaUVdtSQ0AESnPUCZcDqIZdvGHv1LssARZLHON4/edit)

!["published" rendering of above](https://docs.google.com/drawings/d/e/2PACX-1vQqH7gNKdedgDsK5Q3NIZFlIp3jv5X27uygo6I5sRjQ2EIMJVORISWZxoeWiNeykPm_qt3NLfMmLz-i/pub?w=960&h=720)

Note: some of the comments on some of the commits are bad. (a couple of "update source.c" messages) I was tricked by the github UI a few times.
When I get a chance, I'll clone to a new repo, and follow [https://help.github.com/articles/changing-a-commit-message/](https://help.github.com/articles/changing-a-commit-message/) to fix.

## Recipe for above

1. create repo, hence master branch
1. create initial v0.0 source.c and version.h
1. create hotfix branch h1 off master for first hotfix
1. commit first hotfix to source.c commit: a86df9c
1. create PR#1 proposing to merge h1 to master
1. create feature branch f1 off development
1. commit first feature to source.c commit: [1682319](https://github.com/jmzaleski/gitflow-process-illustration/commit/1682319331ec45800ee8f9f0b3ffa06c4dc22716)
