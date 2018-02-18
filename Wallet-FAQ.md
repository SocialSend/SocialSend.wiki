## Frequently Asked Questions

### My wallet will not sync

Versions 1.0.0.7 and earlier currently have sync problems.  To fix the problem, on the GUI wallet goto TOOLS --> Debug Console and type:

     > addnode  76.8.60.138 add

Or from CLI wallet:

     > send-cli addnode 76.8.60.138 add

Then wait a couple minutes and it will start syncing.

### I’m seeing a lot of conflicted and/or orphan transactions as a result of staking but not winning those blocks. Is there a way to clean them up and not show them? I don’t like seeing them.

`Yes, there is a simple way and it doesn’t (or shouldn’t) affect your coin balance.`

    `Backup your wallet if you haven’t done so recently. (this is just a precaution and not mandatory)`
    `In your Qt wallet, go to Tools -> Wallet Repair`
    `Run the Recover Transactions 1 (zapwallettxes=1)`

`It will now go through your wallet and scrub out the orphan transaction. Should take few minutes.`

### How do I make a backup of the blockchain so I can avoid a full resync if something goes wrong?

`After a successful full resync, and if your wallet it working fine, you can make a backup of the good blockchain by following these steps below:`

    `Close your wallet gracefully (File -> Exit or ./pivx-cli stop)`

    `Go to your blockchain data directory. (default directories listed below)`

    `Copy the 2 folders (blocks & chainstate) elsewhere. (Some other directory or drive)`

    `You can now start the wallet again.`

`Now, if you face a corrupt blockchain issue again, you can close the wallet then delete the 2 folders (chainstate & blocks), copy over the good backup blocks & chainstate folders to it, then restart the wallet.`

### Where is my wallet.dat, blockchain and conf files located?

`By default, they are located in the following locations for each OS type:`

`Windows`
`Go to Start > Run > %APPDATA%\SEND`
`(or just enter the above path in explorer)`

`OSX`
`~/Library/Application Support/SEND`
`(/Users/“username”/Library/Application Support/SEND)`

`Linux`

`~/.send`