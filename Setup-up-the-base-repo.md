Clone the React app
-----------------------
Clone the frontend repo from https://github.com/whitewalkersol/Play-to-earn-Solana

 1.1 Add the environment variables in .env file 

  1.1.1 REACT_APP_BASE_APP : http://localhost:3000/api (recommended port) 

   1.1.2 REACT_APP_CIRCLE_API_AUTH_KEY : (Token received from the Circle API sandbox environment)

Setting up the Phantom wallet
--------------------------------------
-Install Phantom wallet extension (it supports Chrome, Brave, Firefox and Edge browsers)

-Add some SOL to the wallet.

-SOL can be added via Circle payment gateway as well from the game's menu.

-Connecting the application to a Phantom Wallet
```
/* File: index.js */

import React from 'react';
import ReactDOM from 'react-dom';
import { BrowserRouter as Router, Route, Switch } from "react-router-dom";
import './index.css';
import App from './App';
import StackIt from './games/stack/Stack'
import CreateNFT from './pages/CreateNFT';
import reportWebVitals from './reportWebVitals';

ReactDOM.render(
 <React.StrictMode>
    <Router>
    <Switch>
       <Route exact path="/">
         <App />
       </Route>
       <Route exact path="/stack">
         <StackIt />
       </Route>
       <Route path="/createNFT">
         <CreateNFT />
       </Route>
    </Switch>

    </Router>
 </React.StrictMode>,
 document.getElementById('root')
);
reportWebVitals();
```
In the next step, we will add the code for the dashboard screen The code below will act as a front page of the game, we can redirect the user to the main game based on the different conditions like . If user has valid funds to play the game, then redirect user to the game . If user do not have the enough fund then prompt them to fund the wallet
The code of the game can be put in any folder, the redirection should be made correctly.
```
/* File: src/App.js */
import { useEffect, useState } from 'react';
import stack from './assets/images/stack.png'
import './App.css';
import { useHistory } from 'react-router';
import {
   clusterApiUrl, Connection, LAMPORTS_PER_SOL, PublicKey,
 } from "@solana/web3.js";
import { transferCustomToken } from './utils/transferToken';
const NETWORK = clusterApiUrl("devnet");
let lamportsRequiredToPlay = 0.1 * LAMPORTS_PER_SOL
const gameWalletPublicKey = new PublicKey("62AtDMhgaW1YQZCxv7hGBE7HDTU67L71vs4VQrRVBq3p")

function App() {
  const [provider, setProvider] = useState()
 const [providerPubKey, setProviderPub] = useState()
  const history = useHistory()
  /**
  *
  * Connection to the Solana cluster
  */
 const connection = new Connection(NETWORK);

 const playStack = async () =>{
   /**
    * Flow to play the game
    * 1. Check if the user is logged in
    * 2. Check the wallet has SOL in it
    * 3. If no SOL then ask him to fund the wallet first
    * 4. If required SOL present the, proceed with the transaction
    *
    */

   /**
    * Check if the user is logged in
    */
   if(!providerPubKey){
     alert("Ooops... Please login via wallet")
     return
   }

   /**
    * Check if the user has SOL in his wallet
    */
    const accountBalance = await connection.getBalance(providerPubKey)
    const balanceInLamports = accountBalance ? parseInt(accountBalance):0
    if(balanceInLamports < lamportsRequiredToPlay){
     alert("Not enough balance, please fund your wallet")
     return
   }
  
   /**
    * If user has required SOL in the wallet, then deduct the amount
    */
   lamportsRequiredToPlay = lamportsRequiredToPlay/LAMPORTS_PER_SOL
   const result = await transferCustomToken(provider, connection, lamportsRequiredToPlay,providerPubKey, gameWalletPublicKey)
  
   if(!result.status){
     alert("Error in sending the SOL tokens, Please try again!!!")
     return
   }


   /**
    * If the status is true, that means transaction got successful and we can proceed
    */
   history.push('/stack')
      
 }

 const loginHandler = () =>{
   if(!provider && window.solana){
     setProvider(window.solana)
   }else if(!provider){
     console.log("No provider found")
     return
   }else if(provider && !provider.isConnected){
     provider.connect()
   }
 }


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


 useEffect(() => {
   if ("solana" in window && !provider) {
     console.log("Phantom wallet present")
     setProvider(window.solana)
   }
 },[])

 return (
   <div className="App">
       <header>
         <h2 className="gameHeader">Stack game on Solana</h2>
         {!providerPubKey && <button className="loginButton" onClick={()=>loginHandler()}> Login</button>}
         {providerPubKey && <span>{providerPubKey.toBase58()}</span> }
       </header>
       <div className="gameThumbnail">
           <img src={stack} alt="Stack Game" />
           <button className="playButton" onClick={() => playStack()}>Play Stack</button>
       </div>
   </div>
 );
}

export default App;
```
Clone the backend repo which will run by default at 3001.
Backend repo url => https://github.com/solanauniversity/solana-games-backend
Add the wallet secret as WALLET_SECRET key in the env file.

Add the source code for the game we want to integrate with our application Check the source code of the game at : https://github.com/solanauniversity/solana-games
