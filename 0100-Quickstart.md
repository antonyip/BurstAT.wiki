If you're here, you're probably either interested in whatever this is. So let me just do a quick "Hello World" Example graphically first, then you get to try it yourself if you want. Trying it yourself will cost you BURSTCOIN, but think of it as a donation to me for writing all these walls of text.

Here we have a script. https://github.com/antonyip/BurstAT/blob/master/at/SimpleAT.txt Read through it if you want to. But it is really of no major consequence. This code was compiled using the compiler at http://burst.lexitoshi.uk/smartcontractor.html#atassembler and generated a code that is

`0100000000bd595fe2e8784e6e010100000000f2052a01000000010200000000943577000000003033040303000000352501040000001b040000002d3507030300000035060305000000220500000001000000de320a03330204020000001a2800000033000406000000220600000001000000be331601000000003302040200000028`

This code is then fed to the online wallet where the details are filled in as such.
![CreateAT](https://github.com/antonyip/BurstAT/blob/master/img/CreateSimpleAT.png)

The response comes from the server
![ATCreated](https://github.com/antonyip/BurstAT/blob/master/img/CreateSimpleATResponse.png)

You can see the text version @ https://github.com/antonyip/BurstAT/blob/master/response/SimpleATResponse.txt

We then get the BURST account of the AT after the thing has 1 confirmation.  
.insert photo of BURST Account.

We fund the account with some burst, so that the code can start running.  
.insert photo of BURST funding.  
.insert photo of AT showing balance.  

And the AT is ready to run.

Now all you need to do is send 50 BURST to the BURST account at BURST-xxxx-xxxx-xxxx-xxxxx and it will return you 20 BURST automatically! If you send it anymore, it will still return you 20. However, if you send it less than 50, it will ignore you based on the code.


