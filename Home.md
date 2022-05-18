### chat

It can run GB firmware/software, but not play GB games, right? It is a TEC-compatible computer with a GB cart slot to make use of a GB carts huge ROM and nvRAM capacity. It won't play GB games. The idea behind this is to help you learn how to code CPLD's. A CPLD is a FPGA, just a different name (and other differences). Programming needs a $10 USB programmer from ebay (USB Blaster). As for the code, you can use the visual designer where you just drag logic chips and draw wires, or you can code in a specific language. I'll upload all the code here. Using a CPLD for address decoding for example means you can fully reconfigure the memory map in seconds and it doesn't have the same issues the original TEC did with address decoding. You can also change how the 7-segment driver works, the TEC must constantly refresh the LED's, you *could* code a driver in the CPLD to do that for you to free up the z80 for more important things. And finally, the keypad CPLD, it emulates the original chip but it can also be expanded to hundreds of keys, or even a ps2 keyboard

can a FPGA be made to emulate a 74C923? If so, can u get FPGAs in 20 pin DIP (or SOIC) packages ? yes, the second CPLD on the board emulates the '923 and heaps of room to spare. I've got some dip PCBs coming in a week that'll convert the QFP package to dip 28 (A quad flat package (QFP) is a surface-mounted integrated circuit package with "gull wing" leads extending from each of the four sides.) https://en.wikipedia.org/wiki/Quad_flat_package

Ben;  the circuit, 'll upload it in files 
 
They are included and fixed on the next revision, but yes on that revision keyboard pull up row resistors, and a wire to map the ROM to the ROM and the RAM to the RAM (I had them backwards) which worked fine but may cause confusion if you were to fit the IC's to where the silkscreen says. IIRC that EEPROM also has a modified monitor with a couple of erase/copy/write routines in it to copy from ram to a GB cart. the SCH isn't for that pcb. I'll send you the correct schematics / Gerber's. Disregard, that github is for the DIP CPLD. I have a copy of the updated monitor with the routines though. If you can dump that one, you should see the new code down the bottom.

### 2x22 socket vs 1x32

1x32 is a Gameboy game carts - we have them in our store for like $8, I'll grab you the $4 link. 
https://www.aliexpress.com/item/1005001774816571.html...

![](https://github.com/SteveJustin1963/tec-GBA-BG/blob/main/pics/Pokemon%20GBC%20Games%20Series%2016%20Bit%20Video%20Game%20Cartridge%20Console%20Card%20Classic%20Game%20Collect%20Colorful%20Version%20English%20Language_Game%20Collection%20Cards_%20-%20AliExpress_page-0001.jpg)

These probably don't have the battery inside, for that you'll want a cart with the game 'perfect dark', these are a little more expensive at USD $4.50 ea shipped to AU, or you can add your own coin cell/ holder / rechargeable battery if that's the way you want to go. Or, replace the SRAM with FRAM. 

![](https://github.com/SteveJustin1963/tec-GBA-BG/blob/main/pics/216936971_10158192456405869_8650335024998492542_n.jpg)

### How
clock isn't used on these, nor is audio_in. reset can be tied to X80 reset, it just sets the banks to 00's.  WR and RD are for writing and reading to SRAM/flash/banking. CS is asserted when you want to access the SRAM, its otherwise X80 compatible in timings and all that good stuff. Just feed it 5v and gnd. There's also a 9600 bps modem cart for the GB, IR transceiver carts, ultrasonic fish finder, Aprilia scooter ecu interface, www.aprilia.com, all kinds of really odd devices.

![](https://github.com/SteveJustin1963/tec-GBA-BG/blob/main/pics/214411736_10158192478090869_7950355688786903180_n.jpg)

### link for the connector /part number
$2 a pop, https://www.aliexpress.com/item/1005002017281326.html  

![](https://github.com/SteveJustin1963/tec-GBA-BG/blob/main/pics/241389135_10158286503960869_3780352322921528001_n.jpg)

### IO / Memory
No IO on the Gameboy, but you could redirect IO / Address writes to make it do what you want at the hardware level.

### idea of the SNES cart 
cart programmers are cheaper than EPROM programmers, It solves the memory map and storage problem i.e. it forces a choice!, no need to source a disappearing resource, small size EPROMs and RAMs. Needs very little supporting hardware (if any?) and could be retro fitted. I am sure someone could write a small boot / supervisor program to page the banks, lots of software options! We've developed custom carts based around FPGA's so we can set any memory map we like, even IO mapping. Best to use off the shelf stuff though. once you have the slot for the cart anything is possible. it takes up so little real-estate on the board and at a dollar it makes sense to drop one in.  One day we may be sharing games and code on carts!
- CJ I might just email you the card image
- I can't see any downside, is there any? 
- It's very retro that's for sure! 
- When can we have it?
- BG send over the image, unless you want the TEC1 boot-loader on there?
- CJ I do have a USB cart, I think it has LSDJ on it, another project that fell by the wayside...(www.littlesounddj.com - Little Sound Dj is a Game Boy music sequencer used by video game musicians, Grammy winners, and chiptune virtuosos over the world.) 
- BG what brand? The dragon cart and drag'n'drop would be awesome for development
- CJ It's the EMS one. Had it for a while, can't remember when I got it.


- AM So if this looks like 64k on the bus, and I map a bunch of them into 16M physical space, my mind boggles at the total capacity
- BG if you're after a little more room, you can also get 32M byte Flash + 128k byte SRAM, battery backed
- AM if you have a link that would be welcome. I might stick a few in for library routines.
- BG That's a lot of libraries!!! '22in1' gbc carts will get you what you're looking for
- AM I am wanting to try running a Z-80 as a multi user system with very high level programming functions. 
- Basically any chunk of code you can think of gets switched in and run. Will chew through a lot of memory.
- BG sounds interesting! You might want to look at implementing the GBA cart bus? It'll give you access to 256mbyte flash, 128k sram?

- JH Brilliant. An obviously flexible and proven retro technology solution. 
- Great also to hear ideas from Ben Grimmett again. This group is awesome.

- MJ Ben, are you thinking this cartridge is it, when it comes to all the RAM or ROM the TEC would address?
- Or are you still thinking of having a particular address space (like I have above) dedicated to the GB cartridge, 
- which would mean a bit of tom-fooler would be required to access all the addressable memory off the cart.
- BG My opinion is, don't build it with a fixed memory map.
- MJ OK... but I don't know what that looks like. I havn't seen a schematic from anyone that I can start designing the PCB for.
- BG it means there is no address decoding, just the bus goes to an expansion, 
- the user can add their own idea of a perfect memory map. 
- Given a GBC cart has all its own decoding, you could plug that in and have an instant system with 4MB of ROM, 32KB of RAM, decoded correctly for no bus congestion. 
- With a little re-working of the monitor it'll boot and run just fine off a cart too. 
- Are you building this system? I thought Craig Jones was?
- MJ I've been designing my own for a while, hence the TEC-2014 moniker.
- BG you should make a GBC - 2014 card! you'll shake up the 2014 industry!


- CJ I sure am going to have a go at this! Got what I need on order, I already have a few bits and pieces. 
- Sorry I didn't recognise the Joey Jr V2cc Cart Flasher in the top right of your picture above! 
- Maybe a better pic and a link may help others who want to have a go at this find it.
- BG edited the post with links to ours, chinese and competitors products

- MJ For those interested, here are some website I found that discuss the memory map of the Gameboy. 
- Pretty interesting the way the implemented it.
- http://gameboy.mongenel.com/dmg/asmmemmap.html
- https://raphaelstaebler.medium.com/memory-and-memory...
- https://b13rg.github.io/Gameboy-MBC-Analysis/
- DuoDreamer's Dreamscape   https://GAMEBOY.MONGENEL.COM
- BG just fyi, all chinese carts use the mbc5 memory mapper
