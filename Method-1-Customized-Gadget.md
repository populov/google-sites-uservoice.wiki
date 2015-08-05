# Embed Method 1: Customized Gadget

Here are many steps, but all of them are very simple (I'd even say elementary).

1. Download or copy the code of the [template of customizable gadget XML](https://github.com/populov/google-sites-uservoice/raw/master/uservoice-gadget-custom.xml).
1. Go to Uservoice admin console to generate the script code for classic widget: **Settings -> Channels -> Embed Uservoice on your website -> Embed the Classic Widget directly on your page**.
1. Adjust the widget settings as you need.
1. Copy the generated script code
1. Open the XML file, downloaded at step 1 and replace the text inside the CDATA section (find and replace 3 lines, starting with "REPLACE THIS TEXT WITH YOUR SCRIPT..." ). You will get something like this: [uservoice-gadget-custom-demo.xml](https://github.com/populov/google-sites-uservoice/raw/master/uservoice-gadget-custom-demo.xml)
1. Save this file and upload it to your own hosting. For example, I preffer to attach this file to a "feedback" Google Site page, where my feedback Widget will be located.
1. Copy a link to uploaded file.
1. Open for editing a Google Sites page, where you want to embed the Uservoice feedback form.
1. Choose from menu in upper-left corner **Insert -> More gadgets...**
1. In the opend dialog select **Add gadget by URL**
1. Paste the URL of the XML file, that you uploaded to your hosting.
1. If you customized widget size when generating script at Uservoice admin console, adjust gadget size here, so that gadget size to be not less, than widget size (by default both are 550px height and 100% width).
1. Press OK to finish inserting gadget (you can preview it before) and save the page.
1. Use it, be happy and make your users happy too! :)

## Now, if you need to update widget settings or appearance
Just replace hosted gadget XML with the new one.

For example, if you attached gadget XML to your Google Sites page, do this: 

1. Go to Uservoice console, regenerate integration script and save it in a new gadget XML file as described above.
1. Go to Google Site management, find Attachments section (where all attachments from all pages are visisble)
1. Select an old gagget file and choose **Replace**
1. Select new gadget XML and upload it. **TIP**: even if the new file name is different, it will just replace the old uploaded file without changing it's name.
1. Now new settings should apply to a widget on your feedback page.

[Read Method 2: Generic gadget with parameters](Method-2-Generic-Gadget)

[Back to Introduction](Home)
