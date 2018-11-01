## Introduction
With this functionality user would be able to use Yoroi Wallet with Trezor Hardware Wallet.

User  could:
1. Create/Use Cardano ADA Wallet account without Yoroi recovery seed and password.
2. Send ADA using Trezor Sign Transaction (without Yoroi password).

## Benefits
1. Improved security

## Prerequisite
1. Only supported for Trezor T model with Version 2.0.8 or later.
2. Does not supports Trezor One model.
3. Trezor device firmware should installed(Trezor comes with no firmware installed) and initialized(backup process done).
4. Trezor device should be connected with computer and must be in unlocked state(screen unlock).
5. Trezor device is needed to create wallet account and do transactions. 
6. Existing users must create a new Yoroi account to use with Trezor Device, can't use existing Yoroi account.
7. Existing users have to manually transfer ADA from existing Yoroi Wallet to Trezor Integrated Yoroi Wallet.

## Trezor Integrated Wallet Creation
1. Install supported version of Yoroi.
2. Select Language and Terms.
3. Select Connect to Trezor Hardware Wallet on Add Wallet page.
4. Connect Trezor device to computer and follow steps to export public key.
5. User needs to enter/edit wallet name, by default, Trezor device name will be fetched and user can use it as wallet name(it will not synced with Trezor device name even if user changes Trezor device name late) plus user can also give name of his/her choice.

## Send ADA using Trezor Sign Transaction
1. Goto Send Tab as usual, fill receiver's address and amount.
2. Press NEXT button and select option to sign transaction.
3. Approve transaction on Trezor device.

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