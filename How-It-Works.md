# <code>How it works:</code>
IPA is an a application made with .NET WF framework which allows in easy way to create GUI  

## <code>Here is where everything starts</code>

The framework itself is largely responsible for rendering as seen in <code>Application.EnableVisualStyles();</code> and <code>Application.SetCompatibleTextRenderingDefault(false);</code>
```cs
    static class Program
    {
        /// <summary>
        /// The main entry point for the application.
        /// </summary>
        [STAThread]
        static void Main()
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);
            Application.Run(new IPA());
        }
    }
```
* <code>STAThread</code> Attribute is essentially a requirement for the Windows message pump to communicate with COM components. Although core Windows Forms does not use COM, many components of the OS such as system dialogs do use this technology.
* <code>Application.EnableVisualStyles();</code> Enables visual styles for the application.
* <code>Application.SetCompatibleTextRenderingDefault(false);</code> Sets the application-wide default for the UseCompatibleTextRendering property defined in some controls.
* <code>Application.Run(new IPA());</code> Here is entry point to functionality of app

## <b><code>Form1</code></b>

```cs
        public IPA()
        {
            InitializeComponent();
        }
```

After <code>Application.Run(new IPA());</code> program goes to Main IPA class ("IPA") and perform <code>InitializeComponent();</code> function it goes to
partial class of "IPA" where mostly code is generated based on GUI editor included in WF framework, this class is responsible for arrangment and look of GUI objects displayed.

### <code>Part of partial class code</code>
```cs
        private void InitializeComponent()
        {
            System.ComponentModel.ComponentResourceManager resources = new System.ComponentModel.ComponentResourceManager(typeof(IPA));
            this.IP = new System.Windows.Forms.TextBox();
            this.IPFooter = new System.Windows.Forms.Label();
            this.MaskFooter = new System.Windows.Forms.Label();
            this.Mask = new System.Windows.Forms.TextBox();
            this.SubnetsFooter = new System.Windows.Forms.Label();
            this.Subnets = new System.Windows.Forms.TextBox();
            this.Pass = new System.Windows.Forms.Button();
            this.VLSMCheckBox = new System.Windows.Forms.CheckBox();
            this.SuspendLayout();
            // 
            // IP
            // 
            this.IP.Anchor = ((System.Windows.Forms.AnchorStyles)((((System.Windows.Forms.AnchorStyles.Top | System.Windows.Forms.AnchorStyles.Bottom) 
            | System.Windows.Forms.AnchorStyles.Left) 
            | System.Windows.Forms.AnchorStyles.Right)));
            this.IP.BackColor = System.Drawing.Color.FromArgb(((int)(((byte)(43)))), ((int)(((byte)(41)))), ((int)(((byte)(41)))));
            this.IP.BorderStyle = System.Windows.Forms.BorderStyle.None;
            this.IP.Font = new System.Drawing.Font("Microsoft Sans Serif", 20F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte) 
            (238)));
            this.IP.ForeColor = System.Drawing.Color.White;
            this.IP.Location = new System.Drawing.Point(127, 61);
            this.IP.Margin = new System.Windows.Forms.Padding(3, 50, 3, 3);
            this.IP.MaxLength = 15;
            this.IP.MinimumSize = new System.Drawing.Size(200, 20);
            this.IP.Name = "IP";
            this.IP.Size = new System.Drawing.Size(249, 38);
            this.IP.TabIndex = 0;
            this.IP.Text = "192.168.1.0";
            this.IP.TextAlign = System.Windows.Forms.HorizontalAlignment.Center;
        }
```
Everything under<br/>
```cs
///
/// IPA
///
```
these are the settings for the text box where you can enter the ip address seen in <b><code>[Guide](https://github.com/SquirrelPL/IPA/wiki/Guide)</code></b>

The rest are described in the <b><code>[Code Overview](https://github.com/SquirrelPL/IPA/wiki/Code-Overview)</code></b>


## <code>[Home](https://github.com/SquirrelPL/IPA/wiki)</code> <img src="https://www.shareicon.net/data/512x512/2016/05/08/761850_arrows_512x512.png" width="25" /> 