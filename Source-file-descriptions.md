| Name | Description | Notes
|-------|-----------|----|
| merkletree.go | Defines structure, Validates parameters, Executes requested Process Type, Returns result and error | Entry point |
| cryptofuncs.go | Defines available Crypto Algorithms | ALgorithm Registry |
| errors.go | Defines possible application errors. ||
| utils.go | Application utilities, helper functions ||
| duplicateAndAppend.go | Slice manipulation to conform to the "Duplicate and Append" scheme. | Process Type id: 0 |
| passThroughProcess.go | Slice manipulation to conform to the "Pass-Through" scheme. | Process Type id: 1 |
| binaryTreeProcess.go | Slice manipulation to conform to the "Binary Tree" scheme. | Process Type id: 2 |
