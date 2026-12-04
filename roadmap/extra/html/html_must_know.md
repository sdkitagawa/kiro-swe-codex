## HTML Must Know

**Translations**

- [EN-US](./html_must_know.md)
- [PT-BR](./pt_br/principais_conceitos_de_html.md)
## Navigation


## Navigation

<details>
<summary><b>Menu</b></summary>
<ul>
    <li><a href="#must-know-html-tags">Must Know HTML Tags</a></li>
    <ul>
        <li><a href="#comment">Comments</a></li>
        <li><a href="#doctype-html">DOCTYPE HTML</a></li>
        <li><a href="#head">Head</a></li>
        <li><a href="#meta-charset">Meta Charset</a></li>
        <li><a href="#meta-viewport">Meta Viewport</a></li>
        <li><a href="#most-basic-html-structure">Most Basic HTML Structure</a></li>
        <li><a href="#body">Body</a></li>
    </ul>
    <li><a href="#text-formatting">Text Formatting</a></li>
    <ul>
        <li><a href="#bold">Bold</a></li>
        <li><a href="#strong">Strong</a></li>
        <li><a href="#italic">Italic</a></li>
        <li><a href="#emphasized-italic">Emphasized Italic</a></li>
        <li><a href="#underscored">Underscored</a></li>
        <li><a href="#marked">Marked</a></li>
        <li><a href="#deleted">Deleted</a></li>
        <li><a href="#inserted">Inserted</a></li>
        <li><a href="#sub">Subscript</a></li>
        <li><a href="#sup">Superscript</a></li>
    </ul>
    <li><a href="#multimedia">Multimedia</a></li>
    <ul>
        <li><a href="#image">Image</a></li>
        <ul>
            <li><a href="#img">IMG</a></li>
            <li><a href="#img-alt">IMG Alt</a></li>
            <li><a href="#img-title">IMG Title</a></li>
            <li><a href="#img-width-height">IMG Width & Height</a></li>
            <li><a href="#img-loading-lazy">IMG Loading Lazy</a></li>
        </ul>
        <li><a href="#video">Video</a></li>
        <ul>
            <li><a href="#video-controls">Video Controls</a></li>
            <li><a href="#video-width-height">Video Width & Height</a></li>
            <li><a href="#video-loop">Video Loop</a></li>
            <li><a href="#video-muted">Video Muted</a></li>
            <li><a href="#video-autoplay">Video Autoplay</a></li>
            <li><a href="#video-poster">Video Poster</a></li>
        </ul>
        <li><a href="#audio">Audio</a></li>
        <ul>
            <li><a href="#audio-controls">Audio Controls</a></li>
            <li><a href="#audio-loop">Audio Loop</a></li>
            <li><a href="#audio-muted">Audio Muted</a></li>
            <li><a href="#audio-autoplay">Audio Autoplay</a></li>
        </ul>
    </ul>
    <li><a href="#lists">Lists</a></li>
    <ul>
        <li><a href="#ol">Ordered List</a></li>
        <li><a href="#ul">Unordered List</a></li>
        <li><a href="#ordered-list-attributes">Ordered List Attributes</a></li>
        <li><a href="#ol-type">OL Type</a></li>
        <li><a href="#ol-start">OL Start</a></li>
    </ul>
    <li><a href="#details-and-summary">Details and Summary</a></li>
    <ul>
        <li><a href="#details">Details</a></li>
        <li><a href="#table">Table</a></li>
        <li><a href="#caption">Caption</a></li>
        <li><a href="#tr">Table Row</a></li>
        <li><a href="#th">Table Header</a></li>
        <li><a href="#td">Table Data</a></li>
    </ul>
    <li><a href="#input">Input</a></li>
    <ul>
        <li><a href="#input-type">Input Type</a></li>
        <li><a href="#input-type-text">Text</a></li>
        <li><a href="#input-type-email">Email</a></li>
        <li><a href="#input-type-tel">Telephone</a></li>
        <li><a href="#input-type-password">Password</a></li>
        <li><a href="#input-type-radio">Radio</a></li>
        <li><a href="#input-type-checkbox">Checkbox</a></li>
        <li><a href="#input-type-number">Number</a></li>
        <li><a href="#input-type-datetime-local">Datetime Local</a></li>
        <li><a href="#input-type-date">Date</a></li>
        <li><a href="#input-type-submit">Submit</a></li>
    </ul>
    <li><a href="#input-placeholder">Input Placeholder</a></li>
    <li><a href="#input-names">Input Names</a></li>
    <li><a href="#label">Label</a></li>
    <li><a href="#linking-labels-with-inputs-using-ids">Linking Labels with Inputs Using IDs</a></li>
    <li><a href="#input-values">Input Values</a></li>
    <li><a href="#input-required">Input Required</a></li>
    <li><a href="#input-checked">Input Checked</a></li>
    <li><a href="#select--options">Select & Options</a></li>
    <ul>
        <li><a href="#select">Select</a></li>
        <li><a href="#option">Option</a></li>
        <li><a href="#option-selected">Option Selected</a></li>
        <li><a href="#option-disabled">Option Disabled</a></li>
        <li><a href="#option-value">Option Value</a></li>
    </ul>
    <li><a href="#form">Form</a></li>
    <ul>
        <li><a href="#form-action-attribute">Form Action Attribute</a></li>
        <li><a href="#form-method-attribute">Form Method Attribute</a></li>
        <li><a href="#form-target-attribute">Form Target Attribute</a></li>
        <li><a href="#form-autocomplete">Form Autocomplete</a></li>
    </ul>
    <li><a href="#input-data-lists">Input Data Lists</a></li>
    <ul>
        <li><a href="#datalist">Datalist</a></li>
    </ul>
    <li><a href="#credits">Credits</a></li>
</ul>
</details>

<br />

# Must know HTML Tags


---

### `<!-- Comment -->`
The `<!-- -->` tag is an **HTML comment**. 
It lets you write notes in HTML that **won’t appear on the webpage**.

```html
<!-- This is a single line comment -->
<!--
	This is a comment
	block (multiple lines) comment
-->
```


---

### `<!DOCTYPE html>`
The `<!DOCTYPE html>` tag is key for HTML 5 files. Think of it as a **note to the browser**:

> "Browser, I'm using modern HTML (HTML5) standards".

```html
<!DOCTYPE html>
<!-- The lang attribute sets the main language for the whole page -->
<html lang="en">
</html>
<!-- Follow the ISO Codes for more Language ISO Codes -->
```

<details>
  <summary><b>Language ISO Codes</b></summary>

  <table>
    <thead>
      <tr>
        <th>Language</th>
        <th>ISO Code</th>
      </tr>
    </thead>

    <tbody>
      <tr><td>Abkhazian</td><td>ab</td></tr>
      <tr><td>Afar</td><td>aa</td></tr>
      <tr><td>Afrikaans</td><td>af</td></tr>
      <tr><td>Akan</td><td>ak</td></tr>
      <tr><td>Albanian</td><td>sq</td></tr>
      <tr><td>Amharic</td><td>am</td></tr>
      <tr><td>Arabic</td><td>ar</td></tr>
      <tr><td>Aragonese</td><td>an</td></tr>
      <tr><td>Armenian</td><td>hy</td></tr>
      <tr><td>Assamese</td><td>as</td></tr>
      <tr><td>Avaric</td><td>av</td></tr>
      <tr><td>Avestan</td><td>ae</td></tr>
      <tr><td>Aymara</td><td>ay</td></tr>
      <tr><td>Azerbaijani</td><td>az</td></tr>
      <tr><td>Bambara</td><td>bm</td></tr>
      <tr><td>Bashkir</td><td>ba</td></tr>
      <tr><td>Basque</td><td>eu</td></tr>
      <tr><td>Belarusian</td><td>be</td></tr>
      <tr><td>Bengali (Bangla)</td><td>bn</td></tr>
      <tr><td>Bihari</td><td>bh</td></tr>
      <tr><td>Bislama</td><td>bi</td></tr>
      <tr><td>Bosnian</td><td>bs</td></tr>
      <tr><td>Breton</td><td>br</td></tr>
      <tr><td>Bulgarian</td><td>bg</td></tr>
      <tr><td>Burmese</td><td>my</td></tr>
      <tr><td>Catalan</td><td>ca</td></tr>
      <tr><td>Chamorro</td><td>ch</td></tr>
      <tr><td>Chechen</td><td>ce</td></tr>
      <tr><td>Chichewa, Chewa, Nyanja</td><td>ny</td></tr>
      <tr><td>Chinese</td><td>zh</td></tr>
      <tr><td>Chinese (Simplified)</td><td>zh-Hans</td></tr>
      <tr><td>Chinese (Traditional)</td><td>zh-Hant</td></tr>
      <tr><td>Chuvash</td><td>cv</td></tr>
      <tr><td>Cornish</td><td>kw</td></tr>
      <tr><td>Corsican</td><td>co</td></tr>
      <tr><td>Cree</td><td>cr</td></tr>
      <tr><td>Croatian</td><td>hr</td></tr>
      <tr><td>Czech</td><td>cs</td></tr>
      <tr><td>Danish</td><td>da</td></tr>
      <tr><td>Divehi, Dhivehi, Maldivian</td><td>dv</td></tr>
      <tr><td>Dutch</td><td>nl</td></tr>
      <tr><td>Dzongkha</td><td>dz</td></tr>
      <tr><td>English</td><td>en</td></tr>
      <tr><td>Esperanto</td><td>eo</td></tr>
      <tr><td>Estonian</td><td>et</td></tr>
      <tr><td>Ewe</td><td>ee</td></tr>
      <tr><td>Faroese</td><td>fo</td></tr>
      <tr><td>Fijian</td><td>fj</td></tr>
      <tr><td>Finnish</td><td>fi</td></tr>
      <tr><td>French</td><td>fr</td></tr>
      <tr><td>Fula, Fulah, Pulaar, Pular</td><td>ff</td></tr>
      <tr><td>Galician</td><td>gl</td></tr>
      <tr><td>Gaelic (Scottish)</td><td>gd</td></tr>
      <tr><td>Gaelic (Manx)</td><td>gv</td></tr>
      <tr><td>Georgian</td><td>ka</td></tr>
      <tr><td>German</td><td>de</td></tr>
      <tr><td>Greek</td><td>el</td></tr>
      <tr><td>Greenlandic</td><td>kl</td></tr>
      <tr><td>Guarani</td><td>gn</td></tr>
      <tr><td>Gujarati</td><td>gu</td></tr>
      <tr><td>Haitian Creole</td><td>ht</td></tr>
      <tr><td>Hausa</td><td>ha</td></tr>
      <tr><td>Hebrew</td><td>he</td></tr>
      <tr><td>Herero</td><td>hz</td></tr>
      <tr><td>Hindi</td><td>hi</td></tr>
      <tr><td>Hiri Motu</td><td>ho</td></tr>
      <tr><td>Hungarian</td><td>hu</td></tr>
      <tr><td>Icelandic</td><td>is</td></tr>
      <tr><td>Ido</td><td>io</td></tr>
      <tr><td>Igbo</td><td>ig</td></tr>
      <tr><td>Indonesian</td><td>id, in</td></tr>
      <tr><td>Interlingua</td><td>ia</td></tr>
      <tr><td>Interlingue</td><td>ie</td></tr>
      <tr><td>Inuktitut</td><td>iu</td></tr>
      <tr><td>Inupiak</td><td>ik</td></tr>
      <tr><td>Irish</td><td>ga</td></tr>
      <tr><td>Italian</td><td>it</td></tr>
      <tr><td>Japanese</td><td>ja</td></tr>
      <tr><td>Javanese</td><td>jv</td></tr>
      <tr><td>Kalaallisut, Greenlandic</td><td>kl</td></tr>
      <tr><td>Kannada</td><td>kn</td></tr>
      <tr><td>Kanuri</td><td>kr</td></tr>
      <tr><td>Kashmiri</td><td>ks</td></tr>
      <tr><td>Kazakh</td><td>kk</td></tr>
      <tr><td>Khmer</td><td>km</td></tr>
      <tr><td>Kikuyu</td><td>ki</td></tr>
      <tr><td>Kinyarwanda (Rwanda)</td><td>rw</td></tr>
      <tr><td>Kirundi</td><td>rn</td></tr>
      <tr><td>Kyrgyz</td><td>ky</td></tr>
      <tr><td>Komi</td><td>kv</td></tr>
      <tr><td>Kongo</td><td>kg</td></tr>
      <tr><td>Korean</td><td>ko</td></tr>
      <tr><td>Kurdish</td><td>ku</td></tr>
      <tr><td>Kwanyama</td><td>kj</td></tr>
      <tr><td>Lao</td><td>lo</td></tr>
      <tr><td>Latin</td><td>la</td></tr>
      <tr><td>Latvian (Lettish)</td><td>lv</td></tr>
      <tr><td>Limburgish (Limburger)</td><td>li</td></tr>
      <tr><td>Lingala</td><td>ln</td></tr>
      <tr><td>Lithuanian</td><td>lt</td></tr>
      <tr><td>Luga-Katanga</td><td>lu</td></tr>
      <tr><td>Luganda, Ganda</td><td>lg</td></tr>
      <tr><td>Luxembourgish</td><td>lb</td></tr>
      <tr><td>Manx</td><td>gv</td></tr>
      <tr><td>Macedonian</td><td>mk</td></tr>
      <tr><td>Malagasy</td><td>mg</td></tr>
      <tr><td>Malay</td><td>ms</td></tr>
      <tr><td>Malayalam</td><td>ml</td></tr>
      <tr><td>Maltese</td><td>mt</td></tr>
      <tr><td>Maori</td><td>mi</td></tr>
      <tr><td>Marathi</td><td>mr</td></tr>
      <tr><td>Marshallese</td><td>mh</td></tr>
      <tr><td>Moldavian</td><td>mo</td></tr>
      <tr><td>Mongolian</td><td>mn</td></tr>
      <tr><td>Nauru</td><td>na</td></tr>
      <tr><td>Navajo</td><td>nv</td></tr>
      <tr><td>Ndonga</td><td>ng</td></tr>
      <tr><td>Northern Ndebele</td><td>nd</td></tr>
      <tr><td>Nepali</td><td>ne</td></tr>
      <tr><td>Norwegian</td><td>no</td></tr>
      <tr><td>Norwegian bokmål</td><td>nb</td></tr>
      <tr><td>Norwegian nynorsk</td><td>nn</td></tr>
      <tr><td>Nuosu</td><td>ii</td></tr>
      <tr><td>Occitan</td><td>oc</td></tr>
      <tr><td>Ojibwe</td><td>oj</td></tr>
      <tr><td>Old Church Slavonic, Old Bulgarian</td><td>cu</td></tr>
      <tr><td>Oriya</td><td>or</td></tr>
      <tr><td>Oromo (Afaan Oromo)</td><td>om</td></tr>
      <tr><td>Ossetian</td><td>os</td></tr>
      <tr><td>Pāli</td><td>pi</td></tr>
      <tr><td>Pashto, Pushto</td><td>ps</td></tr>
      <tr><td>Persian (Farsi)</td><td>fa</td></tr>
      <tr><td>Polish</td><td>pl</td></tr>
      <tr><td>Portuguese</td><td>pt</td></tr>
      <tr><td>Punjabi (Eastern)</td><td>pa</td></tr>
      <tr><td>Quechua</td><td>qu</td></tr>
      <tr><td>Romansh</td><td>rm</td></tr>
      <tr><td>Romanian</td><td>ro</td></tr>
      <tr><td>Russian</td><td>ru</td></tr>
      <tr><td>Sami</td><td>se</td></tr>
      <tr><td>Samoan</td><td>sm</td></tr>
      <tr><td>Sango</td><td>sg</td></tr>
      <tr><td>Sanskrit</td><td>sa</td></tr>
      <tr><td>Serbian</td><td>sr</td></tr>
      <tr><td>Serbo-Croatian</td><td>sh</td></tr>
      <tr><td>Sesotho</td><td>st</td></tr>
      <tr><td>Setswana</td><td>tn</td></tr>
      <tr><td>Shona</td><td>sn</td></tr>
      <tr><td>Sichuan Yi</td><td>ii</td></tr>
      <tr><td>Sindhi</td><td>sd</td></tr>
      <tr><td>Sinhalese</td><td>si</td></tr>
      <tr><td>Siswati</td><td>ss</td></tr>
      <tr><td>Slovak</td><td>sk</td></tr>
      <tr><td>Slovenian</td><td>sl</td></tr>
      <tr><td>Somali</td><td>so</td></tr>
      <tr><td>Southern Ndebele</td><td>nr</td></tr>
      <tr><td>Spanish</td><td>es</td></tr>
      <tr><td>Sundanese</td><td>su</td></tr>
      <tr><td>Swahili (Kiswahili)</td><td>sw</td></tr>
      <tr><td>Swati</td><td>ss</td></tr>
      <tr><td>Swedish</td><td>sv</td></tr>
      <tr><td>Tagalog</td><td>tl</td></tr>
      <tr><td>Tahitian</td><td>ty</td></tr>
      <tr><td>Tajik</td><td>tg</td></tr>
      <tr><td>Tamil</td><td>ta</td></tr>
      <tr><td>Tatar</td><td>tt</td></tr>
      <tr><td>Telugu</td><td>te</td></tr>
      <tr><td>Thai</td><td>th</td></tr>
      <tr><td>Tibetan</td><td>bo</td></tr>
      <tr><td>Tigrinya</td><td>ti</td></tr>
      <tr><td>Tonga</td><td>to</td></tr>
      <tr><td>Tsonga</td><td>ts</td></tr>
      <tr><td>Turkish</td><td>tr</td></tr>
      <tr><td>Turkmen</td><td>tk</td></tr>
      <tr><td>Twi</td><td>tw</td></tr>
      <tr><td>Uyghur</td><td>ug</td></tr>
      <tr><td>Ukrainian</td><td>uk</td></tr>
      <tr><td>Urdu</td><td>ur</td></tr>
      <tr><td>Uzbek</td><td>uz</td></tr>
      <tr><td>Venda</td><td>ve</td></tr>
      <tr><td>Vietnamese</td><td>vi</td></tr>
      <tr><td>Volapük</td><td>vo</td></tr>
      <tr><td>Wallon</td><td>wa</td></tr>
      <tr><td>Welsh</td><td>cy</td></tr>
      <tr><td>Wolof</td><td>wo</td></tr>
      <tr><td>Western Frisian</td><td>fy</td></tr>
      <tr><td>Xhosa</td><td>xh</td></tr>
      <tr><td>Yiddish</td><td>yi, ji</td></tr>
      <tr><td>Yoruba</td><td>yo</td></tr>
      <tr><td>Zhuang, Chuang</td><td>za</td></tr>
      <tr><td>Zulu</td><td>zu</td></tr>
    </tbody>
  </table>
</details>


---

### `<head>`
`<head>` contains **information about the webpage**, not the visible page content.

Think of it as the webpage’s **backstage area**.

It commonly contains:
- `<title></title>`: Page title.
- `<meta>`: Page information (meta data).
- `<link>`: CSS files.
- `<script></script>`: JavaScript files.


---

### `<meta charset="UTF-8">`

`<meta charset="UTF-8">` defines the character set that will be used for your page.

In other words the characters that are accepted.

---

### `<meta name="viewport" ...>`
`<meta name="viewport" content="width=device-width, initial-scale=1.0">` tells the browser how to size the webpage on different devices, especially phones.

It is like saying "Fit this webpage to the device's screen and don't zoom in or out initially".

`viewport` → Visible area of a webpage on your screen.
`width=device-width` → Make the page width match the device's screen width.
`initial-scale=1.0` → Start at normal zoom (100%).

# Most Basic HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Title of the Page Here</title>
</head>
<body>
</body>
</html>
```


---

### `<body>`
`<body>` contains the **visible content of the webpage**.

Think of it as the **main stage** where everything the user sees goes.

Examples:

- `<h1></h1>`: Headings from 1 to 6, the higher the number the bigger and more important the heading.
- `<p></p>`: Paragraphs.
- `<img>`: Images.
- `<button></button>`: Buttons.
- `<a></a>`: Links.
- `<form></form>`: Forms.

```html
<body>
    <div>
        <h1>First Heading</h1>
        <p>Hello in English!</p>

        <h2>Second Heading</h2>
        <p>Olá in Portuguese!</p>

        <h3>Third Heading</h3>
        <p>ハーロー in Japanese</p>

        <h4>Fourth Heading</h4>
        <p>Hola in Spanish</p>

        <h5>Fifth Heading</h5>
        <p>Hallo in Dutch</p>

        <h6>Sixth Heading</h6>
        <p>Salve in Latin</p>

		<!--
		  Display the image "my_image.jpg"
		  located inside the "img" folder,
		  which is inside the "assets" folder
		  
		  Where "./" means "the current folder" or "start here"
		-->
		<img src="./assets/img/my_image.jpg">
		
		<!-- The word "here!" is now a link -->
		<p>Know more about my page <a href="./pages/about.html">here!</a></p>
    </div>
    
    <div>
	    <form>
		    <button>Click Me!</button>
	    </form>
	</div>
</body>
```

---

# Text Formatting

Now we're moving into **text semantics and formatting** in HTML.

Think of these elements as different ways of marking up words in a document. Some mainly communicate **appearance**, while others communicate **meaning** and this distinction is extremely important.

---

# Bold

### `<b>`

The `<b>` tag stands for **bold** and makes text visually **bold**.

>**Mindset**:
>>The `<b>` doesn't necessarily say **why** the text is important. Just draws attention to it.

```html
<b>Key Factor</b>
```

---

# Strong

### `<strong>`

The `<strong>` tag means that the text has **strong importance**. Visually it produces the effect as the `<b>` tag, but the **important difference is meaning**.

```html
<strong>⚠️ WARNING!</strong>
```

The `<b>` tag says "make this stand out" while the `<strong>` tag says "this information is especially important". So, basically the `<strong>` tag carries both a **semantic** and a **visual** value.

---

# Italic

### `<i>`

The `<i>` tag displays text in an **italic style**.

```html
<i>Gaming</i>
```

The `<i>` tag is often useful when the text is visually or conventionally set apart, such as a technical term, foreign phrase or other alternate voice.

---

# Emphasized Italic

### `<em>`

On the other hand, the `<em>` tag stands for **emphasis**.

```html
<em>Really</em>
```

The tag is visually displayed in italics, but just like `<strong>`, the important thing is the **meaning**, not merely the appearance. The `<i>` tag says, "this text is presented differently", while the `<em>` tag says "put emphasis on this word".

---

# Underscored

### `<u>`

The `<u>` tag represents text with an **underline**.

```html
<u>Underlined text</u>
```

---

# Marked

### `<mark>`

The `<mark>` tag is like using a **highlighter pen** (a **marker**).

```html
<mark>Important word</mark>
```

---

# Deleted

### `<del>`

The `<del>` tag represents text that has been **deleted or removed**, also known as the strike through text effect. It is displayed with a line through it.

```html
<del>$50</del>
```

---

# Inserted

### `<ins>`

The `<ins>` tag represents text that has been **inserted or added**. It is commonly displayed with an underline.

```html
<ins>$30</ins>
```

---

### `<sub>`

The `<sub>` tag stands for **subscript**. Think of **subscript** as a small piece of text that sits **lower than the normal text**.

A familiar example is a chemical formula "**H₂O**". As you can see the number `2` is smaller and sits lower than the `H`. It tells us that there are **two hydrogen atoms**.

In HTML, you create this with `<sub>`.

Follow the example:

```html
H<sub>2</sub>O
```

---

### `<sup>`

The `<sup>` tag stands for **superscript**. Think of **superscript** as the opposite of subscript (literally).

Instead of moving the text **down**, it moves the text **up**.

A familiar example is a mathematical exponent "**x²**". The `2` is smaller and sits above the `x`.

Here's an example:

```html
x<sup>2</sup>
```

---

## The easiest way to remember them

Imagine the normal text is standing on the **ground**:

```text
          SUP
           ↑

──────── normal text ────────

           ↓
          SUB
```

So:

- **`<sub>`** → **sub**script → goes **down**
    
- **`<sup>`** → **super**script → goes **up**
    

### Side-by-side

```html
H<sub>2</sub>O
```

→ H₂O

```html
x<sup>2</sup>
```

→ x²

The important idea is that **both elements change the position and size of text relative to the surrounding text**. They don't change the meaning of the text by themselves; they're primarily a way to display things such as chemical formulas, mathematical powers, footnote markers, and similar notation.

---

# Multimedia

---

## Image

### `<img>`

Think of `<img>` element as hanging a photograph on a wall.

The webpage provides the space, and `src` (source) that tells the browser which image to fetch and display.

```html
<img src="./assets/img/my_image.jpg">
```

The browser finds the image file and displays it on the webpage.

---

### `<img alt="">`

This is a very important accessibility attribute for your images.

Imagine showing someone a photograph over a phone call. They cannot see the photograph, so you describe what is in it.

That's what the `alt` attribute does! It provides a text description of an image for people who cannot see it using screen readers.

```html
<img alt="An image featuring a striped cat." src="./assets/img/cat.jpg">
```

---

### `<img title>`

Imagine hovering your mouse over a photograph and a little description appears.

That's what the `title` attribute does.

```html
<img
	alt="An image featuring a striped cat."
	title ="Striped Cat"
	src="./assets/img/cat.jpg"
>
```

---

### `<img width="420" height="340">`

Use this when you want to adjust the size of the image. You can use the `width` and `height` attributes for that. 

```html
<img
	alt="An image featuring a striped cat."
	title ="Striped Cat"
	width="420" height="340"
	src="./assets/img/cat.jpg"
>
```

---

### `<img loading="lazy">`

The `loading="lazy"` attribute tells the browser to not rush to downloading an image. Wait until the user gets close to where it will appear.

The browser delays loading an image until it's getting close to the area where the user will see it.

```html
<img
	alt="An image featuring a striped cat."
	title ="Striped Cat"
	width="420" height="340"
	src="./assets/img/cat.jpg"
	loading="lazy"
>
```

---

## Video

### `<video>`

The `<video>` tags is pretty much like as adding a TV screen, and `<source>` is the video file you want the TV to play.

The `<video>` element creates the player. The `<source>` element tells the browser which video to load.

```html
<video>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>
```

---

### `<video controls>`

Basically creates a video player and gives the user buttons to control it.

```html
<video controls>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>
```

---

### `<video width="420" height="340">`

Imagine you want to adjust the size of the video. You can use the `width` and `height` attributes for that. 

```html
<video width="420" height="340" controls>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>
```

---

### `<video loop>`

Imagine you're playing your favorite on repeat. When it reaches the end, it automatically starts again instead of stopping.

That's exactly what the `loop` attribute does to a video.

```html
<video width="420" height="340" controls loop>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>
```

---

### `<video muted>`

The video plays normally, but no sound comes out. That's why you used the `muted` attribute for.

```html
<video width="420" height="340" controls loop muted>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>
```

---

### `<video autoplay>`

This tag tells the browser to start playing the video automatically when it is ready.

Some browsers block this attribute because people could abuse it by using this tag without the controls to play ads (muted or not).

```html
<!-- This is fine -->
<video width="420" height="340" controls loop autoplay muted>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>

<!-- This is not fine -->
<video width="420" height="340" loop autoplay>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>

<!-- Neither does this -->
<video width="420" height="340" loop autoplay muted>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>
```

---

### `<video poster="thumbnail.jpg">`

Imagine going to a cinema. Before the movie starts, the screen displays a promotional image or movie poster.

When the movie begins, that image disappears and the actual video takes its place.

That's exactly what the `poster` attribute does.

```html
<video
	poster="./assets/img/thumbnail.jpg"
	width="420" height="340"
	controls
	loop
	autoplay
	muted
>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>
```

---

## Audio

### `<audio>`

```html
<audio>
	<source src="./assets/audio/course.mp3" type="audio/mpeg">
</audio>
```

---

### `<audio controls>`

Since `<audio>` is also a multimedia tag, we can use some attributes that are shared between the `<video>` tag and the `<audio>` controls.

Basically, just like the `video controls` creates an audio player and gives the user buttons to control it.

```html
<audio controls>
	<source src="./assets/audio/course.mp3" type="audio/mpeg">
</audio>
```

---
### `<audio loop>`

This automatically starts playing again the audio instead of stopping.


```html
<audio controls loop>
	<source src="./assets/audio/course.mp3" type="audio/mpeg">
</audio>
```

---

### `<audio muted>`

The audio plays normally, but no sound comes out.

```html
<audio controls loop muted>
	<source src="./assets/audio/course.mp3" type="audio/mpeg">
</audio>
```

---

### `<audio autoplay>`

This tag tells the browser to start playing the audio automatically when it is ready.

```html
<audio controls loop autoplay muted>
	<source src="./assets/audio/course.mp3" type="audio/mpeg">
</audio>
```

---

# Lists

### `<ol>`
`<ol>` stands for **ordered list**. At its core, it means simply:

> "Show these items in a specific sequence"

Think of it as recipe. Here the order matters and within the **ordered list** you need the items of the list and for that we are going to use the `<li>` which stands for **list item**

Example:

```html
<h1>You are learning:</h1>
<ol>
	<li>How these labels work</li>
	<li>Attributes</li>
	<li>Self-Closing Tags</li>
	<li>Nesting Tags</li>
	<li>Semantic Tags</li>
	<li>Comment</li>
	<li>DOCTYPE html</li>
	<li>Head</li>
	<li>Meta</li>
	<li>Body</li>
	<li>Ordered List</li>
</ol>
```

This code will produce this result:

```markdown
1. How these labels work
2. Attributes
3. Self-Closing Tags
4. Nesting Tags
5. Semantic Tags
6. Comment
7. DOCTYPE html
8. Head
9. Meta
10. Body
11. Ordered List
```

You can also **nest different kinds** of lists **with different attributes** within a main list.

```html
<h1>You are learning:</h1>
<ol>
    <li>How these labels work</li>
    <li>Attributes</li>
    <li>Self-Closing Tags</li>
    <li>Nesting Tags</li>
    <li>Semantic Tags</li>
    <!-- This is a nested Ordered List -->
    <ol>
        <li>The problem Semantic Tags solve</li>
    </ol>
    <!-- This is a nested Ordered List -->
    <li>Comment</li>
    <li>DOCTYPE html</li>
    <li>Head</li>
    <li>Meta</li>
    <li>Body</li>
    <li>Ordered List</li>
</ol>
```


---

### `<ul>`
`<ul>` stands for **unordered list**. It is mainly used when the order of the items doesn't matter. It works similarly to an ordered list, but without numbering the items.

Example:

```html
<h1>You should explore:</h1>
<ul>
	<li>List Tag Attributes</li>
</ul>
```

Which will produce this result:

```markdown
You should Explore:

• List Tag Attributes
```


---

### Ordered List Attributes
#### `<ol type="A">`
You can use the `type` attribute to change the numbering. You could different options for your lists such as:
#### For Ordered List
- Normal numerals → `1`.
- Roman numerals `i`, `I`.
- Alphabetical letters → `a`, `A`.
#### For Unordered List
- Square → `■`.
- Disc → `•`.
- Circle → `○`.
- None → ` `.

For example:

```html
<h1>You are learning:</h1>
<ol type="A">
	<li>How these labels work</li>
	<li>Attributes</li>
</ol>
```

This produces:

```markdown
A. How these labels work
B. Attributes
```

---

#### `ol start="5"`
You can use the `start` attribute to change the starting number of an ordered list. You can start the list from a specific number, Roman numeral or letter of the alphabet.

Example:

```html
<h1>You are learning:</h1>
<ol start="5">
	<li>How these labels work</li>
	<li>Attributes</li>
</ol>
```

Result:

```markdown
5. How these labels work
6. Attributes
```

Alternative example:

```html
<h1>You are learning:</h1>
<ol start="d">
	<li>How these labels work</li>
	<li>Attributes</li>
</ol>
```

Result:

```markdown
d. How these labels work
e. Attributes
```

---

# Details and Summary

### `<details>`

Think of a collapsible section on a website.

You see a heading. When you click it, additional information expands underneath. Click it again, and the information disappears.

In fact, this is exactly what's being used for the [Navigation](#navigation) section of this file.

It's a combination of a `<details>` tag containing a `<summary>` and an unordered list (`<ul>`), with list items (`<li>`) and bold text (`<b>`) to highlight certain parts.

`<details>` → `<summary>` → `<ul>` → `<li>` → `<b>`

```html
<details>
	<summary>NVIDIA GeForce RTX 5090</summary>
	<ul>
		<li><b>Architecture:</b> Blackwell (GB202 GPU).</li>
		<li><b>Memory:</b> 32 GB GDDR7 on a 512-bit bus.</li>
		<li><b>Compute:</b> 21,760 CUDA cores; 5th-gen Tensor cores (3,352 AI TOPS, FP4 support), 4th-gen RT cores.</li>
		<li><b>Clocks:</b> 2.01 GHz base / 2.41 GHz boost.</li>
		<li><b>Power & Interface:</b> 575W TGP (1000W recommended PSU), PCIe 5.0.</li>
		<li><b>Features & Display:</b> DLSS 4 (including Multi Frame Generation), Reflex 2, AV1 encode/decode, 3x DisplayPort, 1x HDMI.</li>
	</ul>
</details>
```

---

### `<table>`
Think of a table like a spreadsheet, okay? The table is in fact the entire grid.

A table is the container that holds related information arranged in rows and columns.

```html
<table>
</table>
```

---

### `<caption>`
This is the title or the description of the table.

```html
<table>
	<caption>Gaming Platforms</caption>
</table>
```

___

### `<tr>`
`<tr>` stands for **table row** and this creates a row.

```html
<table>
	<caption>Gaming Platforms</caption>
	
	<tr>
	</tr>
</table>
```

---

### `<th>`
`<th>` stands for **table head** and this is basically a cell that acts as a label for a column or row.

```html
<table>
	<caption>Gaming Platforms</caption>
	
	<tr>
		<th>Consoles</th>
		<th>Handheld Consoles</th>
		<th>Computers</th>
		<th>Laptops</th>
		<th>Mobile</th>
	</tr>
</table>
```

---

### `<td>`
`<td>` stands for **table data** which is an ordinary piece of information inside the table.

Example:

```html
<table>
    <caption>Gaming Platforms</caption>
    
    <tr>
        <th>Consoles</th>
        <th>Handheld</th>
        <th>Computer & Laptop</th>
    </tr>

    <tr>
        <td>Atari</td>
        <td>Nintendo Game Boy & Game Boy Pocket</td>
        <td>Steam</td>
    </tr>
    
    <tr>
        <td>Sega Genesis</td>
        <td>Nintendo Game Boy COLOR</td>
        <td>EPIC</td>
    </tr>

    <tr>
        <td>Sega Saturn</td>
        <td>Nintendo DS</td>
        <td>Ubisoft Connect</td>
    </tr>

    <tr>
        <td>PlayStation 1</td>
        <td>Nintendo DSi & DSi LL/XL</td>
        <td>GOG</td>
    </tr>

    <tr>
        <td>PlayStation 2</td>
        <td>Nintendo 3DS & 3DS LL/XL</td>
        <td>Battle.Net</td>
    </tr>

    <tr>
        <td>PlayStation 3</td>
        <td>Nintendo 3DS</td>
        <td>GOG Galaxy</td>

    </tr>

    <tr>
        <td>PlayStation 4</td>
        <td>Nintendo Switch</td>
        <td>Microsoft Store</td>
    </tr>

    <tr>
        <td>PlayStation 5</td>
        <td>Nintendo Switch 2</td>
        <td>Amazon Games</td>
    </tr>

    <tr>
        <td>Xbox</td>
        <td>PSP-1000</td>
        <td>EA App</td>
    </tr>

    <tr>
        <td>Xbox 360</td>
        <td>PSP-2000</td>
        <td>Rockstar Launcher</td>
    </tr>

    <tr>
        <td>Xbox One</td>
        <td>PSP-3000</td>
        <td>Riot Client</td>
    </tr>

    <tr>
        <td>Xbox Series X</td>
        <td>PSP Go & PSP-N1000</td>
        <td>itch.io</td>
    </tr>

    <tr>
        <td>Xbox Series S</td>
        <td>PSP Street & PSP-E1000</td>
        <td>Humble Games</td>
    </tr>

    <tr>
        <td></td>
        <td>Steam Deck</td>
        <td>Steam Verde</td>
    </tr>

    <tr>
        <td></td>
        <td>ROG Ally</td>
        <td>Hydra Launcher</td>
    </tr>

</table>
```

Which will produce this result:

```markdown
|                             Gaming Platforms                                |
| ------------- | ----------------------------------- | --------------------- |
|    Consoles   |               Handheld              |   Computer & Laptop   |
| ------------- | ----------------------------------- | --------------------- |
|     Atari     | Nintendo Game Boy & Game Boy Pocket |         Steam         |
|  Sega Genesis |        Nintendo Game Boy COLOR      |          EPIC         |
|  Sega Saturn  |             Nintendo DS             |     Ubisoft Connect   |
| PlayStation 1 |       Nintendo DSi & DSi LL/XL      |          GOG          |
| PlayStation 2 |       Nintendo 3DS & 3DS LL/XL      |       Battle.Net      |
| PlayStation 3 |            Nintendo 3DS             |       GOG Galaxy      |
| PlayStation 4 |           Nintendo Switch           |     Microsoft Store   |
| PlayStation 5 |          Nintendo Switch 2          |      Amazon Games     |
|     Xbox      |               PSP-1000              |         EA App        |
|   Xbox 360    |               PSP-2000              |    Rockstar Launcher  |
|   Xbox One    |               PSP-3000              |       Riot Client     |
| Xbox Series X |          PSP Go & PSP-N1000         |         itch.io       |
| Xbox Series S |        PSP Street & PSP-E1000       |       Humble Games    |
|               |              Steam Deck             |       Steam Verde     |
|               |               ROG Ally              |     Hydra Launcher    |
```

---

# Input

### `<input>`

Think of `<input>` as a **blank space or control that lets the user provide information**. Think of it as **“I need the user to provide or select something”**.

```html
<input>
```

The `<input>` tag isn't very specific. You tell it what kind of control you want using `type`.

For example, this, creates a text field:

```html
<input type="text">
```

This, creates a checkbox. 

```html
<input type="checkbox">
```

And this creates a radio button.

```html
<input type="radio">
```


---

# Input Type

### `<input type="">`

The `type` attribute tells the browser **what kind of input control to create**.

Think of `<input>` as a machine and `type` as the **attachment you put on the machine**.

When you change the attachment, the machine behaves differently.

---

### `<input type="text">`

This is a standard text box that allows users to enter any type of text. We use it for ordinary text such as **names, titles, usernames** and etc.

```html
<input type="text">
```

---

### `<input type="email">`

This is obviously an email input. With this the browser knows that the user is expected to enter an **e-mail address**.

```html
<input type="email">
```

---

### `<input type="tel">`

This might not be very obvious for the new generations, but this is a **telephone number input**.

```html
<input type="tel">
```

For example:

```text
090-1234-5678
```

The browser treats the field as being intended for telephone numbers.

---

### `<input type="password">`

This is a specific password type field.

```html
<input type="password">
```

Instead of showing:

```text
mypassword
```

The browser displays something like:

```text
••••••••••
```

Important:

> `Side Note`: The password field **hides the characters on screen**. It does not, by itself, encrypt or securely transmit the password.

---

### `<input type="radio">`

A radio button lets the user choose **one option from a group**.

>**Side Note**: For this to be possible they must share the same `name` attribute.

```html
<input type="radio" name="console" value="playstation">
PlayStation

<input type="radio" name="console" value="xbox">
Xbox

<input type="radio" name="console" value="nintendo">
Nintendo
```

---

### `<input type="checkbox>"`

A checkbox lets the user **turn an option on or off**.

> **Mindset**:
> > **Radio: Choose one.**
> > **Checkbox: Choose zero, one or multiple.**

```html
<input type="checkbox">
```

For example:

```html
<input type="checkbox" name="newsletter">
Subscribe to newsletter
```

---

### `<input type="number">`

For numerical input.

```html
<input type="number">
```

You can also specify limits:

```html
<input type="number" min="1" max="100">
```


---

### `<input type="datetime-local">`

Creates a date input as a calendar and clock combined into one input field.

```html
<input type="datetime-local">
```

The browser can provide an appropriate date and time picker.

---

### `<input type="date">`

Creates a basic date input.

```html
<input type="date">
```

The browser can provide an appropriate date picker.

---

### `<input type="submit">`

Creates a button that submits the form.

```html
<input type="submit" value="Send">
```

You can also use:

```html
<button type="submit">Send</button>
```


---

# Input Placeholder

### `<input placeholder="">`

Think of a placeholder as **a faint example written inside an empty box**.

>**Mindset**:
>**Placeholder is a hint.**

```html
<input type="text" placeholder="Enter your name">
```

Once the user starts typing, the placeholder disappears.

For example:

```html
<input
    type="email"
    placeholder="your_email@provider.com"
>
```

The important distinction is to understand that the placeholder **is not the actual value**.

---

# Input Names

### `<input name="">`

Think of `name` as the **label attached to a piece of luggage**.

When the form is submitted the server needs to know what each piece of information represents. An input without a useful `name` generally won't contribute its value to normal form submission.

>**Mindset**:
> **`name` gives the submitted piece of data its identifier.**

```html
<input type="text" name="username">
```

If the user enters:

```text
vangawa
```

The submitted data can conceptually be thought of as:

```javascript
username = "vangawa"
```

Another example:

```html
<input type="email" name="email">
```

Might produce:

```javascript
email = "vangawa@provider.com"
```

---

# Label

### `<label>`

A label tells the user **what an input is for**.

Instead of:

```html
<input type="text">
```

You can use the label to give users a hint about what the field is for:

```html
<label>Full Name</label>
<input type="text">
```

---

# Linking Labels with Inputs Using IDs

You can connect a `<label>` to a specific input using:

- `id` on the input.
- `for` on the label.

Example:

```html
<label for="username">Username</label>

<input
    type="text"
    id="username"
    name="username"
>
```

The connection is:

```text
The label's "for" connects to
	    ↓
The input's "id"

```

Which is the same thing as saying:

```text
for="username"
       =
id="username"
```

Think of it like giving two objects the **same matching ID card**.

Your browser literally understands as "Ooooh oookayyyy! This label belongs to that input!"

This is especially useful for accessibility. It also means that clicking the label can activate/focus the associated input.

---

# Input Values

### `<input value="">`

The `value` attribute represents the **actual value associated with the input**.

For example:

```html
<input type="text" value="Vangawa">
```

For a radio button:

```html
<input
    type="radio"
    name="console"
    value="playstation"
>
```

If that radio button is selected, its submitted value is:

```javascript
console = "playstation"
```

Which basically translates as:

- **`name` → What is this piece of information called?**
- **`value` → What is the information?**

---

# Input Required

### `<input required>`

The `required` attributes literally means

> "**The user must provide this before submitting the form**".

For example:

```html
<input
    type="text"
    name="username"
    required
>
```

If the user leaves it empty and tries to submit, the browser can stop the submission and tell them to fill it in.

Think of a paper application where some boxes have a big `*` or a label saying `REQUIED`. 

You can simply stamp on them. You don't need to give it a value, the presence of the attribute is enough.

```html
<input required>
```

---

# Input Checked

### `<input checked>`

The `checked` attribute applies to inputs such as **checkboxes** and **radio buttons**.

>**Mindset**:
> **"Start this option as selected"**.

So in order to create this checkbox, all you have to do is set its `type` to `checkbox` and then the attribute `checked`:

```html
<input type="checkbox" checked>
```

Which make it starts checked like this:

```text
☑
```

Radio:

```html
<input
    type="radio"
    name="console"
    value="playstation"
    checked
>
```

---

# Select & Options

### `<select>`

Think of the `<select>` tag like a **dropdown menu**.

Instead of giving the user a box where they can type anything, you give them a list of choices (usually we call that a `drop-down menu`).

```html
<select>
</select>
```

Inside the `<select>` you add options using the `<option>` tag.

---

### `<option>`

The `<option>` tag is **one choice in the drop-down**.

>**Mindset**:
>> The **`select` → the menu.**
>>And the **`option` → one item in the menu.**

```html
<select>
    <option>PlayStation</option>
    <option>Xbox</option>
    <option>Nintendo</option>
</select>
```

---

# Option `selected`

### `<option selected>`

The `selected` attribute means **"start with this option chosen"**.

>**Mindset**:
>>The **`selected` attribute is the default choice.**

```html
<select>
    <option>PlayStation</option>
    <option>Xbox</option>
    <option selected>Nintendo</option>
</select>
```

This is going to make the dropdown starts with `Nintendo` selected.

---

# Option `disabled`

### `<option disabled>`

The `disabled` attribute means, "this option exists, but the user cannot choose it"**.

>**Mindset**:
>> The **`disabled` attribute makes the option visible, but unavailable.**

```html
<select>
    <option>PlayStation</option>
    <option>Xbox</option>
    <option disabled>Coming Soon</option>
</select>
```

The user can see that `Coming Soon` exists, but cannot select it.

---

# Option `value`

### `<option value>`

The visible text and the submitted value don't have to be the same.

>**Mindset**:
>>**Text is what the human sees.**
>> The **`value` attribute is what the form sends to the back-end.**

```html
<select name="console">
    <option value="ps5">PlayStation 5</option>
    <option value="xbox-series-x">Xbox Series X</option>
    <option value="switch-2">Nintendo Switch 2</option>
</select>
```

If they choose PlayStation 5, the information submitted to the back end can actually be:

```javascript
console = "ps5"
```


---

### `<form>`

Think of a form like a **paper application**.

You have a bunch of blank spaces where someone can enter information, check boxes, choose options and then submit everything.

In HTML, `<form>` is the **container that holds all those controls**.

```html
<form>
</form>
```

For example:

```html
<form>
    <label>Name:</label>
    <input type="text">

    <button>Submit</button>
</form>
```

The core idea here is:

> **`<form>` groups inputs together so their information can later be submitted as one set of data.**

---

# Form Action Attribute
### `<form action="/register">`

The `action` attribute is like an **e-mail address** when you want to send an e-mail. You fill out a form, and then the browser needs to know **where to send the submitted data**:

> “Where should I send this information?”

And that’s exactly what `action` does. It tells the browser **where to send the form data**, just like an e-mail address tells your e-mail service where to send a message.

```html
<form action="/register">
</form>
```

When the form is submitted, the browser sends the form's data to:

```text
/register
```

A more realistic example:

```html
<form action="/register">
    <input type="text" name="username">
    <button type="submit">Register</button>
</form>
```

In short, understand `action` as **"here should the form data go?"**.

---

# Form Method Attribute

### `method`

The `method` attribute tells the browser **how to send the information**.

The two methods you will encounter most often are:

- `GET`
- `POST`

Think of sending a package. Okay, maybe you don't do that very often these days, but I live in Japan and we still do it a lot.

**`GET`** is roughly like putting the information on the **outside of the package**, where it becomes part of the URL.

**`POST`** is roughly like putting the information **inside the package**.

---

### `<form action="/search" method="get">`

```html
<form action="/search" method="get">
    <input type="text" placeholder="What's in your mind?" name="query">
    <button type="submit">Search</button>
</form>
```

If you search for:

```text
The Art of Being Right
```

The URL might become:

```text
/search?query=the+art+of+being+right
```

`GET` is commonly used for things like **searching or requesting information**.

---

### `<form action="/register" method="post">`

```html
<form action="/register" method="post">
    <input type="text" placeholder="super_user_do" name="username">
    <button type="submit">Register</button>
</form>
```

The data is sent in the request body rather than being added to the URL.

`POST` is commonly used when you're **sending information to be processed**, such as creating an account.

---

# Form Target Attribute

### `<form action="/search" method="get" target="_blank">`

The `target` attribute tells the browser **where to open the response** after submitting the form.

It is literally like saying:

> “When I send this form, where should I put the response?”

For example:

```html
<form action="/search" method="get" target="_blank">
    <input type="text" name="query">
    <button type="submit">Search</button>
</form>
```

`_blank` tells the browser to open the result in a **new tab/window**.

Common values include:
- `target="_self"`: Open the result in the current browsing context.
- `target="_blank"`: Open it in a new browsing context, commonly a new tab.

---

# Form Autocomplete

### `<form autocomplete="on">`

Think of autocomplete as a **helpful assistant that remembers what you usually type** based on information cached in your browser.

For example, when a website asks for your e-mail, if your browser has cached information because you're not using the `-InPrivate` or `-incognito` argument, it may already know your e-mail address and offer to fill it in automatically.

You can enable autocomplete by setting `autocomplete="on"`, or disable it by setting `autocomplete="off"`.

```html
<form autocomplete="on">
</form>
```

```html
<form autocomplete="off">
</form>
```

You can also tell the browser what kind of information an input expects:

```html
<input type="email" autocomplete="email">
```

```html
<input type="tel" autocomplete="tel">
```

```html
<input type="name" autocomplete="name">
```

---

## Input Data Lists

### `<datalist>`

Imagine typing a car name into Google.

As you type, suggestions appear underneath the search box. You can choose one of the suggestions, or ignore them and type whatever you want.

That's essentially what `<datalist>` does. It's like a select, but linked to an input.

Two important parts! The `<input list="cars">` Tells the input which suggestion list to use.

The `<datalist id="cars">` creates the list of available suggestions.

The `list` attribute and `id` must match!

```html
<input list="cars" name="cars" placeholder="Enter a car name">
<datalist id="cars">
	<option>RX-7</option>
	<option>RX-8</option>
	<option>AC Cobra</option>
	<option>Skyline 76</option>
	<option>Skyline GT-R R34</option>
	<option>Skyline GT-R Z-Tune</option>
	<option>Skyline GT-R R32</option>
	<option>Skyline GT-R R33</option>
	<option>2000GT-R C10</option>
</datalist>
```

---

# Credits

| [<img src="https://github.com/sdkitagawa.png?size=50" width=50><br /><sub>@sdkitagawa</sub>](https://github.com/sdkitagawa) |
| :---: |
