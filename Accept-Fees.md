Accept fees from the game player

The DApp (Decentralised Application) which we are building accepts the payment in the form of SOL tokens and lets users play the game after they have paid. The tokens which we receive can be interpreted as a game fee. The same model can be applied to any DApp which can provide service after receiving the payment. To make the payment to the DApp possible, we will first integrate the Phantom wallet which will enable users to send the payment.

Why we are using Circle API to accept the payment_
---
Circle is one of the leading crypto payment gateway which can be used accept the payment in fiat currency (USD) and then Circle automatically converts the currency to different crypto currency like ETH or SOL. The API document is user friendly and easy to integrate, hence going with Circle is one of the default choice for the upcoming DApps.

Generate Circle API token for sandbox environment
--
1-Circle API Sandbox environment(https://developers.circle.com/developer/docs/circle-apis-production-sandbox-environments)

2-Circle API sandbox token(https://login-sandbox.circle.com/)

Importants APIs to accept the payment in fiat (USD)
----
1- /v1/encryption/public: This API endpoint is the first endpoint which needs to be called with the Circle API Token to receive the unique publicKey and keyId for the transaction to be processed.

2- /v1/cards : This API endpoint is the second endpoint which needs to be called with card details with publicKey and keyId received from the step1. The Circle API server will return the id which will be further used to make the payment. Please find below the sample response of the API

```
/**
    * sample returned response
     
     cardResult = {
       "data":{
         "id":"bdf3e5d0-ef69-4864-9f6f-b6e254b4f7d8", //important key, as this key will be used in the payment API to make the payment
       "status":"pending","last4":"0007","billingDetails":{"name":"Customer 0001","line1":"Test","city":"Test City","postalCode":"11111","district":"MA","country":"US"},"expMonth":1,"expYear":2025,"network":"VISA","bin":"400740","issuerCountry":"ES","fundingType":"debit","fingerprint":"603b2185-1901-4eae-9b98-cc20c32d0709","verification":{"cvv":"pending","avs":"pending"},"createDate":"2021-09-26T22:35:19.195Z","metadata":{"phoneNumber":"+12025550180","email":"customer-0001@circle.com"},"updateDate":"2021-09-26T22:35:19.195Z"}}
      */
```
3- /v1/payments : This API endpoint is the second endpoint which needs to be called with the returned id from the step 2. This API will initiate the payment process at Circle API server. The returned response of this API will contain another id which can be use to query the status of the payment status. Initially the payment status will be in pending state. Please find below the sample response of the API
```
/**
     * Dummy payment response
     
    paymentResult = {
      "data":{
        "id":"40f3d404-2d34-492b-af80-c29ae5e90588", //paymentId of the transaction, we can query the status of the payment based on this key
        "type":"payment",
        "merchantId":"c147a9bc-8c20-4665-9430-6612a099ed29",
        "merchantWalletId":"1000176251",
        "source":{"id":"bdf3e5d0-ef69-4864-9f6f-b6e254b4f7d8","type":"card"},
        "description":"Merchant Payment","amount":{"amount":"5.00","currency":"USD"},
        "status":"pending",
        "refunds":[],
        "createDate":"2021-09-26T22:35:20.655Z","updateDate":"2021-09-26T22:35:20.655Z","metadata":{"phoneNumber":"+12025550180","email":"customer-0001@circle.com"}}}
    */
```
4- /v1/payments/:paymentId : This API endpoint will be used to find the status of the payment based on the provided the paymentId received from the step 3.
pending means the payment is waiting to be processed.

confirmed means the payment has been approved by the bank and the merchant can treat it as successful, but settlement funds are not yet available to the merchant.

paid means settlement funds have been received and are available to the merchant.

failed means something went wrong (most commonly that the payment was denied)

Please find below the sample reponse of the API

```
/**
     * Dummy payment status 
     
    paymentStatusResult = {
       "data":{
         "id":"40f3d404-2d34-492b-af80-c29ae5e90588","type":"payment","merchantId":"c147a9bc-8c20-4665-9430-6612a099ed29","merchantWalletId":"1000176251","source":{"id":"bdf3e5d0-ef69-4864-9f6f-b6e254b4f7d8","type":"card"},
         "description":"Merchant Payment","amount":{"amount":"5.00","currency":"USD"},
         "fees":{"amount":"0.45","currency":"USD"},
         "status":"confirmed","verification":{"cvv":"pass","avs":"Y"},"refunds":[],"createDate":"2021-09-26T22:35:20.655Z","updateDate":"2021-09-26T22:35:21.393420Z","metadata":{"phoneNumber":"+12025550180","email":"customer-0001@circle.com"}}}
      */
```
Importants functions to accept the payment in fiat (USD)
------------
fetchPCIKeys:
```
export const fetchPCIKeys = async () => {
  try {

    /**
     * API call to fetch the encryption key based on the token provided
     */
    let config = {
      headers: {
        'Content-Type': 'application/json;charset=utf8',
        'Authorization': `Bearer ${circleAPIAuthToken}`
      }
    };
    const result = await axios.get(`${circleAPIBase}/v1/encryption/public`, config)
    const encryptionPublicKey = result.data.data.publicKey
    const keyId = result.data.data.keyId
    return {
      encryptionPublicKey,
      keyId,
      status: true
    }

  } catch (err) {
    return {
      status: true,
      error: err
    }
  }

}
```
In the above code we are making the api call with Circle API token which we received from signing up for the payment gateway. circleAPIAuthToken : It is the token which you will received from the Circle API sandbox environment.

2-makePayment - Part 1:
```
export const makePayment = async (paymentParams) => {
  try {

    const keyId = paymentParams.keyId
    const publicKey = paymentParams.encryptionPublicKey
    const amount = paymentParams.amount

const exampleCards = [
      {
        title: '4007400000000007 (visa)',
        formData: {
          cardNumber: '4007400000000007',
          cvv: '123',
          expiry: {
            month: '01',
            year: '2025',
          },
          name: 'Customer 0001',
          country: 'US',
          district: 'MA',
          line1: 'Test',
          line2: '',
          city: 'Test City',
          postalCode: '11111',
          phoneNumber: '+12025550180',
          email: 'customer-0001@circle.com',
        },
      }
    ]

    const tempDetails = {
      number: exampleCards[0].formData.cardNumber.trim().replace(/\D/g, ''),
      cvv: exampleCards[0].formData.cvv
    }

    if (!publicKey || !keyId) {
      throw new Error('Unable to encrypt data')
    }
    //atob
    const decodedPublicKey = Buffer.from(publicKey, 'base64').toString('binary')
    const options = {
      message: await openpgp.message.fromText(JSON.stringify(tempDetails)),
      publicKeys: (await openpgp.key.readArmored(decodedPublicKey)).keys,
    }

    const ciphertext = await openpgp.encrypt(options)
    //btoa
    const encryptedMessage = Buffer.from(ciphertext.data).toString('base64')
    /**
   * API call to save the card details
   */
    const cardDetails = {
      "idempotencyKey": `${uuidv4()}`,
      "expMonth": 1, "expYear": 2025, "keyId": `${keyId}`,
      "encryptedData": `${encryptedMessage}`, "billingDetails": { "line1": "Test", "line2": "", "city": "Test City", "district": "MA", "postalCode": "11111", "country": "US", "name": "Customer 0001" },
      "metadata": { "phoneNumber": "+12025550180", "email": "customer-0001@circle.com", "sessionId": "xxx", "ipAddress": "172.33.222.1" }
    }

    let config = {
      headers: {
        'Content-Type': 'application/json;charset=utf8',
        'Authorization': `Bearer ${circleAPIAuthToken}`
      }
    };
    let cardResult = await axios.post(`${circleAPIBase}/v1/cards`, cardDetails, config)
    /**
     * sample returned response
     
     cardResult = {"data":{
       "id":"bdf3e5d0-ef69-4864-9f6f-b6e254b4f7d8", //important key, as this key will be used in the payment API to make the payment
       "status":"pending","last4":"0007","billingDetails":{"name":"Customer 0001","line1":"Test","city":"Test City","postalCode":"11111","district":"MA","country":"US"},"expMonth":1,"expYear":2025,"network":"VISA","bin":"400740","issuerCountry":"ES","fundingType":"debit","fingerprint":"603b2185-1901-4eae-9b98-cc20c32d0709","verification":{"cvv":"pending","avs":"pending"},"createDate":"2021-09-26T22:35:19.195Z","metadata":{"phoneNumber":"+12025550180","email":"customer-0001@circle.com"},"updateDate":"2021-09-26T22:35:19.195Z"}}
      */ 
  }catch (err) {
    return {
      status: false,
      error: err
    }
  }

  }
```
In the above code, we are making the API call with the required card details format described in the Circle API documentation. This api call is important to received the unique id to make the payment processed at Circle API server. idempotencyKey : This key should be generated uniquely to make the each payment unique. You can use uuidv4 library to generate the unique id for each transaction.

openpgp : It is the encryption/decryption library used to encrypt the data to be consumed from the Circle API server.

3-makePayment - Part 2 :
```
export const makePayment = async (paymentParams) => {
  try {
    /**
     * code from Part 1
     **/
const paymentCardDetails = {
      "idempotencyKey": `${uuidv4()}`,
      "amount": { "amount": `${amount}`, "currency": "USD" },
      "verification": "cvv", "source": {
        "id": cardReturnedKey,
        "type": "card"
      },
      "description": "", "channel": "",
      "metadata": {
        "phoneNumber": "+12025550180", "email": "customer-0001@circle.com", "sessionId": "xxx", "ipAddress": "172.33.222.1"
      },
      "encryptedData": `${encryptedMessage}`,
      "keyId": keyId
    }

    config = {
      headers: {
        'Content-Type': 'application/json;charset=utf8',
        'Authorization': `Bearer ${circleAPIAuthToken}`
      }
    };
    let paymentResult = await axios.post(`${circleAPIBase}/v1/payments`, paymentCardDetails, config)


    /**
     * Dummy payment response
     
    paymentResult = {
      "data":{
        "id":"40f3d404-2d34-492b-af80-c29ae5e90588", //paymentId of the transaction, we can query the status of the payment based on this key
        "type":"payment",
        "merchantId":"c147a9bc-8c20-4665-9430-6612a099ed29",
        "merchantWalletId":"1000176251",
        "source":{"id":"bdf3e5d0-ef69-4864-9f6f-b6e254b4f7d8","type":"card"},
        "description":"Merchant Payment","amount":{"amount":"5.00","currency":"USD"},
        "status":"pending",
        "refunds":[],
        "createDate":"2021-09-26T22:35:20.655Z","updateDate":"2021-09-26T22:35:20.655Z","metadata":{"phoneNumber":"+12025550180","email":"customer-0001@circle.com"}}}
    */

    // const paymentId = paymentResult.data.data.id
    return { status: true, paymentData: paymentResult.data.data }
    }
  catch (err) {
    return {
      status: false,
      error: err
    }
  }
```
In this function we are initiating the payment transaction at Circle API server. We need to make the api call with id we received in the part 1 of the above code.

4-checkPaymentStatus :
```
export const checkPaymentStatus = async (paymentId) => {
  try {

    if (!paymentId) {
      throw Error("Payment Id is required to fetch the payment status")
    }
    /**
     * API call to check 
     */

    const config = {
      headers: {
        'Content-Type': 'application/json;charset=utf8',
        'Authorization': `Bearer ${circleAPIAuthToken}`
      }
    };
    let paymentStatusResult = await axios.get(`${circleAPIBase}/v1/payments/${paymentId}`, config)
    /**
     * Dummy payment status 
     
    paymentStatusResult = {
       "data":{
         "id":"40f3d404-2d34-492b-af80-c29ae5e90588","type":"payment","merchantId":"c147a9bc-8c20-4665-9430-6612a099ed29","merchantWalletId":"1000176251","source":{"id":"bdf3e5d0-ef69-4864-9f6f-b6e254b4f7d8","type":"card"},
         "description":"Merchant Payment","amount":{"amount":"5.00","currency":"USD"},
         "fees":{"amount":"0.45","currency":"USD"},
         "status":"confirmed","verification":{"cvv":"pass","avs":"Y"},"refunds":[],"createDate":"2021-09-26T22:35:20.655Z","updateDate":"2021-09-26T22:35:21.393420Z","metadata":{"phoneNumber":"+12025550180","email":"customer-0001@circle.com"}}}
      */

    if (paymentStatusResult.data.data.status === "confirmed") {

      return {
        status: true
      }

    }
    return {
      status: false
    }
  } catch (err) {
    return {
      status: false,
      error: err
    }
  }
}
```
In the above code, we are trying to fetch the status of the payment using the payment id we received in the step 3. Sample reponse of the API has been added as comment which can help to integrate the API seamlessly.

5-requestSOLFromBackend :
```
export const requestSOLFromBackend = async (solAmount, selfPublicKey) => {
  try {

    /**
     * API call to fetch the encryption key based on the token provided
     */
    let config = {
      headers: {
        'Content-Type': 'application/json;charset=utf8'
      }
    };
    const result = await axios.post(`${backendBase}/transferToken`, {
      solAmount,
      toPublicKey: selfPublicKey
    }, config)
    if (!result.status) {
      return {
        status: false,
        message: "Please check the sender account balance, if it has SOL balance to transfer."
      }
    }

    return {
      status: true,
      message: "Successfully Transferred the amount."
    }

  } catch (err) {
    return {
      status: false,
      error: err
    }
  }
}
```
In the above function we are invoking the backend of the application which will credit the equivalent amount of SOL from the Game's wallet to the user's wallet. The API expects two parameters

1-solAmount: Amount which needs to be transferred in SOL only. (No lamports conversion)
2-toPublicKey: Public key of the user's wallet which will receive the amount in SOL.