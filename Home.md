# Bitcoin Miner
### Overview

Bitcoin Miner is an interactive and educational visualization tool that allows users to simulate mining their own bitcoin block in real-time.

Bitcoin mining involves performing many computationally expensive hashing calculations until an arbitrary number, called a "nonce", is found which results in a target hash with at least a certain number of leading zeros.

Bitcoin Miner will stream real-time transaction data via web sockets showing live unconfirmed transactions that real people wish to have confirmed onto the Bitcoin blockchain. Users will be able to select (or unselect) transactions to include in their block, receiving a transaction fee for their work, just like real miners.

The visualization will show the Merkle root calculations (with information popups) and when a valid nonce is found, the BTC and USD reward they would have received for mining this block!

Since it would take an extremely long time to use Javascript to try to mine real blocks, the difficulty setting will be adjustable, so that it will just simulate mining a real block in about 10 seconds rather than years...

### MVPS

- [ ] Real-time unconfirmed transactions are streamed via web sockets from blockchain.info
- [ ] Users can select and unselect transactions to include in their block
- [ ] Merkle root calculation is visually animated by double SHA-256 hashing each transaction and combining in a Merkle tree
- [ ] Difficulty is adjustable so that the corrent nonce can be found within 10 seconds
- [ ] Block header is hashed until a valid nonce is found, with results and reward shown to the user

UI/Educational elements
- [ ] Styling Visual process will happen slowly and with informational popups so user can visually break down each step
- [ ] A short details page will textually explain how bitcoin mining works

