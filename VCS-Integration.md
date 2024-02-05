To integrate GumTree with VCSs, you first have to place the gumtree executable (either `gumtree` on Linux and Mac OS or `gumtree.bat` on Windows) in your path.

# Git integration

To use GumTree within git you can use the following command : 

`git difftool -x gumtree webdiff --d` (by replacing `gumtree` by the name of the executable on your system)

You can also set gumtree as the default external diff tool by adding this content in `~/.gitconfig` : 

```properties
[diff]
tool = gumtree

[difftool "gumtree"]
cmd = gumtree webdiff $LOCAL $REMOTE
```

and then use `git difftool -d`.

You can also integrate our Docker container with git, see more information on the [README](https://github.com/GumTreeDiff/gumtree/tree/main/docker#user-content-git-integration) of our Dockerfile.

```properties
[diff]
tool = gumtree
[difftool "gumtree"]
cmd = docker run --rm --no-symlinks -v $LOCAL:/diff/left -v $REMOTE:/diff/right -p 4567:4567 gumtreediff/gumtree webdiff left/ right/
```