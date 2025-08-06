The ATM and turnstile use private keys, making sure that a player can't just change their balance and get infinite money. However, every ATM and turnstile you use needs to have the same private key for this to work.

When you install either the ATM or turnstile software, it should explain this to you and ask if you'd like to generate a private key. The first time this happens, say yes. Then, terminate the program once it automatically reboots, put a floppy disk in a connected disk drive, and copy the private key to it by running `copy privateKey disk/privateKey`. 

Once you install another program that needs a privateKey, tell it that you don't want to generate one. Once it automatically reboots, terminate the program, put the floppy disk from earlier in a connected disk drive, and copy the private key to that computer by running `copy disk/privateKey /privateKey`.

Don't let anyone you don't trust have the private key to your system! It's what lets the ATM and turnstile change the balance, meaning anyone who has it could do the same.