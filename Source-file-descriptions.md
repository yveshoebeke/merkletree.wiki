| Name | Description | Notes
|-------|-----------|----|
| merkletree.go | Defines structure, Validates parameters, Executes requested Process Type, Returns result and error. | Entry point |
| cryptofuncs.go | Defines [available Crypto Algorithms](https://github.com/yveshoebeke/merkletree/wiki/Parameters#algorithm-parameter). | Algorithm Registry |
| errors.go | Defines [possible application errors](https://github.com/yveshoebeke/merkletree/wiki/Errors). ||
| utils.go | Application utilities, helper functions. ||
| Processes|   |
|---|-------|
| duplicateAndAppendProcess.go | Slice manipulation to conform to the ["Duplicate and Append"](https://github.com/yveshoebeke/merkletree/wiki/Process-Types#duplicate-and-append) scheme. | Process Type id: 0 |
| passThroughProcess.go | Slice manipulation to conform to the ["Pass-Through"](https://github.com/yveshoebeke/merkletree/wiki/Process-Types#pass-through) scheme. | Process Type id: 1 |
| binaryTreeProcess.go | Slice manipulation to conform to the ["Binary Tree"](https://github.com/yveshoebeke/merkletree/wiki/Process-Types#binary-tree) scheme. | Process Type id: 2 |

