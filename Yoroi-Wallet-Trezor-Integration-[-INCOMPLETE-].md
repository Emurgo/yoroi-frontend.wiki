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

3. getting public key from Trezor Wallet.
https://drive.google.com/open?id=1kz9TSb-XvXCbycRmka-sAIu4sJsKQa3C
![](https://drive.google.com/open?id=1kz9TSb-XvXCbycRmka-sAIu4sJsKQa3C)












## Reference

https://github.com/trezor/connect/tree/develop/src/js/webextension

https://github.com/trezor/connect

https://github.com/trezor/trezor-mcu

https://github.com/trezor/trezor-core

https://github.com/trezor/trezord-go

## Emulator Trezor One
OS : Ubuntu 16.04.5 Desktop http://releases.ubuntu.com/16.04/
1.  Install Git : https://git-scm.com/download/linux
2.  Install Docker : https://docs.docker.com/install/linux/docker-ce/ubuntu/
3.  Install udev rules : https://wallet.trezor.io/data/udev/trezor-udev_2_all.deb
4.  Install TREZOR Bridge : https://wallet.trezor.io/data/bridge/2.0.19/trezor-bridge_2.0.19_amd64.deb
5.  sudo systemctl edit --full trezord.service
6.  change "ExecStart=/usr/bin/trezord" to "ExecStart=/usr/bin/trezord -e 21324"
7.  systemctl restart trezord
8.  Clone : git clone https://github.com/trezor/trezor-mcu
9.  sudo apt-get install libsdl2-2.0-0
10. cd trezor-mcu
11. sudo ./build.sh EMU
12. sudo ./build/trezor-emulator-v[X.X...].elf
13. For Test: goto "https://trezor.io/start/" and select "Trezor One" then select "Continue to wallet"
