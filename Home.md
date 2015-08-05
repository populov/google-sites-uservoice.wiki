[Читать это по-русски (Read this in Russian)](Как-использовать)

## Introduction

There is an excelent service [Uservoice](http://uservoice.com), providing user support features, integratable into your site. But it doesn't provide an out-of-the-box integration solution for Google Sites. And here is the simple solution for this integration.

## Limitations

Because of Google Sites protection against [XSS](https://en.wikipedia.org/wiki/Cross-site_scripting) it's not possible to embed that beautifull Uservoice tab at the side of page, or link that allows to pop-up a feedback form over your page content. The only you can do - integrate a "Classic widget" into a page on your site. You can read [why](Why-Only-Classic) if you whant to sneak into details.

# Google Sites + Uservoice: How to

There are two methods, both are simple, both utilize Google Sites gadgets.
Choose whatever you like.
## [Method 1: Customized gadget](Method-1-Customized-Gadget)

### Pros ###
  * Less time for initial configuration

### Cons ###
  * Requires you to be able to edit a simpe XML file by your own, and host it somewhere (for example, at your Google Sites).
  * Each time you need to change the widget parameters you have to edit the XML manually and update in on the hosting site.

## [Method 2: Generic gadget with parameters](Method-2-Generic-Gadget)

### Pros ###
  * Doesn't require you to edit any files manually
  * Widget parameters can be adjusted at any time through widget parameters

### Cons ###
  * If Uservoice API will change, it can break until someone will fix it.

## Samples #
You can see a sample of a feedback form on a real site (not for testing) http://en.haunted-soft.com/feedback

## Also ##
### Comments by Disqus ##
[Learn here](https://github.com/populov/google-sites-disqus/) how to integrate Disqus comments into your Google Site or Google Code page.