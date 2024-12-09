## Installation 

1. Install Package Control (should already be done)

1. Install [`@shopify/cli`](https://shopify.dev/docs/themes/tools/cli/install)

1. Install the LSP package

   1. Open the Command Palette (`CMD+Shift+P`)

   2. Type `Install`, select "Package Control: Install Package"

   3. Type `LSP`, select "LSP"

2. Configure the LSP plugin 

   1. Open the Command Palette (`CMD+Shift+P`)

   2. Type `LSP Settings`, select "Preferences: LSP Settings"

   3. In a terminal, figure out where the shopify CLI is located.
    
   ```sh
   $ which shopify
   ```

   3. Paste the following LSP client config into your LSP settings *and replace `$PATH_TO_SHOPIFY_CLI` by your the output of the previous command.*

   ```json
   {
     "clients": {
       "liquid": {
         "command": [
           "$PATH_TO_SHOPIFY_CLI",
           "theme",
           "language-server",
         ],
         "enabled": true,
         "selector": "text.plain",
       }
     }
   }
   ```

   4. Save the file.

4. Restart Sublime

5. ...

6. Profit! :fire: