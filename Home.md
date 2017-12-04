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

### Wireframes
App will have just a single screen with transaction feed on the right, Merkle tree animation on the bottom, and the various info panels in the center/top. The very top will have a header and the reward for mining this block.

There will be buttons for the user to mine at full speed, step through once iteration at a time, or pause the simulation.

A difficulty slider will be used to "cheat" and set an unrealistically easy target hash, so it can be completed in a reasonable amount of time. A reset button will clear the feed and request the latest confirmed block from blockchain.info, so that we are always correctly mining the longest actual confirmed blockchain.

![wireframe](https://s3-us-west-1.amazonaws.com/bitcoinminer-dev/Images/wireframe.png)

### Architectures and Technologies
- Vanilla JavaScript for computations
- Web socket to blockchain.info for live stream of unconfirmed bitcoin tranactions
- Crypto.js to run SHA-256 hashing algorithm
- D3.js for rendering animations
- Webpack for bundling

### Timeline

#### Weekend
- [x] Implement web socket to get working stream of transactions
- [x] Research and understand how Merkle trees and hashing works for Bitcoin blockchain

#### Day 1
- [ ] Create entry file and webpack file structure for each component (feed, Merkle tree, info panel)
- [ ] Create functions to convert from big to little endian, concatenate strings, double SHA-256 hash values
- [ ] Be able to loop through nonces until a valid block hash is found
- [ ] Basic display of static information to test the above logic is working

#### Day 2
- [ ] Research and begin implementation of suitable visualization of data
- [ ] Integrate transaction selecting/unselecting, which should change the Merkle tree's visualization

#### Day 3
- [ ] Polish animation of Merkle tree root calculation
- [ ] Implement difficulty slider

#### Day 4
- [ ] Add controls for start, step, pause
- [ ] Create footer links and educational popups/information

#### Bonus Features
- [ ] Prettier animations (it can always be prettier...)
- [ ] More tooltips or explanations to guide beginners (possibly a tutorial or demo mode)

