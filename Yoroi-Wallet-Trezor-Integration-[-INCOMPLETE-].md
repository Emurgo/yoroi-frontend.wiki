## Introduction
With this functionality an user would be able to use a Trezor Hardware Wallet with Yoroi.

User will be able to:
1. Setup a new Yoroi Wallet without exposing its private key/ mnemonics in a computer.
2. Send ADA using the Trezor Wallet Security.

## Benefits
1. Improved security by using an external hardware.

## Prerequisite
1. Trezor Model T - Version 2.0.8 or later. (Support for Trezor One is supposed to come by mid-next year according to some information in Reddit).
2. Initial configuration of the Trezor should have been already done.

## Trezor Integrated Wallet Creation
1. Install or update to a supported version of Yoroi.
2. Select Connect to Trezor Hardware Wallet in the main Yoroi page - where Restore Wallet and Create Wallet also appears -.
4. Connect the Trezor device to the computer and follow the steps to export the master public key for a Cardano Wallet.
5. By default, Yoroi will use the Trezor device name as the wallet name, but it can be modified by the user.

## Send ADA using Trezor
1. Go to the Send Tab as usual, fill with the receiver's address and desire amount.
2. Press NEXT button and select option to sign transaction.
3. Approve the transaction on the Trezor device.

## Low Level Implementation Design

### Trezor Integrated Wallet Creation
1. For any Yoroi Wallet account we need to create `adaWallet`, `masterKey` and `cryptoAccount` object.  
`adaWallet`     = no change  
`masterKey`     = use exported public key from Trezor device as master key  
`cryptoAccount` = use object like below
```
const cryptoAccount = {
  root_cached_key: use exported public key from Trezor device,
  derivation_scheme: 'V2',
  account: 0
};
```

2. `localStorage` changes

BEFORE:    
```
ACCOUNT = {
"account": 0,
"root_cached_key": "root_cached_key",
"derivation_scheme": "V2"
}
```
```
LAST_BLOCK_NUMBER = "last_block_number"
```
```
WALLET = {
  "adaWallet": {
    "cwAccountsNumber": 1,
    "cwAmount": {
      "getCCoin": "1000000"
    },
    "cwId": "1",
    "cwMeta": {
      "cwAssurance": "CWANormal",
      "cwName": "TEST-ADA",
      "cwUnit": 0
    },
    "cwPassphraseLU": "2018-10-26T18:26:43+09:00"
  },
  "masterKey": "masterKey"
}
```
```
testnet-TERMS-OF-USE-ACCEPTANCE = true
```
```
testnet-USER-LOCALE = en-US
```

AFTER:
```
ACCOUNT = {
"account": 0,
"root_cached_key": "public key from Trezor device",
"derivation_scheme": "V2"
}
```
```
LAST_BLOCK_NUMBER = "last_block_number"
```
```
WALLET = {
  "adaWallet": {
    "cwAccountsNumber": 1,
    "cwAmount": {
      "getCCoin": "1000000"
    },
    "cwId": "1",
    "cwMeta": {
      "cwAssurance": "CWANormal",
      "cwName": "TEST-ADA",
      "cwUnit": 0
    },
    "cwPassphraseLU": "2018-10-26T18:26:43+09:00"
  },
  "masterKey": "public key from Trezor device",
  "walletTypeInfo": {
    "type": "CWTHardware",
    "vendorInfo": {
      "vendor": "trezor.io",
      "model": "T",
      "deviceId": "deviceId",
      "lable": "T1",
      "majorVersion": 2,
      "minorVersion": 0,
      "patchVersion": 8,
      "language": "english"
    }
  }
}
```
```
testnet-TERMS-OF-USE-ACCEPTANCE = true
```
```
testnet-USER-LOCALE = en-US
```

3. app/domain/Wallet.js `Wallet` changes
```
  id: string = '';
  address: string = 'current address';
new ->  typeInfo : WalletTypeInfo;
  @observable name: string = '';
  @observable amount: BigNumber;
  @observable assurance: AssuranceModeOption;
  @observable passwordUpdateDate: ?Date;
```

```
app/types/walletTypes.js
// @flow
export type WalletType = 'CWTWeb' | 'CWTHardwareBacked';

export type HardwareWalletVendorInfo = {
    vendor : string,
    model: string,
    deviceId: string,
    lable: string,
    majorVersion: string,
    minorVersion: string,
    patchVersion: string,
    language: string
};

export type WalletTypeInfo = {
    type: WalletType,
    vendorInfo: ?HardwareWalletVendorInfo
};
```

4. other changes, we need to change following modules similar to `restoreWallet` implementation. 
```
app/action => Action for Connect to Trezor
```
```
app/store => Pass Action from View to API
```
```
app/containers => View containers(dialog)
```
```
app/components => View base components
```
```
chrome => add static files(js/html) needed for Trezor connection
```
```
chrome/manifest.[ENV].json => Add permission to allow Trezor Connect API and load static files needed for Trezor connection
```
```
scripts => change build script to move static files(js/html) needed for Trezor connection to build directory
```

5. getting public key from Trezor Wallet(sequence diagram).  

https://drive.google.com/open?id=1kz9TSb-XvXCbycRmka-sAIu4sJsKQa3C
  
[TODO] If we keep this doc in wiki then i think we need to use some CDN for image or we can add this doc to repo. 


### Send ADA using Trezor Sign Transaction
[TODO]

## Reference
[TODO]