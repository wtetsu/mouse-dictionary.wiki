# Keyboard shortcut

Open: `chrome://extensions/shortcuts`

You can set customizable shortcut keys. If you are a right-handed mouse user, you can create left-handed shortcut keys. (e.g. ALT+Z)

<kbd><img src="https://github.com/wtetsu/mouse-dictionary/blob/images/wiki/02-shortcut.png" width="600"></kbd>


# Maneuver the window

## Lock the display
If you select some text, the display in the Mouse Dictionary window is locked. Double-click the window so that you can drag and select text in the window.

This behavior is useful for:
- looking up words in the Mouse Dictionary window
- copying the text in the Mouse Dictionary window

<kbd><img src="https://github.com/wtetsu/mouse-dictionary/blob/images/wiki/02-lock.gif" width="600"></kbd>

## Jump to corners of the browser
Double-click the edges of the window.

<kbd><img src="https://github.com/wtetsu/mouse-dictionary/blob/images/wiki/02-jump.gif" width="600"></kbd>

# Read PDF files
You can use Mouse Dictionary even in PDF documents, with little effort!

There are several ways.

- PDF.js demo site
- Dropbox
- Google document

## PDF.js demo site
Open the PDF.js demo site.
https://mozilla.github.io/pdf.js/web/viewer.html

Upload a PDF file and open it.

## Dropbox
Upload a PDF file and open it via the Dropbox web interface.

## Google document
Upload a PDF file to the site, and open as a Google document.

# Customization(basics)
From the options screen, you can easily customize basic settings.
- Initial window position/size
- Turn on/off the scroll bar
- Change font size/color
- Change background colors
- And so on...

# Customization(advanced)
You can even customize the display of the dictionary as you like. For example, it's fairly easy to make lookup words clickable and have it search for images on Google.

Searching for images, synonyms, and collocations would really accelerate your language learning dramatically.

<kbd><img src="https://github.com/wtetsu/mouse-dictionary/blob/images/wiki/02-customize-display.gif" width="600"></kbd>

## How to customize the display

Open "advanced settings" in the options screen, and change "Description" in "HTML templates" section.

<kbd><img src="https://github.com/wtetsu/mouse-dictionary/blob/images/wiki/02-description.png" width="600"></kbd>

In order to write templates, some knowledge of HTML is needed. So I offer some useful examples here, which you can use them just by copy-paste.

## Example 1: Click headwords and open Google image search

```
<div style="all:initial;cursor:inherit;font-family:'hiragino kaku gothic pro', meiryo, sans-serif;">
  {{#words}}
    {{^isShort}}
      <span style="font-size:{{headFontSize}};font-weight:bold;color:{{headFontColor}}">
        <a href="https://www.google.com/search?tbm=isch&q={{head}}" target="_blank" style="text-decoration:none;">{{head}}</a>
      </span>
      <br/>
      <span style="font-size:{{descFontSize}};color:{{descFontColor}};">
        {{{desc}}}
      </span>
    {{/isShort}}
    {{#isShort}}
      <span style="font-size:{{headFontSize}};font-weight:bold;color:{{headFontColor}}">
        <a href="https://www.google.com/search?tbm=isch&q={{head}}" target="_blank" style="text-decoration:none;">{{head}}</a>
      </span>
      <span style="color:#505050;font-size:x-small;">{{shortDesc}}</span>
    {{/isShort}}
    {{^isLast}}
      <br/><hr style="border:0;border-top:1px solid #E0E0E0;margin:0;height:1px;" />
    {{/isLast}}
  {{/words}}
</div>
```


## Example 2: Search images, synonyms, collocations

```
<div style="all:initial;cursor:inherit;font-family:'hiragino kaku gothic pro', meiryo, sans-serif;">
  {{#words}}
    {{^isShort}}
      <span style="font-size:{{headFontSize}};font-weight:bold;">
        <a href="https://www.google.com/search?tbm=isch&q={{head}}" target="_blank" style="text-decoration:none;color:{{headFontColor}}">{{head}}</a>
        <a href="http://www.freecollocation.com/search?word={{head}}" target="_blank" style="text-decoration:none;">🍪</a>
        <a href="https://www.thesaurus.com/browse/{{head}}" target="_blank" style="text-decoration:none;">🍩</a>
        <a href="https://skell.sketchengine.co.uk/run.cgi/wordsketch?lpos=&query={{head}}" target="_blank" style="text-decoration:none;">🍮</a>
      </span>
      <br/>
      <span style="font-size:{{descFontSize}};color:{{descFontColor}};">
        {{{desc}}}
      </span>
    {{/isShort}}
    {{#isShort}}
      <span style="font-size:{{headFontSize}};font-weight:bold;">
        <a href="https://www.google.com/search?tbm=isch&q={{head}}" target="_blank" style="text-decoration:none;color:{{headFontColor}};">{{head}}</a>
        <a href="http://www.freecollocation.com/search?word={{head}}" target="_blank" style="text-decoration:none;">🍪</a>
        <a href="https://www.thesaurus.com/browse/{{head}}" target="_blank" style="text-decoration:none;">🍩</a>
        <a href="https://skell.sketchengine.co.uk/run.cgi/wordsketch?lpos=&query={{head}}" target="_blank" style="text-decoration:none;">🍮</a>
      </span>
      <span style="color:#505050;font-size:x-small;">{{shortDesc}}</span>
    {{/isShort}}
    {{^isLast}}
      <br/><hr style="border:0;border-top:1px solid #E0E0E0;margin:0;height:1px;" />
    {{/isLast}}
  {{/words}}
</div>
```



