# Idena app URL scheme `dna://`

Idena app supports handling URL with the following format:

```
dna://<method>/<version>?<parameters>
```
Currently version `v1` must be used. 

There are two methods supported:
1. Sending DNA coins: `send`
2. Authentication with a client's public key: `signin` 

## Send DNA coins 
URL example for sending DNA coins:
```
dna://send/v1?address=0x01234567891...&amount=123&comment=mycomment
```

## Sign-in with Idena
URL example for signing in with Idena public address:
```
dna://signin/v1?token=session_token&
            callback_url=https%3A%2F%2Fmywebsite.com&
            nonce_endpoint=https%3A%2F%2Fmywebsite.com%2Fauth%2Fv1%2Fstart-session&
            authentication_endpoint=https%3A%2F%2Fmywebsite.com%2Fauth%2Fv1%2Fauthenticate
            favicon_url=https%3A%2F%2Fmywebsite.com%2Ffavicon.ico
```
1. `token` is GUID string. It can be generated in the client's browser. 

2. `nonce_endpoint` specifies url for the POST method to get a random nonce from the website server. 

Successful response with a random nonce has to be provided. Nonce must have `signin-` prefix. 
See example `POST /start-session` method below.

3. `authentication_endpoint` specifies url for the POST method for the authentication. 

Successful response with `authenticated` flag has to be provided. 
See example `POST /authenticate` method below.

4. `callback_url` specifies url that will be opened in the client's browser automatically after successful authentication. 

5. `favicon_url` specifies custom url for the icon displayed for user in the Idena app (optional parameter).

![Sign-in with Idena](https://idena.io/images/SignInWithIdena2.png)

**Method `POST /start-session`**

Request body example:
```
 {
  "token": "428489af-3ca1-4861-b1c7-5f634f6466e2",
  "address": "0xFf893698faC953dBbCdC3276e8aD13ed3267fB06"
}
```
Successful response example:
```
{
  "success": true,
  "data": {
    "nonce": "signin-0652c409-17ef-4ad6-b580-3faaefcc204d"
  }
}
```
Nonce provided in the response data must have `signin-` prefix. 

Fail response example:
```
{
  "success": false,
  "error": "This is a error message"
}
```

**Method `POST /authenticate`**

Request body example:
```
{
  "token": "428489af-3ca1-4861-b1c7-5f634f6466e2",
  "signature": "0xe0434ea8ff5123a570b6b7e5f1b837af4524372d4552021bfcede66219abe00c
                376a8c8417299be23938b9644ba922ffd36bbbdd1cdf15719da9b2af9affdec601"
}

```
Successful response must be returned if user's address is equal to address derived from the signature (e.g. [function signatureAddress](https://github.com/idena-network/idena-auth/blob/30c3f8f5406592bb297bd78a4e931ed2228d017b/core/auth.go#L109) to get address from the nonce signature). [Ethereum utils](https://github.com/ethereumjs/ethereumjs-util) can be used for signature verification as following:
```
 import {
   bufferToHex,
   ecrecover,
   fromRpcSig,
   keccak256,
   pubToAddress,
   rlp,
 } from 'ethereumjs-util'
   ...
   const nonce = 'signin-0652c409-17ef-4ad6-b580-3faaefcc204d'
   const signature = '0xe0434ea8ff...'
   const nonceHash = keccak256(rlp.encode(nonce))
   const {v, r, s} = fromRpcSig(signature)
   const pubKey = ecrecover(nonceHash, v, r, s)
   const addrBuf = pubToAddress(pubKey)
   const addr = bufferToHex(addrBuf)
   return addr
```


Successful response example:
```
{
  "success": true,
  "data": {
    "authenticated": true
  }
}
```
Failed authentication response example:
```
{
  "success": true,
  "data": {
    "authenticated": false
  }
}
```
Fail response example:

```
{
  "success": false,
  "error": "This is a error message"
}
```

### Additional methods

These method are not used for the Idena authentication protocol. 

**Method `GET /get-account`**
Request example:

```
/get-account?token=428489af-3ca1-4861-b1c7-5f634f6466e2
```
Successful response example:
```
{
  "success": true,
  "data": {
    "address": "0xFf893698faC953dBbCdC3276e8aD13ed3267fB06"
  }
}
```
Fail response example:
```
{
  "success": false,
  "error": "This is a error message"
}
```
**Method `POST /logout`**
Request body example:
```
{
  "token": "428489af-3ca1-4861-b1c7-5f634f6466e2",
}
```
Successful response example:
```
{
  "success": true,
  "data": {
    "loggedout": true
  }
}
```
Failed log out response example:
```
{
  "success": true,
  "data": {
    "loggedout": false
  }
}
```
Fail response example:
```
{
  "success": false,
  "error": "This is a error message"
}
```
