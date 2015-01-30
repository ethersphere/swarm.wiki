# Sub-states for dispute resolution

## Introduction

Pushing all information relevant to potential future disputes into Ethereum's common state (the consensus) is prohibitively expensive in many cases. It is, furthermore, unnecessary, if -- as is common in practice -- disputes have a well-defined time limit after the relevant transaction.

Thus, we propose the technique of using sub-state tries, fully stored by the transacting parties up to a certain time limit. The root hash of the sub-state is regularly pushed in the common state in order to take advantage of the consensus, should it become necessary. If no dispute arises before time limits set in, this is the only price the transacting parties have to pay.

If disputes do arise, the parties publish parts of the sub-state in the consensus, similarly to presenting evidence in an adversarial trial.