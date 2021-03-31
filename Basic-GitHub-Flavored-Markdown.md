# Headings

#### Precede text with 1-6 `#`'s to create headings:
```markdown
# Largest heading
## Second largest heading
###### Smallest heading
```
# Largest heading
## Second largest heading
###### Smallest heading

<br>

***

# Styling Text

| Style        | Syntax         | Input         | Output         |
| :------------ | :----------- | :----------- | :----------- |
| Bold | `** **` or `__ __` | `**Bold text**` | **Bold text** |
| Italic   | `* *` or `_ _` | `*Italicized text*` | *Italicized text* |
| Underline   | `<u> </u>` | `<u>Underlined text</u>` | <u>Underlined text</u> |
| Strikethrough   | `~ ~` | `~Strikethrough text~` | ~Strikethrough text~ |
| Bold and nested italic   | `** **` and `_ _` | `**Bold and _nested italic_ text**` | **Bold and _nested italic_ text** |
| All bold and italic   | `*** ***` | `***All bold and italic text***` | ***All bold and italic text*** |

<br>

***

# Quoting Text

#### Quote text with a `>`:
~~~markdown
> A program is never less than 90% complete and never more than 95% complete.
~~~
> A program is never less than 90% complete and never more than 95% complete.

<br>

***

# Quoting Code

#### Quote code inline with single backticks:
```markdown
A program is never less than `90%` complete and never more than `95%` complete.
```
A program is never less than `90%` complete and never more than `95%` complete.

<br>

#### Quote blocks of code with triple backticks:

~~~
```
public static void main(String[] args){
    // code goes here
}
```
~~~
```
public static void main(String[] args){
    // code goes here
}
```
<br>

#### Quote blocks of code with triple backticks and the language for syntax highlighting:

~~~
```java
public static void main(String[] args){
    // code goes here
}
```
~~~
```java
public static void main(String[] args){
    // code goes here
}
```
_See the list of code block supported languages [here](https://github.com/github/linguist/blob/master/lib/linguist/languages.yml)._  

<br>

***

# Lists

#### Create bulleted lists by preceding lines of text with `-` or `*`:
```markdown
- first list item
- second list item
- third list item
```
- first list item
- second list item
- third list item
<br>

#### Create numbered lists by preceding lines of text with a number with a `.`:
```markdown
1. first list item
1. second list item
1. third list item
```
1. first list item
1. second list item
1. third list item
<br>

#### Create nested lists by indenting list items below another item:
```markdown
1. first list item
   1. first nested item
   1. second nested item
      1. first nested-nested item
1. second list item
```
1. first list item
   1. first nested item
   1. second nested item
      1. first nested-nested item
1. second list item
<br>

#### To create a task list, preface list items with a regular space character followed by `[ ]`. To mark a task as complete, use `[x]`:
```markdown
- [ ] first task item
- [ ] second task item
- [X] third task item
```
- [ ] first task item
- [ ] second task item
- [X] third task item
<br>

***

# Misc

#### Append lines of text with two spaces or two returns to force a new line:
```
This is a line of text with no spaces after it.
This is another line of text.
```
This is a line of text with no spaces after it.

This is another line of text.  

<br>

```
This is a line of text with two spaces after it.  
This is another line of text.
```
This is a line of text with two spaces after it.  
This is another line of text.

<br>

#### Embed html:
You can embed (some) html tags in GitHub Flavored Markdown; `<br>` tags have proven valuable for formatting.

_See this [article](https://daringfireball.net/projects/markdown/syntax#html) for more information on which tags are allowed._

<br>

#### Insert line breaks with `***`:
```markdown
***
```

***