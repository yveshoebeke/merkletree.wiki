There are 3 mandatory parameters and 1 optional.

They are, in order:

1. algorithm
1. data
1. process type
1. initiate with encoding ~(optional)~

#### Algorithm parameter

Accepts a string that denotes the desired hashing algorithm.
The following functionalities are in the registry:

|Ident<sup>(1)</sup>  |  import     | syntax|
|-------------|---------------|----------------|
|MD5          | ```crypto/md5```| ```md5.Sum(data)```|
|SHA1          | ```crypto/sha1``` | ```sha1.Sum(data)```|
|SHA3SUM256    | ```golang.org/x/crypto/sha3``` |```sha3.Sum256(data)```|
|SHA256SUM256  | ```crypto/sha256``` |```sha256.Sum256(data)```|
|SHA512SUM256  | ```crypto/sha512``` |```sha512.Sum256(data)```|
|SHA512SUM512  | ```crypto/sha512``` |```sha512.Sum512(data)```|

<sup>(1)</sup>Will raise an *unknown hash algorithm* error if no match is found.

Note:

* Other schemes can be added by editing the ```cryptofuncs.go``` source.
* Registry signature: ```var AlgorithmRegistry map[string]CryptoFunc```
* Function signature: ```type CryptoFunc func([]byte) []byte```

---

#### Data

Expected data type: ```[][]byte```<sup>(2)</sup>

<sup>(2)</sup>If empty will raise the *empty list* error.

---

#### Process Type

There are 3 process types that can be specified. Each one will handle unbalanced trees in it's own manner:

|Value<sup>(3)</sup>|Process Name|
|-----------|-----------|
|0| [Pass Through](#pass-through)|
|1| [Duplicate and Append](#duplicate-and-append)|
|2| [Binary Tree](#binary-tree)|

<sup>(3)</sup>Incorrect value will raise the *invalid process type* error.

Notes:

1. Processing the same input data and subjecting it to different Process Types will obviously result in different Merkle Root values.
1. Some real world usages:
    * *Duplicate and Append* is used in the Bitcoin cryptocurrency/blockchain.
    * *Pass Through* is used in the Monero cryptocurrency/blockchain.

---

#### Initiate with encoding

Boolean. ~If not provided, will default to ```false```.~ If set to ```true``` will direct the function to initialize all data in the data parameter to be encoded with the specified hashing algorithm. To be used in case your input contains unencoded data.

---

