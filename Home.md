# Welcome to the merkletree wiki!

### General

A hash tree, also known as a Merkle tree, is a tree in which each leaf node is labeled with the cryptographic hash of a data block, and each non-leaf, or branch, node is labeled with the cryptographic hash of its child nodes' labels.

Hash trees can be used to verify any kind of data stored, handled and transferred in and between computers. They can help ensure that data blocks received from others and even to check that the other peers do not lie or altered and send fake blocks.

This functionality will deliver the root hash of such data collections.

They are mostly known to be used in a blockchain setting, where each transaction in a block is identified by its hash. All transaction hashes in a block are used to derive the root hash, thus producing a crypographic check value.

This Merkel tree function allows the user to specify certain behaviors.

Options available:

* Choose encoding algorithm
* Specify tree creation and Unbalanced tree process type
* Initial branch encoding option

---

