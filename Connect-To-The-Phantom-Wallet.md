To transfer the SOL from your wallet to the game's wallet, you first need to connect to the wallet.

Without the connection, you will not be able to transfer SOL and move forward.

Hence below are a few lines of code which will connect the application to the phantom wallet.

In the code below:

-First we are fetching the "solana" variable from the window object, if the solana variable is present that means the phantom wallet is installed as a chrome extension.

-Once we have the provider, then we are calling the "connect" function to connect with the phantom wallet. It will open a popup to ask the phantom password. Once you provide the correct password, it will connect the wallet to the application.

-Phantom provides a way to listen to the connected or disconnected events by using hooks like "connect" and "disconnect". Once phantom wallet is successfully authorised then it will trigger the "connect" method and we can use this method to start out DApp functionality
```
/**
  * File: src/App.js  
  * React will call this useEffect everytime there is an update in the provider variable.
  * Phantom provider provides 2 methods to listen on
  * 1. connect -> This method gets triggered when the wallet connection is successful
  * 2. disconnect -> This callback method gets triggered when the wallet gets disconnected from the application
  */

 useEffect(() => {
   if (provider) {
       provider.on("connect", async() => {
         console.log("wallet got connected", provider.publicKey)
         setProviderPub(provider.publicKey)

       });
       provider.on("disconnect", () => {
         console.log("Disconnected from wallet");
       });
   }
 }, [provider]);

 /**
  * React will call this useEffect only one time after page the loads
  * We will check if the browser has Phantom wallet installed or not.
  * If a phantom wallet is installed then it provides a "solana" variable on the window object.
  */
 useEffect(() => {
   if ("solana" in window && !provider) {
     console.log("Phantom wallet present")
     setProvider(window.solana)
   }
 },[])
```
Use the provider instance as the owner of all subsequent transactions.

Now that the provider is set, we can use the provider instance for all subsequent transactions. When the user connects their wallet, then it becomes important to assign the provider which can be used throughout the dApp to sign transactions.

Signing the transaction
----------------------------
Once we are ready with transaction, then to sign the transaction is important - signTransaction
```
/* File: src/utils/transferToken.js */
const createTransferTransaction = async (ownerPubkey, connection, fromTokenAccountPubkey, toTokenAccountPubkey, tokenToTransferLamports) => {

 let transaction = new Transaction().add(
   SystemProgram.transfer({
     fromPubkey: fromTokenAccountPubkey,
     toPubkey: toTokenAccountPubkey,
     lamports: tokenToTransferLamports
   })
 );
 transaction.feePayer = ownerPubkey;
 console.log('Getting recent blockhash');
 transaction.recentBlockhash = (
   await connection.getRecentBlockhash()
 ).blockhash;
 return transaction;
};
```
In the above code, we are preparing the transaction object to get signed and added to the Solana Blockchain. To make the transaction valid, below are the few important properties which are required:

transaction.recentBlockhash : As solana works on proof of history, hence every transaction in the solana blockchain requires the latest blockhash to be associated with the new transaction. Without the getRecentBlockhash, the validators will not be able to verify the transaction.

proof of history: Proof of History is a sequence of computation that can provide a way to cryptographically verify passage of time between two events. Validator nodes "timestamp" blocks with cryptographic proofs that some duration of time has passed since the last proof. All data hashed into the proof most certainly have occurred before the proof was generated. The node then shares the new block with validator nodes, which are able to verify those proofs. The blocks can arrive at validators in any order or even could be replayed years later. With such reliable synchronization guarantees, Solana is able to break blocks into smaller batches of transactions called entries. Entries are streamed to validators in realtime, before any notion of block consensus. This is very different and efficient from the Proof of Work or Proof of Stake where the energy consumption is high as every node in the blockchain has to perform the action to validate a node. The winner gets the reward but other validator’s work gets wasted in the process.

transaction.feePayer : This variable denotes the fee payer of the transaction which will pay the fees to sign the transaction and send it for validation

Connection provider to the Phantom Wallet
----------------------------------------------
In the utility function below, we are trying to connect to the wallet if it is not connected already.

The util function will alert the user if there is no Phantom Wallet present as a chrome extension.

The Phantom wallet browser extension injects the solana object in the global window object of the browser. We check for the presence of a wallet by checking the existence of a solana property on the window object.
```
/**
* Helpder function to detect whether Phantom wallet extension installed or not
* @param {*} connectToWallet
* @returns
*/
export const connectOrGetPhantomProvider = (connectToWallet) => {
   if ("solana" in window) {
     const provider = window.solana;
     if (connectToWallet && !window.solana.isConnected) {
           window.solana.connect();
       }
       if (provider.isPhantom) {
           return provider;
       }
   } else if (connectToWallet) {
     alert(`Please install the phantom wallet from https://phantom.app/`);
   }
};
```
Transfer SOL from user wallet to Game’s wallet
---------------------------------------------------
To transfer the SOL from the user’s wallet to game’s wallet we need to create the new transaction which will hold the information about the sender of the SOL, receiver of the SOL and the amount of the SOL.

Once we have these information then we have to sign the transaction using the above the code snippet.

For the safe check we have also added the if condition which will not let the transaction process in case the SOL amount is less than 0.
```
/**
* File: src/utils/transferToken.js
* This utility function will transfer the token from one user wallet to another user's wallet
* @param {*} provider : provider of the phantom wallet
* @param {*} connection : connection to the solana cluster
* @param {*} tokenToTransfer : tokens to be transferred in lamports
* @param {*} fromTokenAccountPubkey : sender of the token
* @param {*} toTokenAccountPubkey : receiver of the token
* @return {object} 
//{ status: true, signature: "transaction signature hash"} in case of success
//{ status: false, error: "error message"} in case of failure
*/

export const transferCustomToken = async (provider, connection, tokenToTransfer, fromTokenAccountPubkey, toTokenAccountPubkey) => {

 if (tokenToTransfer <= 0) {
   return { status: false, error: "You can not transfer, Token to transfer should be greater than 0." }
 }
 const tokenToTransferLamports = tokenToTransfer * 1000000000
 const transaction = await createTransferTransaction(provider.publicKey, connection, fromTokenAccountPubkey, toTokenAccountPubkey, tokenToTransferLamports);

 if (transaction) {
   try {
     let signed = await provider.signTransaction(transaction);
     console.log('Got signature, submitting transaction');

     let signature = await connection.sendRawTransaction(signed.serialize());
     console.log('Submitted transaction ' + signature + ', awaiting confirmation');

     await connection.confirmTransaction(signature);
     console.log('Transaction ' + signature + ' confirmed');

     return { status: true, signature }

   } catch (e) {


     console.warn(e);
     console.log('Error: ' + e.message);
     return { status: false, error: e.message }
   }
 }
 return {
   status: false,
   error: "No transaction found"
 }
}
```