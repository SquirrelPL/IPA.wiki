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


## <code>[Home](https://github.com/SquirrelPL/IPA/wiki)</code> <img src="https://www.shareicon.net/data/512x512/2016/05/08/761850_arrows_512x512.png" width="25" /> 