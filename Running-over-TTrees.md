# Running over TTrees

Treemaker originated as a piece of software for turning EDM ntuples into
ROOT TTrees. But during a 13 TeV analysis, we were using someone else's
trees and wanted to be able to write a treemaker that processed those
trees and produced different, more specialized trees for our analysis.
The original Treemaker codebase was not capable of doing this.

Treemaker v1.2 adds the concept of multiple "multiple input types" to solve
this problem. This

Note that by default, the input type is set to "Ntuple".

## The [input] section

Configuration files have gained a new (optional) section for specifying
an input file. The default section will look like this:

```
[input]
input_type = Ntuple
source_tree_name = 
```

At the moment, there are only two valid input types; "Ntuple" and "Tree".
If ```input_type``` is set to "Ntuple", the ```source_tree_name``` parameter
will be ignored. If ```input_type``` is set to "Tree", however, ```source_tree_name```
is expected to be the name of a TTree in the ROOT files you ask Treemaker to
run over.

Note that if the tree is located in a folder inside the ROOT file, the name includes
the full path, so for instance if your tree is called "X" and is in a folder called "Y",
the tree name you would use is "Y/X".

####  Running treemaker-config

The ```treemaker-config``` tool can automatically create this section with
the right parameters. If you want to modify them, however, use the following
options:

```treemaker-config -i INPUT_TYPE -s SOURCE_TREE $(other options)```

The parameters should be self-explanatory, but ```INPUT_TYPE``` is either "Tree"
or "Ntuple" and ```SOURCE_TREE``` is the name of the source tree to process
as described above.

## Writing Tree Plugins