The Plastic Twist voting platform follows a specific process to achieve the decentralized voting characteristics, which is based on the flow chart of Figure 1. The process goes as follows:
1. Organizations of the consortium navigate to the web interface of the platform to vote for new organization addition.
2. Organizations vote yes or no in the available votings of the network. 
> * If the vote is no, there is no further process.
> * If the vote is yes, the new policy gets signed and transferred to the next organization, by the New Org add script as seen in Figure 1.
3. After the completion of the voting by the majority of the consortium members, the node setup of the organization that has been chosen by the consortium (Organization 3 in Figure 1), automatically executes a script that signs the New Policy document and makes a transaction for the new policy to get executed in the network and be distributed to the members of the consortium.

Also, there is a process for new votings creation, where users navigate to the Votings page of the web interface to create a new voting or query the available votings that are active. The process is the following:
1. The Organization that needs to start a new voting for a new organization addition to the consortium, navigates to the active_votings.html page of the platform (more information in the Platform Characteristics section) and fills the information of the new voting he wants to create.
2. A new transaction is generated automatically using the NodeJS API which states the characteristics of the new voting.
3. Now, users that want to vote for this voting, navigate to the vote page of the platform and select the new option from the drop-down menu of the available votings.

![Figure 1: The flow of the processes taking place in the voting platform by different organizations of the consortium.](https://i.ibb.co/28Xss5z/hyper-diag.jpg)
