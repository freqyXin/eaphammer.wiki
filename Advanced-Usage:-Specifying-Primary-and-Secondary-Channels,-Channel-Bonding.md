_Note: this is an Advanced Usage section. The command line options demonstrated in this section can be revealed using eaphammer's advanced help module: ./eaphammer -hh_

As we described in [VI.1 - 802.11n Basics - Creating Rogue APs with 20Mhz Channel Widths](VI.1---802.11n-Basics---Creating-Rogue-APs-with-20Mhz-Channel-Widths), access points with a channel width greater than 20MHz are created using a process known as Channel Bonding. Simply put: Channel Bonding is the process of combining two 20MHz channels to create a channel that is 40MHz wide. This allows for greater throughput. The two 20MHz channels are referred to as the primary and secondary channel, respectively.

The primary channel is specified using the --channel flag. The secondary channel is automatically calculated at a 20MHz offset from the primary channel.

You can use the --ht40 flag to manually place the secondary channel either above or below the primary channel on the frequency spectrum.

`# secondary channel above primary channel`

`./eaphammer -e spikeyfruit -i wlan0 -c 1 --hw-mode n --ht40 plus`

`# secondary channel below primary channel`

`./eaphammer -e spikeyfruit -i wlan0 -c 6 --hw-mode n --ht40 minus`

The primary and secondary channel that you choose must combine to create a valid 40Mhz channel. For example, the following command will fail because resulting 40Mhz channel would fall below the 2.4GHz spectrum:

`# this will not work: can't have a secondary channel less that 1`

`./eaphammer -e oops --hw-mode n --channel 1 --channel-width 40 --ht40 minus`

To make things easier, you can let eaphammer choose a valid secondary channel for you. This is done either by using --ht40 auto or by omitting the --ht40 flag completely:

`# automatically selects a valid secondary channel`

`./eaphammer -e easyPeasy --hw-mode n --channel 1 --channel-width 40 --ht40 auto`

`# also automatically selects a valid secondary channel (with less typing)`

`./eaphammer -e ezpz --hw-mode n --channel 1 --channel-width 40 `