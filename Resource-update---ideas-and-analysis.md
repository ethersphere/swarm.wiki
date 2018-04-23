Current issues:

- resource root chunk cannot be changed, because its key is the namehash of the ens name only.
- there is no way to add a multihash type through the `swarm/api` layer (so that the backend will recognize it).
- it should be possible to retrieve the actual content directly through `bzz://` if the update data is a _swarm_ multihash.

Possible solutions:
- separate ens resolver for resource updates, which stores `startBlock` and `frequency`. (can't we daisy chain this info with the hash on one resolver? - Elad)
- keep frequency in header of every update.
- root chunk is replaced by normal (and signed) resource update chunk with key `namehash|period0|version1|`. 
 In this case `startBlock` is considered to be 0.

