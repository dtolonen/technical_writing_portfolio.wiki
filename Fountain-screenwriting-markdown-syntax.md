<br><br>

## Fountain for Screenwriters 
> Fountain is a simple markup syntax for writing, editing and sharing screenplays in plain, human-readable text. 
<br><br><br>
### Who made Fountain? 
<br>
Fountain comes from several sources. [John August](http://johnaugust.com/about) and [Nima Yousefi](http://nimayousefi.com/about/) developed [Scrippets](http://fountain.io/scrippets), which used simple markup to embed screenplay-formatted material in websites. [Stu Maschwitz](http://prolost.com/about/) drafted a more extensive spec known as Screenplay Markdown or SPMD, designed for full-length screenplays.
<br><br>
Stu and John discovered that they were simultaneously working on similar text-based screenplay formats, and merged them into what you see here. Other contributors to the spec include [Martin Vilcans](http://www.librador.com/about/), [Brett Terpstra](http://brettterpstra.com/about/), [Jonathan Poritsky](http://www.candlerblog.com/), [Kent Tessman](http://www.kenttessman.com/), and [Clinton Torres](http://www.clinttorres.com/).

<br><br>

<i>(https://fountain.io)</i>
<br><br>

### Basic syntax
<br><br>

- Scene headings start with the usual variations of INT, EXT or by forcing a unique heading with a full stop e.g. <br>
 `.ROBOT VACUUM POV` 
- Character names are written in FULL CAPS and dialogue directly under them e.g. <br><br>

´MARK`

`Get on with it, already!`
<br><br>
- Parentheticals are simply in `(parenthesis)`.
- and transitions end with a `TO:` but you can also make a line a transition with the `>` symbol.
- Finally, you can combine various emphasis e.g. `_underline_`, `*italics*` and `**bold**`.

For more on Fountain syntax, see: https://fountain.io/syntax

***


<br><br>

### 1. How to create notes
<br>

Create a note by surrounding text with `[[double brackets]]`. Notes can stand on their own, in between lines, or in the middle of a single line. Carriage returns work, but two spaces must be placed on an empty line to connect the surrounding lines into one note. To hide comments, use the `/*Boneyard syntax*/`.

<br>

Example: This is a line of dialogue with `[[Oh, wait, maybe this kind of shallow?]]` a subtle message. 

<br><br>

### 2. How to write dual dialogue  
<br>
Write dual dialogue by inserting a caret ` ^ ` directly after the second character element.

Example: 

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
<br><br>

Example: <br>
`ACT III`
<br><br>
`INT. MONGOOSE FARM - DAY`
<br><br>
`= Derek's mongoose farm, stands tall and pround in the middle of Downtown Atlanta, and attracts a strange following of Mongolian tourists.`

`A brisk wind, reminiscent of the Finnish winters in his youth, sweeps over Derek as he stares at his flat bicycle tyre. If only he had some carrots.`


<br><br>
