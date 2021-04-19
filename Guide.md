## <code>let's start from the beginning: </code>
This is the first thing you will see:

<img src="https://drive.google.com/uc?export=view&id=1kjCE2xlxLRO5ug0U147RFYMnMc3X06M5" width="500" /> 

It's the starting point where you can have 3 rows of inputs:
* ip address
* mask 
* number of subnets

and the ckeck box which tells us if we want to use the function VLSM.

* In first line (ip) just write the ip you need to calculate.
* In second line (mask) you need to fill it with the address you use like for example <code>255.255.255.192</code> also you can fill it with simplified address such as <code>/26</code> or just <code>26</code>
* In third line just write how many subnets you want or just left it with <code>1</code> if you dont want any subnets
* Fourth input VLSM is the tool which allows you to calculate odd numbers of subnets

## <code>The Output Page:</code>

<img src="https://drive.google.com/uc?export=view&id=1-PJ6JUowlA4iwYhwS_sAcyo8oHzAjBiB" width="500" /> 

### first look:
Here a lot things to cover lets start with

### <b>Top section: </b>

here are three outputs all three are nothing but the input data you gave at the beginning

### <b>Output section below: </b>

Here are seven outputs:

* Net address
  * It is multiplication of ip by the mask in binary form
* Broadcast address
  * It is comparing the ip address with binary fragrances
* Subnets
  * Here you can choose subnet using arrows on the sides
* First address
  * It is the first addres in your network
* Last address
  * It is the last addres in your network
* Hosts
  * Here you can find number of avirable hosts in your network
* Class
  * Here is class of your ip address

<b>Lets Talk more about the VLSM function: </b>

We know already what it does but you need to know how to use it.
Remember that the VLSM Func. was build mainly for even subnets, this does not mean you can't use it other way
but you have to know that IPA have "secret" function, well, app is ignoring mask whenever VLSM box is checked to
avoid incorrect subnets, of course in output page on top you will see which mask he chose.

<b>VLSM window: </b>

<img src="https://drive.google.com/uc?export=view&id=1PzuNfSFyDJTkHbSkFoBIqSLOWFlngCoU" width="300" /> 

Here is were you can tell how many hosts, subnet needs to have by double clicking on number you can change value (from <code>1</code> to <code>999</code>)

 


## <code>[Home](https://github.com/SquirrelPL/IPA/wiki)</code> <img src="https://www.shareicon.net/data/512x512/2016/05/08/761850_arrows_512x512.png" width="25" /> 