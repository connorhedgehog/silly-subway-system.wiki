The destination picker is the most complicated to setup out of the bunch, but can be used on its own and doesn't require a private key or anything.

You'll need, at minimum, a computer, 4 advanced monitors, a dispenser, a barrel or chest, and 2 redstone relays. You'll also obviously need rails, powered rails, and a bunch of network cables and modems.

First things first, figure out where your rails are going to be. You'll want an outgoing and incoming set, looking something like this:

<img width="801" height="391" alt="image" src="https://github.com/user-attachments/assets/b7481087-0776-4ef0-b479-640a84ad9d5d" />

Make sure your monitor is in reaching distance of your outgoing rails, since players will need to use it while in a minecart.

Put a dispenser on your outgoing powered rails as seen in the image, with a redstone relay connected to it and a separate one connected to just the rails, like this:

<img width="279" height="170" alt="image" src="https://github.com/user-attachments/assets/b05a8b7b-f4e7-47dd-881f-1ee17e8cfd0b" />

Connect those up to the computer, and save the names of the relays. You'll need them for the config later. 

You can optionally add a cactus and a hopper to your incoming rails, going into your chosen storage. Whether you do that or not, make sure you hook up your storage to the computer as well.

### Turns
For the turns, they're pretty simple. Set up your turns like this, with a redstone relay underneath connected to the modem (save those relay names too!):

<img width="191" height="188" alt="image" src="https://github.com/user-attachments/assets/e6f30ecd-b828-4ea8-9f57-6985a2d02533" />

The minecart will usually go straight across these, but when the specific destination is chosen, the redstone relay powers the rail and makes it turn the other direction.

If yours are the opposite of this, don't worry. Just keep this in mind for the config, and continue setting up as normal.

You can have 4 destinations maximum. The last destination, or the only one if you only have 1 total, is the one going straight across the turns without turning.

### Config
When you install the program, it should come with a default config. Terminate the program (if it's open) and run `edit config.macl` to edit it.

First thing's first, put in all of the relay names that you saved earlier. The one connected to the rails directly, near the dispenser, is the railRelay. Everything else explains itself, either through name or through the extensive comments in the config.

If your rails were the opposite of the image earlier, set "invertRails" to true.

