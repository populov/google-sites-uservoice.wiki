# Embed method 2: Generic gadget with parameters

Here are many steps, but all of them are very simple (I'd even say elementary).

1. Go to Uservoice admin console and generate script for embedding Uservoice widget into your page: **Settings -> Channels -> Embed Uservoice on your website -> Embed the Classic Widget directly on your page**
1. You can omit changing of widget parameters and go directly to the generated script section. You should find the URL of your personal script, it looks like this: **//widget.uservoice.com/pJSyCeGizQrpajcmlQ8ug.js** (this is the script of [Demo page](http://demo.uservoice.com)). The name of JS file is your personal ID, copy it. In this sample this is the string **pJSyCeGizQrpajcmlQ8ug**
1. Copy this URL: https://github.com/populov/google-sites-uservoice/raw/master/uservoice-gadget-generic.xml (or download this file, host it somewhere by your own, and copy it's URL).
1. Open for editing the page on your Google Site, where you want to insert Uservoice feedback form.
1. Choose from menu in upper-left corner **Insert -> More gadgets...**
1. In the opened dialog select **Add gadget by URL** and paste the URL above.
1. Paste your personal ID and adjust the parameters of the gadget as you need.
1. Press OK to finish inserting gadget (you can preview it before) and save the page.
1. Use it, be happy and make you users happy too!

## Now, if you need to update widget settings or appearance
You can change the appearance and behavior of this gadget simply by changing gadget parameters right on your Google Sites page.

[Read Method 1: Customized gadget](Method-1-Customized-Gadget)

[Back to Introduction](Home)