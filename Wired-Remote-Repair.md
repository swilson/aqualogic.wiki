One of my wired remotes (AQL-WW-P-4) stopped transmitting. It would beep when you pressed a button, but nothing would happen. Hooked a logic analyzer up to the RS-485 transceiver on the remote, and saw this when I pushed a button.

![](bad_tx.png)

The A & B lines show the inverted edata when receiving, but when transmitting they are not inverted!

The transceiver is a MaxLinear SP3072EEN. Ordered a new one from Digi-Key, swapped it out and the remote is back in business.

![](tx.png)
