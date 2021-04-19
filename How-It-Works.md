## <code>How it works:</code>
IPA is an a application made with .NET WF framework which allows in easy way to create GUI  

### <code>Here is where everything starts</code>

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

## <code>[Home](https://github.com/SquirrelPL/IPA/wiki)</code> <img src="https://www.shareicon.net/data/512x512/2016/05/08/761850_arrows_512x512.png" width="25" /> 