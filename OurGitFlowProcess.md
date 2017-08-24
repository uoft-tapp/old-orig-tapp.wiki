# Our team gitflow process

We created a github repository in which we ran through a hotfix, feature and release.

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
1. commit first hotfix to source.c commit: [a86df9c](https://github.com/jmzaleski/gitflow-process-illustration/commit/a86df9c0062a1f99d2951dad5945de6fed393594)
1. create [hotfix] PR#1 proposing to merge h1 to master. PR name should begin with [hotfix]
1. create feature branch f1 off development
1. commit first feature to source.c commit: [1682319](https://github.com/jmzaleski/gitflow-process-illustration/commit/1682319331ec45800ee8f9f0b3ffa06c4dc22716)
1. create [feature] PR#2 proposing to merge f1 into development. PR name should begin with [feature].
1.merge hotfix PR#1 to master
1. merge feature PR#2 to development
1. create [sync-hotfix] PR#3 proposing to merge h1 to development. PR name should begin with [sync-hotfix]
1. merge PR#3
1. create first release branch r1 off development
1. commit bump of version number in version.h [fcb587](https://github.com/jmzaleski/gitflow-process-illustration/commit/fcb58f77ee0d46100ab5fd7e0d45678e3c532381)
1. create [release] PR#4 proposing to merge r1 to master. PR name should begin with [release].
1. create [sync-release] PR#5 proposing to merge r1 to development. PR name should begin with [sync-release]
1. merge PR#4 to master
1. merge PR#5 to development
