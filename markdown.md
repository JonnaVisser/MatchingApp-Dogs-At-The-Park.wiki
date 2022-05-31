# Writing Markdown
Markdown is a lightweight markup language that you can use to add formatting elements to paintext text documents. Markdown is now one of the world's most popular markup languages. In this document I will put some basics that I can use to write a good markdown document. 

## Paragraphs
to make paragraphs in Markdown you need to put one empty line between your text blocks. 

## Text Decoration
### Italic
Put the text you want to have italic between * or _ . So it's like *this is italic*.
### Bold
If you put ** or __ the text will be bold. so **this text is bold**.
### Strikethrough text
To get a stripe through your tex you have to put ~~.
So ~~this text is strikethrough text~~ 

## Headings
To make headings in markdown you have to use the #. So you can start with heading 1 that is one #, for heading two you put two ##, for heading three it is of course three ###. This can go on and on.

## Images
If you use web images you can put them in markdown like this ![text image](link image). If you want to see a title when you hover the picture, you need to put the title with the link image. So like this: ![text image](link image “here the title”). 
for local images it is "<img src="">".

## Lists
### Unordered list
To make an unordered list you can put * or – or + before your list. Like this:
* text
* text
* text

### Ordered list
To make an ordered list you can put just a 1. It will automatically make an ordered list.
1. text
1. text
1. text

## Line Breaks, Horizontal rules and Blockquotes
### Line Breaks
To get a line break you can of course let one line empty like I described earlier when you make a paragraph. The other way to get a line break is to put <br> behind the sentence.
### Horizontal Rules
To get a horizontal rule you can put --- or === between the paragraphs. It is necessary to put an empty line between it. so it's like:

This is the first paragraph.

---

This is the second paragraph.
### Blockquotes
With the > before a sentence you make a block quote.

## Code Blocks
to make a code block the best way to do that is put ``` after that put the language of your code and then your code and end up with again ```.  so it’s like:

```php
$age = 27;
$name = “Jonna”;
Echo strtoupper($name);
```
To put inline code in your markdown you can just put the code between one `.

## Syntax Highlighting
If you made changes in you code you can put your process also in markdown. And tell what you did change. Its like:
```diff
Var x = 100;
-  Var y = 200;
+  var y = 300;
```

#### Resources
* wesbos. (2016, March 4). Mastering markdown - series trailer. YouTube. Retrieved May 2022, from https://www.youtube.com/watch?v=Je5w18nn-e8&amp;list=PLu8EoSxDXHP7v7K5nZSMo9XWidbJ_Bns3&amp;index=1&amp;ab_channel=WesBos 
