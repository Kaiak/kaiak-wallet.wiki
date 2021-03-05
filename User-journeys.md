# Kaiak User Journeys

There are currently 2 main user journeys in Kaiak:

* Create or import wallet
* Receiving and sending Nano

«Videos» are recorded of the [KaiOS demo application](https://kaiak.cc/).

## Create or import wallet

When opening the app and no previous wallet exists on the device, the user has to create a new wallet.

### Create new wallet

For when the user wants to create their first wallet.

![Create wallet in Kaiak](https://github.com/Kaiak/kaiak-wallet/blob/master/media/flows/create-wallet.gif)

1. Read general information about Kaiak and the license under which the software is built.
2. Read information about the "Seed" and why this is important in order to keep funds safe.
3. The seed is generated, user has to acknowledge that seed is backed up.
4. The user has to set an alias for the first account in the wallet.
5. Lastly the user has to set a PIN for the wallet. This is to secure the seed locally on the phone.

### Import existing wallet

For when the user wants to restore an existing wallet on a new phone.

![Import wallet in Kaiak](https://github.com/Kaiak/kaiak-wallet/blob/master/media/flows/import-wallet.gif)

1. Read general information about Kaiak and the license under which the software is build.
2. User is presented information on how to change keyboard to English (US) to be able to input the seed.
3. User can now input the seed with their keyboard.
4. The user has to set an alias for the first account in the wallet.
5. Lastly the user has to set a PIN for the wallet. This is to secure the seed locally on 

## Receiving or sending Nano

For someone to send Nano they first need to recieve Nano. How to get Nano is better described over at [Nano.org](https://nano.org/en/get-nano)

### To receive Nano

![Receive Nano in Kaiak](https://github.com/Kaiak/kaiak-wallet/blob/master/media/flows/receive-nano.gif)

1. Open and unlock the wallet (created in the previous section)
2. Select the account in which you want to receive Nano
3. Select "Receive"
4. **_Show this QR code to someone who are to send you Nano_**
5. Go back
6. Select "Transactions" an see the updated balance in your account

### To send Nano

![Send Nano in Kaiak](https://github.com/Kaiak/kaiak-wallet/blob/master/media/flows/send-nano.gif)

1. Open and unlock the wallet (created in the previous section)
2. Select the account from which you want to send Nano
3. Select "Send"
4. Choose either "by QR" meaning you will scan the QR by camera, or by address meaning you will input the address manually
5. Input amount, or press "max" to send everything
6. Press "send" to send Nano
