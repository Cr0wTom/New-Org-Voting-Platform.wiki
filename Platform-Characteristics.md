The platform described in this report has the following characteristics:
* Organization representatives (consortium members of the Plastic Twist program) can use their already owned private key obtained for the platform to:
> 1. Create new votings for new organization addition in the consortium.
> 2. Vote for new organization addition in the consortium, by selecting one of the active votings.
> 3. Query the blockchain for past voting results.
> 4. Query the blockchain for active voting statistics.
* The platform manages new votings and votes with a smart contract that applies business logic to the decisions that are made, with no need for a central authority.
* The platform adds the new organization automatically when the voting finishes.

The platform consists of two basic components:
* Web Interface: The web interface is the part that users interact with. It comes with easy to understand ui elements for voting and querying and communicates with the backend system via NodeJS code implemented in the background. The web interface comes with the pages described in Table 1 bellow.
> 1. **index.html**: Selection of the voting addition of the vote page of the platform.
> 2. **active_votings.html**: New voting creation by supplying the ID and the name of the new voting, and querying of the available votings that exist in the blockchain.
> 3. **voting.html**: Vote for new organization addition by the user by supplying the voter name and the voting that he wants to vote in. Also, query of the votes in the blockchain and chart creation with statistics of the voting selected. Votings get selected from a drop-down menu which gets filled by automatically querying the blockchain for active votings at the time of page load.
* Backend System: The backend system uses Hyperledger fabric to communicate with the blockchain, make new transactions and query. It communicates using the NodeJS API, with a smart contract written in Go for business logic implementation. The parts of the backend system can be seen in Table 2 bellow.
> 1. **create_voting.js**: new voting creation by the user, by calling the createVoting() function of the smart contracta
> 2. **query_votings.js**: query of available votings by the user, by calling the queryAllVotings() function of the smart contract. This function is also called by the voting page of the web interface automatically, for the correct votings to be selected by the user.
> 3. **query.js**: query of the votes happened in the blockchain of a certain active voting selected by the user.
> 4. **vote.js**: vote (yes or no) for new organization addition in the consortium network.
> 5. **neworgadd.sh**: after a user of the consortium votes yes in an active voting the neworgadd.sh script gets executed automatically, in order to sign the new transaction of the addition of the new organization with the private key of the user that voted yes.

