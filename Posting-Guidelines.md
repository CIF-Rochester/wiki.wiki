Before posting on this Wiki, here are some general guidelines that should be followed to ensure quality documentation.

* Be verbose
    * Document all the steps you've taken
    * Write down commands in an easily readable and copyable manner (use proper code formatting)
* Keep documentation up to date
    * If you're working on something, keep the Wiki open and write down what you're doing as you do it
* If you link to an external resource, make sure you take measures to ensure that the information is not lost if the external site goes down (e.g. copy the relevant content to the Wiki, verify that the Internet Archive has a copy of the external page, etc.)
    * Also, make sure readers know exactly what portions of the external page you followed
* If you mention a CIF member in your documentation, be sure to include their class year and other relevant information (any board positions they may have held, etc.) so members who haven't met them can figure out who they were and contact them if necessary.

## What to Post

What belongs on the wiki? Any information about CIF or our technology that could be interesting or useful as a resource later. The more information the better, with a handful of exceptions. Full public facing IP addresses are not to be posted on here. When writing an IP address, replace the first 6 digits with `#` signs. An example would be `###.###.167.68`. Passwords & login credentials also belong elsewhere, but that should be pretty obvious. The short answer is anything not sensitive should be recorded here.

In the `code` section of this repository, important files that need to be referenced can be stored. 

## Formatting & Markdown Quick Start Guide

All the wiki pages on here are written in Github Markdown. If you already know Markdown, you should be all set. Editing is most easily done on Github itself. If you have the correct permissions, there will be a green `New Page` button at the top right of the wiki. Don't forget about the `Preview` tab to catch any bad Markdown before you save & submit.

Please make your markdown files look nice, and do your best to be consistent with other files. 

### Headers

We use h2 (`##`) as our top level headers, and increment by one for each layer down the sub headers are. Put line breaks before and after your headers. An example is `#### This code` will produce:

#### This code.

### Paragraphs

To make a new paragraph, use two line breaks in succession.

### Bulleted Lists

To make a bulleted list, use a * followed by 1 space for each line. To nest layers of bullets, add 4 spaces in front. Example:
```
* This
    * makes
    * a
    * bulleted
        * list.
```
Which turns into:
* This
    * makes
    * a
    * bulleted
        * list.

### Code Blocks

To make an inline code block `like this` surround the letters with a ` (the other character on the ~ key). The inline code blocks are useful for short pieces of important information like IP addresses and what button to press. For a multi-line code block like I used for the list example, put three \``` on a blank line, your code, then another \``` on its own line. To escape an unwanted code block, put a \ in front.

### Tables

A table can be created by:
```
Header | Row
--- | ---
Data | More Data
Data 2 | More Data 2
```
which then turns into:
Header | Row
--- | ---
Data | More Data
Data 2 | More Data 2

### Links

Whenever you reference something in the lab by name, provide a link. There are two types of link: local links within the wiki, and external links. Local links are in the form `[[Page Name]]` where the page name is the last part of the wiki URL. Spaces & - can be interchanged if needed. An external link is in the form `[Text to be displayed](Full URL path)`. These are useful for external sites or places you want the text to be different from the local page name.