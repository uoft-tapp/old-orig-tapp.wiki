See our github repo for a real run through, complete with a few mistakes.

this is what i was trying to do. red text in [] are proposed PR naming convention:

![](images/gitflow-whiteboard.jpg)

As a learning tool, the recipe still needs a lot of work.
I think we need a stricter convention for naming the PR's so the merge commit comments tell the tale.


```
98018bb * origin/r1 r1 bump version to 1
32a615b *   development Merge branch 'h1' into development
        |\  
d17ff5a * \   Merge pull request #3 from uoft-tapp/f1
        |\ \  
1cac9e9 | * | origin/f1 f1 implment feature 1
        |/ /  
1215606 | | *   master Merge pull request #2 from uoft-tapp/h1
        | | |\  
        | |/ /  
        |/| /   
        | |/    
665ccd8 | * implement hotfix1
        |/  
91f14f6 * Create source.c
0827b46 * Create version.h
1e9b148 * Initial commit

```
