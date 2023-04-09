<br>


### What is Fountain? 

<br>

> Fountain is a simple markup syntax for writing, editing and sharing screenplays in plain, human-readable text. 
<br><br><br>


### Who made Fountain? 


<br>

> Fountain comes from several sources. John August and Nima Yousefi developed Scrippets, which used simple markup to embed screenplay-formatted material in websites. Stu Maschwitz drafted a more extensive spec known as Screenplay Markdown or SPMD, designed for full-length screenplays.

<br>

> Stu and John discovered that they were simultaneously working on similar text-based screenplay formats, and merged them into what you see here. Other contributors to the spec include Martin Vilcans, Brett Terpstra, Jonathan Poritsky, Kent Tessman, and Clinton Torres.

<br>

`https://fountain.io/`

<br><br>




## Basic syntax
<br>

- Scene headings start with the usual variations of INT, EXT or by forcing a unique heading with a full stop e.g. <br>
 `.ROBOT VACUUM POV` 
- Character names are written in FULL CAPS and dialogue directly under them e.g. <br><br>

<p align="center">

`MARK`
<br>
`Get on with it, already!`

</p>

<br>

- Parentheticals are simply in `(parenthesis)`.
- and transitions end with a `TO:` but you can also make a line a transition with the `>` symbol.
- Finally, you can combine various emphasis e.g. `_underline_`, `*italics*` and `**bold**`.
- For the complete Fountain syntax, see: https://fountain.io/syntax
- Part of the Fountain concept is that there are **no real prerequisites** - you can write anywhere that supports plain text, without the need for proprietary file formats or software. For a list of applications that support turning Fountain to other formats, e.g. the open source Beat, see: [the Fountain site](https://fountain.io/apps)
<br><br><br>







<br><br>
## Three practical examples

<br>

Click on the below Gif to see the examples in action

<br>

![image](https://github.com/dtolonen/technical_writing_portfolio/blob/main/fountain_example.gif)





<br>

### 1. How to create notes
<br>

Create a note by surrounding text with `[[double brackets]]`. Notes can stand on their own, in between lines, or in the middle of a single line. Carriage returns work, but two spaces must be placed on an empty line to connect the surrounding lines into one note. To hide comments, use the `/*Boneyard syntax*/`.

<br>

Example: This is a line of dialogue with `[[Oh, wait, maybe this is kind of shallow?]]` a subtle message. 

<br><br>

### 2. How to write dual dialogue  
<br>
Write dual dialogue by inserting a caret ` ^ ` directly after the second character element.
<br><br>
Example: 
<br><br>

`LEIA` <br>
`I love you!`
<br><br>

`HAN ^`<br>
`I know.`



<br><br>

### 3. How to create sections and synopses
<br>
Following the markdown convention of using a hash/pound symbol (#), sections allow you to structure your story into manageable, nested units of story e.g. sequences or acts. By default, they do not print with the script. Use one # symbol for larger units of story, and add more # symbols for smaller units. 
<br><br>

Synopses use the equals symbol (=) and are non-printing elements that allow you to describe the unit e.g. a scene and can be used anywhere in your screenplay. 

<br>

Example: 

<br>

`# ACT III`
<br><br>
`INT. MONGOOSE FARM - DAY`
<br><br>
`= Derek's mongoose farm, stands tall and pround in the middle of Downtown Atlanta, and attracts a strange following of Mongolian tourists.`

`A brisk wind, reminiscent of the Finnish winters in his youth, sweeps over Derek as he stares at his flat bicycle tyre. If only he had some carrots.`


<br><br>



## Oxygen XML Author DITA version
- [PDF export version](https://github.com/dtolonen/technical_writing_portfolio/blob/main/fountain.pdf)
- [Zipped Oxygen XML Author project folder](https://github.com/dtolonen/technical_writing_portfolio/blob/main/fountain.zip)



<br><br>