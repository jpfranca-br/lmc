# Demonstrating a Decentralized Application (dApp) Interaction with a Smart Contract on the Sepolia Testnet  

This project digitally replicates the process of recording data in the Fuel Movement Logbook ("Livro de Movimentação de Combustíveis" - LMC), a daily regulatory requirement for Brazilian fuel stations, using a blockchain-based framework.  

Developed as the final project for the *Blockchain and Smart Contracts for Digital Transformation* course, this dApp is part of the **Master in Digital Transformation** program at PUC-Rio. It demonstrates the integration of decentralized technologies for compliance and record-keeping.  

## TL;DR

- **What it is:** a proof-of-concept dApp that records Brazil's fuel station logbook (*Livro de Movimentação de Combustíveis*, LMC) on a smart contract on the Sepolia testnet. It was the final project of PUC-Rio's Blockchain course.
- **Try it:** [lmc.jpfranca.com](https://lmc.jpfranca.com/). You need a wallet such as MetaMask on the Sepolia network.
- **See the contract:** [on Sepolia Etherscan](https://sepolia.etherscan.io/address/0x7F7AB656FB7b75C8f7d27e05f272C39698e10110). The source is in `source/contractSourceCode.sol`.
- **Run the front end locally:** serve the repo folder (for example `python -m http.server`) and open `index.html`.

---

## Explore the Project  

- **Smart Contract**: View the contract deployed on the Sepolia Testnet  
  [Sepolia Testnet Contract Address](https://sepolia.etherscan.io/address/0x7F7AB656FB7b75C8f7d27e05f272C39698e10110)  

- **Contract Workflow**: Understand the interaction through the [Sequence Diagram](https://sequencediagram.org/index.html?presentationMode=readOnly#initialData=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-xqe4v6m9rie2BZ8UxAAr-AdwmRFncQobMXpFQmgBLsPg4IkxNxRPSRQw9sBejqFXbgZcNjHBpWXcoo1hggEQCAKljL4zOH7tmQQuRYBgQCa87Z7zsSfJdCY2o5AUXbEMD+ClklpKuRYUCn2mdQXqodCQZFqLar6WyTg1pCyaDBnxN8heQzVI6ulbKsgfzJquXwVcU1wCLVQsMNuKVzA7X6ukoamyoj1luCAA)  

- **Experience the dApp**: Test the interface for recording data.  
  [LMC dApp Interface](https://lmc.jpfranca.com/)  

---

## Key Details  

- **Proof of Concept**: This project demonstrates the functionality of a public, permissionless smart contract on the Sepolia Testnet.  
- **Production Recommendation**: For real-world deployment, a private, permissioned network is suggested.  

---

## Contributors  

- **Professor**: [Ronnie Paskin](https://www.linkedin.com/in/rpaskin/)
- **Team Members**:  
  - [Elisa Santos](https://www.linkedin.com/in/elisa-gomes-dos-santos-1767b2a2)  
  - [João Paulo M. França](https://www.linkedin.com/in/jpfranca)
  - [Marcello Rubioli](https://www.linkedin.com/in/marcello-rubioli-bb406b51)  
  - [Marcus Ghedini](https://www.linkedin.com/in/marcus-ghedini-a904bb47)  
  - Michele Mariano

---

## Visuals  

![Sequence Diagram](https://github.com/jpfranca-br/lmc/blob/main/images/sequencediagram.png)  
