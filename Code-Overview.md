# <code>Code Overview</code>

IPA is composed of many elements such as <code>Security()</code>, <code>Network</code> objects, <code>mashines</code> region and many others which will be discussed here.

## <code>Pass_Click</code>
The main program starts with pressing the first and only button in the main section which is calling <code>private void Pass_Click(object sender, EventArgs e)</code>

```cs
        public void GetInputs(){ 
            ip = IP.Text;
            mask = Mask.Text;
            subnet = Subnets.Text;
            vlsm = VLSMCheckBox.Checked;}
```

```cs
        private void Pass_Click(object sender, EventArgs e)
        {
            GetInputs();
            if (Security())
            {
                if (VLSMCheckBox.Checked)
                {
                    var Vlsm = new Vlsm(ip, mask, subnet, vlsm); //creates new VLSM window and gives variable which he took
                    Vlsm.FormClosing += delegate { this.Show(); }; //is subscibing to event (when window will close)
                    Vlsm.Show(); //is showing created window
                    this.Hide(); //is hiding Main window
                }
                else
                {
                    Output output = new Output(ip, mask, subnet, vlsm, list); //creates new Output window and gives variable which he took
                    output.Location = this.Location; //sets the position of the window
                    output.StartPosition = FormStartPosition.Manual; //sets the starting position of window being set in the manual
                    output.FormClosing += delegate { this.Show(); }; //is subscibing to event (when window will close)
                    output.Show(); //is showing created window
                    this.Hide(); //is hiding Main window
                }
            }
        }
```

This function is responsible for getting your inputs and passing them to calculation process but there is also security in between thanks to which the program is protected against unwanted ones that could spoil the program such as a bad ip that might look like this <code>Hello World</code> than that <code>192.168.0.1</code>

Also this function selects the correct path 1/2, based on VLSM is checked or not.

## <code>Security()</code>

Here is the Security it is responsible for program to not pass out. Function has three redirections to <code>[chceckIP()](https://github.com/SquirrelPL/IPA/wiki/Code-Overview#chceckip)</code>, <code>[chceckMask()](https://github.com/SquirrelPL/IPA/wiki/Code-Overview#chceckMask)</code>  and <code>[chceckSubnet()](https://github.com/SquirrelPL/IPA/wiki/Code-Overview#chceckSubnet)</code> (i know i spelled it all wrong) every redirection is returning us <code>true or false</code> value, like the <code>Security()</code> when ever all of three functions return <code>true</code>
```cs
        public bool Security()
        {
            int sum = 0;
            if (chceckIP())
                sum += 1;
            else
                IPFooter.BackColor = System.Drawing.Color.FromArgb(((int)(((byte)(180)))), ((int)(((byte)(0)))), ((int)(((byte)(0)))));
            if (chceckMask())
                sum += 1;
            else
                MaskFooter.BackColor = System.Drawing.Color.FromArgb(((int)(((byte)(180)))), ((int)(((byte)(0)))), ((int)(((byte)(0)))));
            if (chceckSubnet())
                sum += 1;
            else
                SubnetsFooter.BackColor = System.Drawing.Color.FromArgb(((int)(((byte)(180)))), ((int)(((byte)(0)))), ((int)(((byte)(0)))));

            if (sum == 3)
            {
                IPFooter.BackColor = System.Drawing.Color.FromArgb(((int)(((byte)(48)))), ((int)(((byte)(192)))), ((int)(((byte)(240)))));
                MaskFooter.BackColor = System.Drawing.Color.FromArgb(((int)(((byte)(48)))), ((int)(((byte)(192)))), ((int)(((byte)(240)))));
                SubnetsFooter.BackColor = System.Drawing.Color.FromArgb(((int)(((byte)(48)))), ((int)(((byte)(192)))), ((int)(((byte)(240)))));
                return true;
            }
                
            else
                return false;
        }
```
### <code>chceckIP()</code>

<code>chceckIP</code> function is checking if has enough dots, if there are letters and after formating it checks if there are four octets and if value in them has no less then <code>0</code> and no more then <code>255</code>
```cs
        public bool chceckIP()
        {
            temporaryIp = ip;

            int dotsIP = 0;
            char lastChar = 'x';
            int octetChceck = 0;
            bool isLetter = false;

            foreach (var comp in temporaryIp)
            {
                if (char.IsLetter(comp))
                    isLetter = true;
                if (comp == '.' && lastChar >= 0 || lastChar <= 9)
                    dotsIP += 1;
                lastChar = comp;
            }
            //////////////////
            if (dotsIP == 3 && !isLetter)
            {
                temporaryIpp = ip.Split('.');
                for (int i = 0; i < 4; i++)
                    if (Convert.ToInt32(temporaryIpp[i]) >= 0 && Convert.ToInt32(temporaryIpp[i]) <= 255)
                        octetChceck += 1;
                if (octetChceck == 4)
                    return true;
                else
                    return false;
            }
            else
                return false;
        }
```

### <code>chceckMask()</code>

It does exactly the same thing as <code>[chceckIP()](https://github.com/SquirrelPL/IPA/wiki/Code-Overview#chceckip)</code> with one exception <code>chceckMask()</code> is detecting in what form mask was written,
in normal way <code>255.255.255.0</code> or in short way <code>/26</code> or <code>26</code> and if it is a short way function is creating "normal way"
based on the short one.

```cs
        public bool chceckMask()
        {
            bool isLetter = false;
            temporaryMaks = mask;
            string temporaryMask = "";
            string[] octets;

            if (mask.Length == 1 || mask.Length == 2 || mask.Length == 3)
            {
                foreach (var comp in temporaryMaks)
                {
                    if (comp == '/')
                        temporaryMaks = temporaryMaks.Remove(0,1);
                    isLetter = char.IsLetter(comp);
                }

                if (Convert.ToInt32(temporaryMaks) > 32 || Convert.ToInt32(temporaryMaks) < 1)
                    return false;
                for(int i = 0; i<Convert.ToInt32(temporaryMaks); i++)
                    temporaryMask += "1";
                for(int i = 0; i<32-Convert.ToInt32(temporaryMaks); i++)
                    temporaryMask += "0";

                temporaryMask = Regex.Replace(temporaryMask, ".{8}", "$0.");
                temporaryMask = temporaryMask.Remove(35,1);
                octets = temporaryMask.Split('.');
                for (int i = 0; i < 4; i++)
                    octets[i] = Convert.ToInt32(octets[i], 2).ToString();
                mask = octets[0] + "." + octets[1] + "." + octets[2] + "." + octets[3];
                temporaryMaks = mask;
            }
            int dotsMask = 0;
            char lastChar = 'x';
            int octetChceck = 0;
            isLetter = false;

            foreach (var comp in temporaryMaks)
            {
                if (char.IsLetter(comp))
                    isLetter = true;
                if (comp == '.' && lastChar >= 0 || lastChar <= 9)
                    dotsMask += 1;
                lastChar = comp;
            }
            //////////////////
            if (dotsMask == 3 && !isLetter)
            {
                lastChar = 'x';
                temporaryMakss = mask.Split('.');
                string binMask = Calc(temporaryMakss[0]) + Calc(temporaryMakss[1]) + Calc(temporaryMakss[2]) + Calc(temporaryMakss[3]);
                foreach(var comp in binMask)
                {
                    if (comp == '1' && lastChar == '0')
                        return false;
                    lastChar = comp;
                }
                return true;
            }
            else
                return false;
        }
```
### <code>chceckSubnet()</code>

last of three functions is <code>chceckSubnet()</code> it is a simple function, only what it does is checking if it has a letters
```cs
        public bool chceckSubnet()
        {
            temporarySubnet = subnet;

            foreach (var comp in temporarySubnet)
                if (char.IsLetter(comp))
                    return false;
            return true;
        }
```

## <code>Output</code>

<code>Output</code> is the biggest class in program, everything is calculated here.

we will start with <code>CreatePublicData</code>, although this is not the first function, but the first one that has a greater task, all the previous ones are data collection.

### <code>CreatePublicData</code>

This function is working like packing station. Here is where loop begin which lasts until it calculates all the networks creating a data packet for each one.

```cs
        public void CreatePublicData()
        {
            
            for (subnetState = 0; subnetState< Convert.ToInt32(subnet); subnetState++)
            {
                if (vlsm)
                {
                    mask = SetMask(Convert.ToInt32(vlsmList[subnetState]));
                    temporaryMask = mask.Split('.');
                }

                CreateNetAddress();
                
                network.Add(new Network(temporaryNetAddress,
                        temporaryBroadcastAddress,
                        temporaryFirstAddress,
                        temporaryLastAddress,
                        temporaryHosts,
                        temporaryClass,
                        temporaryMask, subnetState));

                if (firstTIme == true)
                {
                    firstTIme = false;
                    AssignData(0);
                }
            }
        }
```
To pack everything is function <code>AssignData()</code>
```cs
        public void AssignData(int dn)
        {
            WhichSubnet.Text = "Subnet: " + (displayNetwork + 1).ToString();
            NetAddress.Text = network[dn].netAddress1 + "." + network[dn].netAddress2 + "." + network[dn].netAddress3 + "." + network[dn].netAddress4;
            BroadcastAddressT.Text = network[dn].broadcastAddress1 + "." + network[dn].broadcastAddress2 + "." + network[dn].broadcastAddress3 + "." + network[dn].broadcastAddress4;
            FirstAddress.Text = network[dn].firstAddress1 + "." + network[dn].firstAddress2 + "." + network[dn].firstAddress3 + "." + network[dn].firstAddress4;
            LastAddress.Text = network[dn].lastAddress1 + "." + network[dn].lastAddress2 + "." + network[dn].lastAddress3 + "." + network[dn].lastAddress4;
            Hosts.Text = network[dn].hosts;
            Class.Text = network[dn].clas;
            if (!vlsm)
                SubnetMask.Text = mask + "/" + MaskTable(mask10Octets);
            else
            {
                string[] maskX = { network[dn].mask1, network[dn].mask2, network[dn].mask3, network[dn].mask4 };
                SubnetMask.Text = network[dn].mask1 + "." + network[dn].mask2 + "." + network[dn].mask3 + "." + network[dn].mask4 + "/" + MaskTable(maskX);
            }
        }
```

## <code>[Home](https://github.com/SquirrelPL/IPA/wiki)</code> <img src="https://www.shareicon.net/data/512x512/2016/05/08/761850_arrows_512x512.png" width="25" /> 