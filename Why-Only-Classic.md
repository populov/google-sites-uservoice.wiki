# Uservoice for Google Sites - why only classic widget?

Uservoice pop-up form features require embedding of Uservice script directly into your page. Because of [XSS](https://en.wikipedia.org/wiki/Cross-site_scripting) protection, Google Sites doesn't allow you to integrate sript directly into your page. You can run your (or, in this case, Uservoice) script only inside a gadget, that runs inside IFRAME, and can not interact with the main page [DOM](http://ru.wikipedia.org/wiki/Document_Object_Model) or with other gadgets on the same page. So, actually, you can embed a script, that shows Uservoice tab or uservoice link to show a feedback form, but:

1. Tab or link will be shown inside an IFRAME, not on top page
1. IFRAME must be large enough to display the whole feedback form, as it will be shown in the same IFRAME.
1. Place for showing feedback form will be reserved, and you cannot show there anything except that form.
1. When the pop-up form will be shown, it will not block the entire page as usually when showing Uservoice lightbox, it will block only the content of the IFRAME, where it is hosted.

At the end of all, there is a simple disheartening summary: **you can show the Uservoice tab or link to show feedback form, but it will look ugly, not as usually expected**.

[Back to Introduction](Home)

[Embed Method 1: Customized gadget](Method-1-Customized-Gadget)

[Embed Method 2: Generic gadget with parameters](Method-2-Generic-Gadget)