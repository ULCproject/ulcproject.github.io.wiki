There will be two events when ULT holders can obtain ULC. The first will be after the excess ULT is burned and the ULC main network is launched. The second will be 10 years later after the ULT contract is frozen. The following procedure is used to obtain ULC.

* A snapshot of the ULT addresses and balances will be taken at a particular Ethereum block. For the first event the snapshot block will be the block after the block containing the transaction to burn excess ULT. For the second event the snapshot block will be the block after the block containing the transaction to freeze the ULT contract.
* When the ULC network is created a special address with no private key contains 1.1 ULC for each ULT after the excess ULT is burned.
* The ULC network will support a claim transaction which can be used to prove ownership of a ULT and ULC address to transfer ULC from the special address to the specified ULC address. The amount transferred is based on the balance in the ULT address at the snapshot block. All nodes will have a copy of the snapshot database, to determine the balance in the ULT addresses.
* The ULC web and mobile client will allow users to create and submit a claim transaction to the ULC network.


