## HTML Must Know

**Traduções**

- [EN-US](./html_must_know.md)
- [PT-BR](./pt_br/principais_conceitos_de_html.md)
## Navegação


## Navegação

<details>
<summary><b>Menu</b></summary>
<ul>
    <li><a href="#must-know-html-tags">Principais Tags HTML</a></li>
    <ul>
        <li><a href="#comment">Comentários</a></li>
        <li><a href="#doctype-html">DOCTYPE HTML</a></li>
        <li><a href="#head">Head</a></li>
        <li><a href="#meta-charset">Meta Charset</a></li>
        <li><a href="#meta-viewport">Meta Viewport</a></li>
        <li><a href="#most-basic-html-structure">Estrutura HTML Mais Básica</a></li>
        <li><a href="#body">Body</a></li>
    </ul>
    <li><a href="#text-formatting">Formatação de Texto</a></li>
    <ul>
        <li><a href="#bold">Negrito</a></li>
        <li><a href="#strong">Strong</a></li>
        <li><a href="#italic">Itálico</a></li>
        <li><a href="#emphasized-italic">Itálico Enfatizado</a></li>
        <li><a href="#underscored">Sublinhado</a></li>
        <li><a href="#marked">Marcado</a></li>
        <li><a href="#deleted">Excluído</a></li>
        <li><a href="#inserted">Inserido</a></li>
        <li><a href="#sub">Subscrito</a></li>
        <li><a href="#sup">Sobrescrito</a></li>
    </ul>
    <li><a href="#multimedia">Multimídia</a></li>
    <ul>
        <li><a href="#image">Imagem</a></li>
        <ul>
            <li><a href="#img">IMG</a></li>
            <li><a href="#img-alt">IMG Alt</a></li>
            <li><a href="#img-title">IMG Title</a></li>
            <li><a href="#img-width-height">IMG Width & Height</a></li>
            <li><a href="#img-loading-lazy">IMG Loading Lazy</a></li>
        </ul>
        <li><a href="#video">Vídeo</a></li>
        <ul>
            <li><a href="#video-controls">Controles de Vídeo</a></li>
            <li><a href="#video-width-height">Video Width & Height</a></li>
            <li><a href="#video-loop">Repetição de Vídeo</a></li>
            <li><a href="#video-muted">Vídeo Mudo</a></li>
            <li><a href="#video-autoplay">Reprodução Automática de Vídeo</a></li>
            <li><a href="#video-poster">Video Poster</a></li>
        </ul>
        <li><a href="#audio">Áudio</a></li>
        <ul>
            <li><a href="#audio-controls">Controles de Áudio</a></li>
            <li><a href="#audio-loop">Repetição de Áudio</a></li>
            <li><a href="#audio-muted">Áudio Mudo</a></li>
            <li><a href="#audio-autoplay">Reprodução Automática de Áudio</a></li>
        </ul>
    </ul>
    <li><a href="#lists">Listas</a></li>
    <ul>
        <li><a href="#ol">Lista Ordenada</a></li>
        <li><a href="#ul">Lista Não Ordenada</a></li>
        <li><a href="#ordered-list-attributes">Atributos de Lista Ordenada</a></li>
        <li><a href="#ol-type">OL Type</a></li>
        <li><a href="#ol-start">OL Start</a></li>
    </ul>
    <li><a href="#details-and-summary">Details e Summary</a></li>
    <ul>
        <li><a href="#details">Details</a></li>
        <li><a href="#table">Tabela</a></li>
        <li><a href="#caption">Legenda</a></li>
        <li><a href="#tr">Linha de Tabela</a></li>
        <li><a href="#th">Cabeçalho de Tabela</a></li>
        <li><a href="#td">Dados de Tabela</a></li>
    </ul>
    <li><a href="#input">Input</a></li>
    <ul>
        <li><a href="#input-type">Input Type</a></li>
        <li><a href="#input-type-text">Texto</a></li>
        <li><a href="#input-type-email">E-mail</a></li>
        <li><a href="#input-type-tel">Telefone</a></li>
        <li><a href="#input-type-password">Senha</a></li>
        <li><a href="#input-type-radio">Radio</a></li>
        <li><a href="#input-type-checkbox">Checkbox</a></li>
        <li><a href="#input-type-number">Número</a></li>
        <li><a href="#input-type-datetime-local">Datetime Local</a></li>
        <li><a href="#input-type-date">Data</a></li>
        <li><a href="#input-type-submit">Enviar</a></li>
    </ul>
    <li><a href="#input-placeholder">Input Placeholder</a></li>
    <li><a href="#input-names">Nomes de Input</a></li>
    <li><a href="#label">Label</a></li>
    <li><a href="#linking-labels-with-inputs-using-ids">Vinculando Labels a Inputs Usando IDs</a></li>
    <li><a href="#input-values">Valores de Input</a></li>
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
        <li><a href="#form-action-attribute">Atributo Action do Form</a></li>
        <li><a href="#form-method-attribute">Atributo Method do Form</a></li>
        <li><a href="#form-target-attribute">Atributo Target do Form</a></li>
        <li><a href="#form-autocomplete">Autocomplete do Form</a></li>
    </ul>
    <li><a href="#input-data-lists">Listas de Dados de Input</a></li>
    <ul>
        <li><a href="#datalist">Datalist</a></li>
    </ul>
    <li><a href="#credits">Créditos</a></li>
</ul>
</details>

<br />

# Principais Tags HTML


---

### `<!-- Comment -->`
A tag `<!-- -->` é um **comentário HTML**.
Ela permite escrever notas no HTML que **não aparecerão na página web**.

```html
<!-- Este é um comentário de linha única -->
<!--
	Este é um comentário
	de bloco (múltiplas linhas)
-->
```


---

### `<!DOCTYPE html>`
A tag `<!DOCTYPE html>` é essencial para arquivos HTML5. Pense nela como um **recado para o navegador**:

> "Navegador, estou usando os padrões modernos de HTML (HTML5)".

```html
<!DOCTYPE html>
<!-- O atributo lang define o idioma principal de toda a página -->
<html lang="pt-BR">
</html>
<!-- Consulte os códigos ISO para mais códigos de idioma -->
```

<details>
  <summary><b>Códigos ISO de Idiomas</b></summary>

  <table>
    <thead>
      <tr>
        <th>Idioma</th>
        <th>Código ISO</th>
      </tr>
    </thead>

    <tbody>
      <tr><td>Abecásio</td><td>ab</td></tr>
      <tr><td>Afar</td><td>aa</td></tr>
      <tr><td>Africâner</td><td>af</td></tr>
      <tr><td>Akan</td><td>ak</td></tr>
      <tr><td>Albanês</td><td>sq</td></tr>
      <tr><td>Amárico</td><td>am</td></tr>
      <tr><td>Árabe</td><td>ar</td></tr>
      <tr><td>Aragonês</td><td>an</td></tr>
      <tr><td>Armênio</td><td>hy</td></tr>
      <tr><td>Assamês</td><td>as</td></tr>
      <tr><td>Avárico</td><td>av</td></tr>
      <tr><td>Avéstico</td><td>ae</td></tr>
      <tr><td>Aimará</td><td>ay</td></tr>
      <tr><td>Azerbaijano</td><td>az</td></tr>
      <tr><td>Bambara</td><td>bm</td></tr>
      <tr><td>Baskir</td><td>ba</td></tr>
      <tr><td>Basco</td><td>eu</td></tr>
      <tr><td>Bielorrusso</td><td>be</td></tr>
      <tr><td>Bengali (Bangla)</td><td>bn</td></tr>
      <tr><td>Bihari</td><td>bh</td></tr>
      <tr><td>Bislama</td><td>bi</td></tr>
      <tr><td>Bósnio</td><td>bs</td></tr>
      <tr><td>Bretão</td><td>br</td></tr>
      <tr><td>Búlgaro</td><td>bg</td></tr>
      <tr><td>Birmanês</td><td>my</td></tr>
      <tr><td>Catalão</td><td>ca</td></tr>
      <tr><td>Chamorro</td><td>ch</td></tr>
      <tr><td>Checheno</td><td>ce</td></tr>
      <tr><td>Chichewa, Chewa, Nyanja</td><td>ny</td></tr>
      <tr><td>Chinês</td><td>zh</td></tr>
      <tr><td>Chinês (Simplificado)</td><td>zh-Hans</td></tr>
      <tr><td>Chinês (Tradicional)</td><td>zh-Hant</td></tr>
      <tr><td>Chuvache</td><td>cv</td></tr>
      <tr><td>Córnico</td><td>kw</td></tr>
      <tr><td>Corso</td><td>co</td></tr>
      <tr><td>Cree</td><td>cr</td></tr>
      <tr><td>Croata</td><td>hr</td></tr>
      <tr><td>Tcheco</td><td>cs</td></tr>
      <tr><td>Dinamarquês</td><td>da</td></tr>
      <tr><td>Divehi, Dhivehi, Maldivo</td><td>dv</td></tr>
      <tr><td>Holandês</td><td>nl</td></tr>
      <tr><td>Dzongkha</td><td>dz</td></tr>
      <tr><td>Inglês</td><td>en</td></tr>
      <tr><td>Esperanto</td><td>eo</td></tr>
      <tr><td>Estoniano</td><td>et</td></tr>
      <tr><td>Ewe</td><td>ee</td></tr>
      <tr><td>Feroês</td><td>fo</td></tr>
      <tr><td>Fijiano</td><td>fj</td></tr>
      <tr><td>Finlandês</td><td>fi</td></tr>
      <tr><td>Francês</td><td>fr</td></tr>
      <tr><td>Fula, Fulah, Pulaar, Pular</td><td>ff</td></tr>
      <tr><td>Galego</td><td>gl</td></tr>
      <tr><td>Gaélico (Escocês)</td><td>gd</td></tr>
      <tr><td>Gaélico (Manx)</td><td>gv</td></tr>
      <tr><td>Georgiano</td><td>ka</td></tr>
      <tr><td>Alemão</td><td>de</td></tr>
      <tr><td>Grego</td><td>el</td></tr>
      <tr><td>Groenlandês</td><td>kl</td></tr>
      <tr><td>Guarani</td><td>gn</td></tr>
      <tr><td>Guzerate</td><td>gu</td></tr>
      <tr><td>Crioulo Haitiano</td><td>ht</td></tr>
      <tr><td>Hauçá</td><td>ha</td></tr>
      <tr><td>Hebraico</td><td>he</td></tr>
      <tr><td>Herero</td><td>hz</td></tr>
      <tr><td>Hindi</td><td>hi</td></tr>
      <tr><td>Hiri Motu</td><td>ho</td></tr>
      <tr><td>Húngaro</td><td>hu</td></tr>
      <tr><td>Islandês</td><td>is</td></tr>
      <tr><td>Ido</td><td>io</td></tr>
      <tr><td>Igbo</td><td>ig</td></tr>
      <tr><td>Indonésio</td><td>id, in</td></tr>
      <tr><td>Interlíngua</td><td>ia</td></tr>
      <tr><td>Interlíngue</td><td>ie</td></tr>
      <tr><td>Inuktitut</td><td>iu</td></tr>
      <tr><td>Inupiaq</td><td>ik</td></tr>
      <tr><td>Irlandês</td><td>ga</td></tr>
      <tr><td>Italiano</td><td>it</td></tr>
      <tr><td>Japonês</td><td>ja</td></tr>
      <tr><td>Javanês</td><td>jv</td></tr>
      <tr><td>Kalaallisut, Groenlandês</td><td>kl</td></tr>
      <tr><td>Canarês</td><td>kn</td></tr>
      <tr><td>Kanuri</td><td>kr</td></tr>
      <tr><td>Caxemira</td><td>ks</td></tr>
      <tr><td>Cazaque</td><td>kk</td></tr>
      <tr><td>Khmer</td><td>km</td></tr>
      <tr><td>Kikuyu</td><td>ki</td></tr>
      <tr><td>Kinyarwanda (Ruanda)</td><td>rw</td></tr>
      <tr><td>Kirundi</td><td>rn</td></tr>
      <tr><td>Quirguiz</td><td>ky</td></tr>
      <tr><td>Komi</td><td>kv</td></tr>
      <tr><td>Congo</td><td>kg</td></tr>
      <tr><td>Coreano</td><td>ko</td></tr>
      <tr><td>Curdo</td><td>ku</td></tr>
      <tr><td>Kwanyama</td><td>kj</td></tr>
      <tr><td>Laosiano</td><td>lo</td></tr>
      <tr><td>Latim</td><td>la</td></tr>
      <tr><td>Letão (Lete)</td><td>lv</td></tr>
      <tr><td>Limburguês (Limburger)</td><td>li</td></tr>
      <tr><td>Lingala</td><td>ln</td></tr>
      <tr><td>Lituano</td><td>lt</td></tr>
      <tr><td>Luba-Katanga</td><td>lu</td></tr>
      <tr><td>Luganda, Ganda</td><td>lg</td></tr>
      <tr><td>Luxemburguês</td><td>lb</td></tr>
      <tr><td>Manx</td><td>gv</td></tr>
      <tr><td>Macedônio</td><td>mk</td></tr>
      <tr><td>Malgaxe</td><td>mg</td></tr>
      <tr><td>Malaio</td><td>ms</td></tr>
      <tr><td>Malaiala</td><td>ml</td></tr>
      <tr><td>Maltês</td><td>mt</td></tr>
      <tr><td>Maori</td><td>mi</td></tr>
      <tr><td>Marata</td><td>mr</td></tr>
      <tr><td>Marshallês</td><td>mh</td></tr>
      <tr><td>Moldavo</td><td>mo</td></tr>
      <tr><td>Mongol</td><td>mn</td></tr>
      <tr><td>Nauruano</td><td>na</td></tr>
      <tr><td>Navajo</td><td>nv</td></tr>
      <tr><td>Ndonga</td><td>ng</td></tr>
      <tr><td>Ndebele do Norte</td><td>nd</td></tr>
      <tr><td>Nepalês</td><td>ne</td></tr>
      <tr><td>Norueguês</td><td>no</td></tr>
      <tr><td>Norueguês bokmål</td><td>nb</td></tr>
      <tr><td>Norueguês nynorsk</td><td>nn</td></tr>
      <tr><td>Nuosu</td><td>ii</td></tr>
      <tr><td>Occitano</td><td>oc</td></tr>
      <tr><td>Ojibwe</td><td>oj</td></tr>
      <tr><td>Antigo Eslavo Eclesiástico, Antigo Búlgaro</td><td>cu</td></tr>
      <tr><td>Oriá</td><td>or</td></tr>
      <tr><td>Oromo (Afaan Oromo)</td><td>om</td></tr>
      <tr><td>Osseta</td><td>os</td></tr>
      <tr><td>Páli</td><td>pi</td></tr>
      <tr><td>Pashto, Pushto</td><td>ps</td></tr>
      <tr><td>Persa (Farsi)</td><td>fa</td></tr>
      <tr><td>Polonês</td><td>pl</td></tr>
      <tr><td>Português</td><td>pt</td></tr>
      <tr><td>Panjabi (Oriental)</td><td>pa</td></tr>
      <tr><td>Quíchua</td><td>qu</td></tr>
      <tr><td>Romanche</td><td>rm</td></tr>
      <tr><td>Romeno</td><td>ro</td></tr>
      <tr><td>Russo</td><td>ru</td></tr>
      <tr><td>Sami</td><td>se</td></tr>
      <tr><td>Samoano</td><td>sm</td></tr>
      <tr><td>Sango</td><td>sg</td></tr>
      <tr><td>Sânscrito</td><td>sa</td></tr>
      <tr><td>Sérvio</td><td>sr</td></tr>
      <tr><td>Servo-croata</td><td>sh</td></tr>
      <tr><td>Sesotho</td><td>st</td></tr>
      <tr><td>Setswana</td><td>tn</td></tr>
      <tr><td>Shona</td><td>sn</td></tr>
      <tr><td>Yi de Sichuan</td><td>ii</td></tr>
      <tr><td>Sindi</td><td>sd</td></tr>
      <tr><td>Cingalês</td><td>si</td></tr>
      <tr><td>Siswati</td><td>ss</td></tr>
      <tr><td>Eslovaco</td><td>sk</td></tr>
      <tr><td>Esloveno</td><td>sl</td></tr>
      <tr><td>Somali</td><td>so</td></tr>
      <tr><td>Ndebele do Sul</td><td>nr</td></tr>
      <tr><td>Espanhol</td><td>es</td></tr>
      <tr><td>Sundanês</td><td>su</td></tr>
      <tr><td>Suaíli (Kiswahili)</td><td>sw</td></tr>
      <tr><td>Swati</td><td>ss</td></tr>
      <tr><td>Sueco</td><td>sv</td></tr>
      <tr><td>Tagalo</td><td>tl</td></tr>
      <tr><td>Taitiano</td><td>ty</td></tr>
      <tr><td>Tadjique</td><td>tg</td></tr>
      <tr><td>Tâmil</td><td>ta</td></tr>
      <tr><td>Tártaro</td><td>tt</td></tr>
      <tr><td>Telugu</td><td>te</td></tr>
      <tr><td>Tailandês</td><td>th</td></tr>
      <tr><td>Tibetano</td><td>bo</td></tr>
      <tr><td>Tigrínia</td><td>ti</td></tr>
      <tr><td>Tonganês</td><td>to</td></tr>
      <tr><td>Tsonga</td><td>ts</td></tr>
      <tr><td>Turco</td><td>tr</td></tr>
      <tr><td>Turcomeno</td><td>tk</td></tr>
      <tr><td>Twi</td><td>tw</td></tr>
      <tr><td>Uigur</td><td>ug</td></tr>
      <tr><td>Ucraniano</td><td>uk</td></tr>
      <tr><td>Urdu</td><td>ur</td></tr>
      <tr><td>Uzbeque</td><td>uz</td></tr>
      <tr><td>Venda</td><td>ve</td></tr>
      <tr><td>Vietnamita</td><td>vi</td></tr>
      <tr><td>Volapuque</td><td>vo</td></tr>
      <tr><td>Valão</td><td>wa</td></tr>
      <tr><td>Galês</td><td>cy</td></tr>
      <tr><td>Wolof</td><td>wo</td></tr>
      <tr><td>Frísio Ocidental</td><td>fy</td></tr>
      <tr><td>Xhosa</td><td>xh</td></tr>
      <tr><td>Iídiche</td><td>yi, ji</td></tr>
      <tr><td>Iorubá</td><td>yo</td></tr>
      <tr><td>Zhuang, Chuang</td><td>za</td></tr>
      <tr><td>Zulu</td><td>zu</td></tr>
    </tbody>
  </table>
</details>


---

### `<head>`
`<head>` contém **informações sobre a página web**, e não o conteúdo visível da página.

Pense nele como a **área dos bastidores** da página web.

Normalmente, ele contém:
- `<title></title>`: Título da página.
- `<meta>`: Informações da página (metadados).
- `<link>`: Arquivos CSS.
- `<script></script>`: Arquivos JavaScript.


---

### `<meta charset="UTF-8">`

`<meta charset="UTF-8">` define o conjunto de caracteres que será usado na sua página.

Em outras palavras, os caracteres que são aceitos.

---

### `<meta name="viewport" ...>`
`<meta name="viewport" content="width=device-width, initial-scale=1.0">` informa ao navegador como dimensionar a página web em diferentes dispositivos, especialmente celulares.

É como dizer "Ajuste esta página à tela do dispositivo e não aplique zoom in ou zoom out inicialmente".

`viewport` → Área visível de uma página web na sua tela.
`width=device-width` → Faz a largura da página corresponder à largura da tela do dispositivo.
`initial-scale=1.0` → Começa com o zoom normal (100%).

# Estrutura HTML Mais Básica

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Título da Página Aqui</title>
</head>
<body>
</body>
</html>
```


---

### `<body>`
`<body>` contém o **conteúdo visível da página web**.

Pense nele como o **palco principal**, onde fica tudo o que o usuário vê.

Exemplos:

- `<h1></h1>`: Títulos de 1 a 6; quanto maior o número, menor e menos importante o título.
- `<p></p>`: Parágrafos.
- `<img>`: Imagens.
- `<button></button>`: Botões.
- `<a></a>`: Links.
- `<form></form>`: Formulários.

```html
<body>
    <div>
        <h1>Primeiro Título</h1>
        <p>Olá em português!</p>

        <h2>Segundo Título</h2>
        <p>Hello in English!</p>

        <h3>Terceiro Título</h3>
        <p>ハーロー in Japanese</p>

        <h4>Quarto Título</h4>
        <p>Hola in Spanish</p>

        <h5>Quinto Título</h5>
        <p>Hallo in Dutch</p>

        <h6>Sexto Título</h6>
        <p>Salve in Latin</p>

		<!--
		  Exibe a imagem "my_image.jpg"
		  localizada dentro da pasta "img",
		  que está dentro da pasta "assets"

		  Onde "./" significa "a pasta atual" ou "comece aqui"
		-->
		<img src="./assets/img/my_image.jpg">

		<!-- A palavra "aqui!" agora é um link -->
		<p>Saiba mais sobre minha página <a href="./pages/about.html">aqui!</a></p>
    </div>

    <div>
	    <form>
		    <button>Clique aqui!</button>
	    </form>
	</div>
</body>
```

---

# Formatação de Texto

Agora estamos entrando na **semântica e formatação de texto** em HTML.

Pense nesses elementos como diferentes formas de marcar palavras em um documento. Alguns comunicam principalmente **aparência**, enquanto outros comunicam **significado**, e essa distinção é extremamente importante.

---

# Negrito

### `<b>`

A tag `<b>` significa **bold** (negrito) e deixa o texto visualmente **em negrito**.

>**Mentalidade**:
>>A `<b>` não diz necessariamente **por que** o texto é importante. Ela apenas chama a atenção para ele.

```html
<b>Fator-chave</b>
```

---

# Strong

### `<strong>`

A tag `<strong>` significa que o texto tem **grande importância**. Visualmente, ela produz o mesmo efeito da tag `<b>`, mas a **diferença importante está no significado**.

```html
<strong>⚠️ ATENÇÃO!</strong>
```

A tag `<b>` diz "destaque isto", enquanto a tag `<strong>` diz "esta informação é especialmente importante". Basicamente, a tag `<strong>` carrega valor **semântico** e **visual**.

---

# Itálico

### `<i>`

A tag `<i>` exibe o texto em **estilo itálico**.

```html
<i>Jogos</i>
```

A tag `<i>` costuma ser útil quando o texto é visual ou convencionalmente destacado, como um termo técnico, uma expressão estrangeira ou outra voz alternativa.

---

# Itálico Enfatizado

### `<em>`

Por outro lado, a tag `<em>` significa **ênfase**.

```html
<em>Realmente</em>
```

A tag é exibida visualmente em itálico, mas, assim como a `<strong>`, o importante é o **significado**, e não apenas a aparência. A tag `<i>` diz "este texto está sendo apresentado de forma diferente", enquanto a tag `<em>` diz "dê ênfase a esta palavra".

---

# Sublinhado

### `<u>`

A tag `<u>` representa texto com **sublinhado**.

```html
<u>Texto sublinhado</u>
```

---

# Marcado

### `<mark>`

A tag `<mark>` é como usar uma **caneta marca-texto** (um **marcador**).

```html
<mark>Palavra importante</mark>
```

---

# Excluído

### `<del>`

A tag `<del>` representa texto que foi **excluído ou removido**, também conhecido como efeito de texto riscado. Ele é exibido com uma linha atravessando o texto.

```html
<del>R$ 50</del>
```

---

# Inserido

### `<ins>`

A tag `<ins>` representa texto que foi **inserido ou adicionado**. Normalmente, ele é exibido com sublinhado.

```html
<ins>R$ 30</ins>
```

---

### `<sub>`

A tag `<sub>` significa **subscrito**. Pense em **subscrito** como um pequeno trecho de texto que fica **mais abaixo do que o texto normal**.

Um exemplo conhecido é a fórmula química "**H₂O**". Como você pode ver, o número `2` é menor e fica mais abaixo que o `H`. Ele nos diz que há **dois átomos de hidrogênio**.

No HTML, você cria isso com `<sub>`.

Veja o exemplo:

```html
H<sub>2</sub>O
```

---

### `<sup>`

A tag `<sup>` significa **sobrescrito**. Pense em **sobrescrito** como o oposto de subscrito (literalmente).

Em vez de mover o texto **para baixo**, ela move o texto **para cima**.

Um exemplo conhecido é o expoente matemático "**x²**". O `2` é menor e fica acima do `x`.

Aqui está um exemplo:

```html
x<sup>2</sup>
```

---

## A forma mais fácil de lembrar

Imagine que o texto normal está em pé sobre o **chão**:

```text
          SUP
           ↑

──────── texto normal ────────

           ↓
          SUB
```

Então:

- **`<sub>`** → **sub**scrito → vai para **baixo**

- **`<sup>`** → **sup**erscrito → vai para **cima**


### Lado a lado

```html
H<sub>2</sub>O
```

→ H₂O

```html
x<sup>2</sup>
```

→ x²

A ideia importante é que **ambos os elementos mudam a posição e o tamanho do texto em relação ao texto ao redor**. Eles não mudam o significado do texto por si só; são principalmente uma forma de exibir coisas como fórmulas químicas, potências matemáticas, marcadores de nota de rodapé e notações semelhantes.

---

# Multimídia

---

## Imagem

### `<img>`

Pense no elemento `<img>` como pendurar uma fotografia em uma parede.

A página web fornece o espaço, e o `src` (source, origem) informa ao navegador qual imagem buscar e exibir.

```html
<img src="./assets/img/my_image.jpg">
```

O navegador encontra o arquivo de imagem e o exibe na página web.

---

### `<img alt="">`

Este é um atributo de acessibilidade muito importante para as suas imagens.

Imagine mostrar uma fotografia para alguém em uma ligação telefônica. A pessoa não consegue ver a foto, então você descreve o que há nela.

É isso que o atributo `alt` faz! Ele fornece uma descrição em texto de uma imagem para pessoas que não conseguem vê-la, usando leitores de tela.

```html
<img alt="Uma imagem de um gato listrado." src="./assets/img/cat.jpg">
```

---

### `<img title>`

Imagine passar o mouse sobre uma fotografia e aparecer uma pequena descrição.

É isso que o atributo `title` faz.

```html
<img
	alt="Uma imagem de um gato listrado."
	title ="Gato Listrado"
	src="./assets/img/cat.jpg"
>
```

---

### `<img width="420" height="340">`

Use isso quando quiser ajustar o tamanho da imagem. Você pode usar os atributos `width` e `height` para isso.

```html
<img
	alt="Uma imagem de um gato listrado."
	title ="Gato Listrado"
	width="420" height="340"
	src="./assets/img/cat.jpg"
>
```

---

### `<img loading="lazy">`

O atributo `loading="lazy"` informa ao navegador para não se apressar em baixar uma imagem. Ele espera até que o usuário se aproxime do local onde ela aparecerá.

O navegador adia o carregamento da imagem até que ela esteja perto da área em que o usuário a verá.

```html
<img
	alt="Uma imagem de um gato listrado."
	title ="Gato Listrado"
	width="420" height="340"
	src="./assets/img/cat.jpg"
	loading="lazy"
>
```

---

## Vídeo

### `<video>`

A tag `<video>` é basicamente como adicionar uma tela de TV, e o `<source>` é o arquivo de vídeo que você quer que a TV reproduza.

O elemento `<video>` cria o player. O elemento `<source>` informa ao navegador qual vídeo carregar.

```html
<video>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>
```

---

### `<video controls>`

Basicamente, cria um player de vídeo e oferece ao usuário botões para controlá-lo.

```html
<video controls>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>
```

---

### `<video width="420" height="340">`

Imagine que você quer ajustar o tamanho do vídeo. Você pode usar os atributos `width` e `height` para isso.

```html
<video width="420" height="340" controls>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>
```

---

### `<video loop>`

Imagine que você está ouvindo sua música favorita em repetição. Quando chega ao fim, ela começa de novo automaticamente em vez de parar.

É exatamente isso que o atributo `loop` faz em um vídeo.

```html
<video width="420" height="340" controls loop>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>
```

---

### `<video muted>`

O vídeo é reproduzido normalmente, mas nenhum som é emitido. É para isso que se usa o atributo `muted`.

```html
<video width="420" height="340" controls loop muted>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>
```

---

### `<video autoplay>`

Esta tag informa ao navegador para começar a reproduzir o vídeo automaticamente assim que estiver pronto.

Alguns navegadores bloqueiam esse atributo, porque as pessoas poderiam abusar dele usando essa tag sem os controles para reproduzir anúncios (com ou sem som).

```html
<!-- Isto é aceitável -->
<video width="420" height="340" controls loop autoplay muted>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>

<!-- Isto não é aceitável -->
<video width="420" height="340" loop autoplay>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>

<!-- Isto também não é aceitável -->
<video width="420" height="340" loop autoplay muted>
	<source src="./assets/video/nature.mp4" type="video/mp4">
</video>
```

---

### `<video poster="thumbnail.jpg">`

Imagine ir ao cinema. Antes de o filme começar, a tela exibe uma imagem promocional ou o pôster do filme.

Quando o filme começa, essa imagem desaparece e o vídeo real ocupa o lugar dela.

É exatamente isso que o atributo `poster` faz.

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

## Áudio

### `<audio>`

```html
<audio>
	<source src="./assets/audio/course.mp3" type="audio/mpeg">
</audio>
```

---

### `<audio controls>`

Como `<audio>` também é uma tag multimídia, podemos usar alguns atributos que são compartilhados entre a tag `<video>` e os controles de `<audio>`.

Basicamente, assim como `video controls` cria um player de vídeo e oferece ao usuário botões para controlá-lo, `audio controls` cria um player de áudio.

```html
<audio controls>
	<source src="./assets/audio/course.mp3" type="audio/mpeg">
</audio>
```

---
### `<audio loop>`

Faz o áudio começar a tocar novamente automaticamente em vez de parar.


```html
<audio controls loop>
	<source src="./assets/audio/course.mp3" type="audio/mpeg">
</audio>
```

---

### `<audio muted>`

O áudio é reproduzido normalmente, mas nenhum som é emitido.

```html
<audio controls loop muted>
	<source src="./assets/audio/course.mp3" type="audio/mpeg">
</audio>
```

---

### `<audio autoplay>`

Esta tag informa ao navegador para começar a reproduzir o áudio automaticamente assim que estiver pronto.

```html
<audio controls loop autoplay muted>
	<source src="./assets/audio/course.mp3" type="audio/mpeg">
</audio>
```

---

# Listas

### `<ol>`
`<ol>` significa **ordered list** (lista ordenada). Em essência, ela quer dizer simplesmente:

> "Mostre estes itens em uma sequência específica"

Pense em uma receita. Aqui a ordem importa, e dentro da **lista ordenada** você precisa dos itens da lista, e para isso usamos o `<li>`, que significa **list item** (item de lista).

Exemplo:

```html
<h1>Você está aprendendo:</h1>
<ol>
	<li>Como essas etiquetas funcionam</li>
	<li>Atributos</li>
	<li>Tags de Autofechamento</li>
	<li>Tags Aninhadas</li>
	<li>Tags Semânticas</li>
	<li>Comentário</li>
	<li>DOCTYPE html</li>
	<li>Head</li>
	<li>Meta</li>
	<li>Body</li>
	<li>Lista Ordenada</li>
</ol>
```

Este código produzirá este resultado:

```markdown
1. Como essas etiquetas funcionam
2. Atributos
3. Tags de Autofechamento
4. Tags Aninhadas
5. Tags Semânticas
6. Comentário
7. DOCTYPE html
8. Head
9. Meta
10. Body
11. Lista Ordenada
```

Você também pode **aninhar tipos diferentes** de listas **com atributos diferentes** dentro de uma lista principal.

```html
<h1>Você está aprendendo:</h1>
<ol>
    <li>Como essas etiquetas funcionam</li>
    <li>Atributos</li>
    <li>Tags de Autofechamento</li>
    <li>Tags Aninhadas</li>
    <li>Tags Semânticas</li>
    <!-- Esta é uma Lista Ordenada aninhada -->
    <ol>
        <li>O problema que as Tags Semânticas resolvem</li>
    </ol>
    <!-- Esta é uma Lista Ordenada aninhada -->
    <li>Comentário</li>
    <li>DOCTYPE html</li>
    <li>Head</li>
    <li>Meta</li>
    <li>Body</li>
    <li>Lista Ordenada</li>
</ol>
```


---

### `<ul>`
`<ul>` significa **unordered list** (lista não ordenada). Ela é usada principalmente quando a ordem dos itens não importa. Funciona de forma semelhante à lista ordenada, mas sem numerar os itens.

Exemplo:

```html
<h1>Você deve explorar:</h1>
<ul>
	<li>Atributos das Tags de Lista</li>
</ul>
```

Que produzirá este resultado:

```markdown
Você deve explorar:

• Atributos das Tags de Lista
```


---

### Atributos de Lista Ordenada
#### `<ol type="A">`
Você pode usar o atributo `type` para mudar a numeração. Você pode usar diferentes opções para suas listas, como:
#### Para Lista Ordenada
- Numerais normais → `1`.
- Numerais romanos `i`, `I`.
- Letras do alfabeto → `a`, `A`.
#### Para Lista Não Ordenada
- Quadrado → `■`.
- Disco → `•`.
- Círculo → `○`.
- Nenhum → ` `.

Por exemplo:

```html
<h1>Você está aprendendo:</h1>
<ol type="A">
	<li>Como essas etiquetas funcionam</li>
	<li>Atributos</li>
</ol>
```

Isso produz:

```markdown
A. Como essas etiquetas funcionam
B. Atributos
```

---

#### `ol start="5"`
Você pode usar o atributo `start` para mudar o número inicial de uma lista ordenada. Você pode começar a lista a partir de um número específico, de um numeral romano ou de uma letra do alfabeto.

Exemplo:

```html
<h1>Você está aprendendo:</h1>
<ol start="5">
	<li>Como essas etiquetas funcionam</li>
	<li>Atributos</li>
</ol>
```

Resultado:

```markdown
5. Como essas etiquetas funcionam
6. Atributos
```

Outro exemplo:

```html
<h1>Você está aprendendo:</h1>
<ol start="d">
	<li>Como essas etiquetas funcionam</li>
	<li>Atributos</li>
</ol>
```

Resultado:

```markdown
d. Como essas etiquetas funcionam
e. Atributos
```

---

# Details e Summary

### `<details>`

Pense em uma seção recolhível em um site.

Você vê um título. Quando clica nele, informações adicionais se expandem abaixo. Clique de novo, e as informações desaparecem.

Na verdade, é exatamente isso que está sendo usado na seção [Navegação](#navegação) deste arquivo.

É uma combinação de uma tag `<details>` contendo um `<summary>` e uma lista não ordenada (`<ul>`), com itens de lista (`<li>`) e texto em negrito (`<b>`) para destacar certas partes.

`<details>` → `<summary>` → `<ul>` → `<li>` → `<b>`

```html
<details>
	<summary>NVIDIA GeForce RTX 5090</summary>
	<ul>
		<li><b>Arquitetura:</b> Blackwell (GPU GB202).</li>
		<li><b>Memória:</b> 32 GB GDDR7 em barramento de 512 bits.</li>
		<li><b>Computação:</b> 21.760 núcleos CUDA; núcleos Tensor de 5ª geração (3.352 AI TOPS, suporte a FP4), núcleos RT de 4ª geração.</li>
		<li><b>Clock:</b> 2,01 GHz base / 2,41 GHz boost.</li>
		<li><b>Energia e Interface:</b> 575W TGP (fonte recomendada de 1000W), PCIe 5.0.</li>
		<li><b>Recursos e Tela:</b> DLSS 4 (incluindo Multi Frame Generation), Reflex 2, codificação/decodificação AV1, 3x DisplayPort, 1x HDMI.</li>
	</ul>
</details>
```

---

### `<table>`
Pense em uma tabela como uma planilha, certo? A tabela é, na verdade, toda a grade.

Uma tabela é o contêiner que guarda informações relacionadas organizadas em linhas e colunas.

```html
<table>
</table>
```

---

### `<caption>`
É o título ou a descrição da tabela.

```html
<table>
	<caption>Plataformas de Jogos</caption>
</table>
```

___

### `<tr>`
`<tr>` significa **table row** (linha de tabela) e cria uma linha.

```html
<table>
	<caption>Plataformas de Jogos</caption>

	<tr>
	</tr>
</table>
```

---

### `<th>`
`<th>` significa **table head** (cabeçalho de tabela) e é basicamente uma célula que funciona como rótulo de uma coluna ou linha.

```html
<table>
	<caption>Plataformas de Jogos</caption>

	<tr>
		<th>Consoles</th>
		<th>Consoles Portáteis</th>
		<th>Computadores</th>
		<th>Notebooks</th>
		<th>Celulares</th>
	</tr>
</table>
```

---

### `<td>`
`<td>` significa **table data** (dados de tabela), que é uma informação comum dentro da tabela.

Exemplo:

```html
<table>
    <caption>Plataformas de Jogos</caption>

    <tr>
        <th>Consoles</th>
        <th>Portáteis</th>
        <th>Computador e Notebook</th>
    </tr>

    <tr>
        <td>Atari</td>
        <td>Nintendo Game Boy e Game Boy Pocket</td>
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
        <td>Nintendo DSi e DSi LL/XL</td>
        <td>GOG</td>
    </tr>

    <tr>
        <td>PlayStation 2</td>
        <td>Nintendo 3DS e 3DS LL/XL</td>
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
        <td>PSP Go e PSP-N1000</td>
        <td>itch.io</td>
    </tr>

    <tr>
        <td>Xbox Series S</td>
        <td>PSP Street e PSP-E1000</td>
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

Que produzirá este resultado:

```markdown
|                             Plataformas de Jogos                            |
| ------------- | ----------------------------------- | --------------------- |
|    Consoles   |             Portáteis               |  Computador e Notebook|
| ------------- | ----------------------------------- | --------------------- |
|     Atari     | Nintendo Game Boy e Game Boy Pocket |         Steam         |
|  Sega Genesis |        Nintendo Game Boy COLOR      |          EPIC         |
|  Sega Saturn  |             Nintendo DS             |     Ubisoft Connect   |
| PlayStation 1 |       Nintendo DSi e DSi LL/XL      |          GOG          |
| PlayStation 2 |       Nintendo 3DS e 3DS LL/XL      |       Battle.Net      |
| PlayStation 3 |            Nintendo 3DS             |       GOG Galaxy      |
| PlayStation 4 |           Nintendo Switch           |     Microsoft Store   |
| PlayStation 5 |          Nintendo Switch 2          |      Amazon Games     |
|     Xbox      |               PSP-1000              |         EA App        |
|   Xbox 360    |               PSP-2000              |    Rockstar Launcher  |
|   Xbox One    |               PSP-3000              |       Riot Client     |
| Xbox Series X |          PSP Go e PSP-N1000         |         itch.io       |
| Xbox Series S |        PSP Street e PSP-E1000       |       Humble Games    |
|               |              Steam Deck             |       Steam Verde     |
|               |               ROG Ally              |     Hydra Launcher    |
```

---

# Input

### `<input>`

Pense no `<input>` como um **espaço em branco ou controle que permite ao usuário fornecer informações**. Pense nele como **"preciso que o usuário forneça ou selecione algo"**.

```html
<input>
```

A tag `<input>` não é muito específica. Você diz a ela que tipo de controle quer usando `type`.

Por exemplo, esta cria um campo de texto:

```html
<input type="text">
```

Esta cria uma caixa de seleção (checkbox).

```html
<input type="checkbox">
```

E esta cria um botão de opção (radio button).

```html
<input type="radio">
```


---

# Input Type

### `<input type="">`

O atributo `type` informa ao navegador **que tipo de controle de entrada criar**.

Pense no `<input>` como uma máquina e no `type` como o **acessório que você coloca na máquina**.

Quando você troca o acessório, a máquina se comporta de forma diferente.

---

### `<input type="text">`

Esta é uma caixa de texto padrão que permite ao usuário digitar qualquer tipo de texto. Usamos para textos comuns, como **nomes, títulos, nomes de usuário** etc.

```html
<input type="text">
```

---

### `<input type="email">`

Este é, obviamente, um campo de e-mail. Com ele, o navegador sabe que o usuário deve digitar um **endereço de e-mail**.

```html
<input type="email">
```

---

### `<input type="tel">`

Isso pode não ser muito óbvio para as novas gerações, mas este é um campo de **número de telefone**.

```html
<input type="tel">
```

Por exemplo:

```text
(11) 91234-5678
```

O navegador trata o campo como destinado a números de telefone.

---

### `<input type="password">`

Este é um campo específico de senha.

```html
<input type="password">
```

Em vez de mostrar:

```text
minhasenha
```

O navegador exibe algo como:

```text
••••••••••
```

Importante:

> `Observação`: o campo de senha **oculta os caracteres na tela**. Por si só, ele não criptografa nem transmite a senha com segurança.

---

### `<input type="radio">`

Um botão de opção permite que o usuário escolha **uma opção dentre um grupo**.

>**Observação**: para que isso seja possível, eles precisam compartilhar o mesmo atributo `name`.

```html
<input type="radio" name="console" value="playstation">
PlayStation

<input type="radio" name="console" value="xbox">
Xbox

<input type="radio" name="console" value="nintendo">
Nintendo
```

---

### `<input type="checkbox">`

Uma caixa de seleção permite que o usuário **ative ou desative uma opção**.

> **Mentalidade**:
> > **Radio: escolha uma.**
> > **Checkbox: escolha nenhuma, uma ou várias.**

```html
<input type="checkbox">
```

Por exemplo:

```html
<input type="checkbox" name="newsletter">
Assinar newsletter
```

---

### `<input type="number">`

Para entrada numérica.

```html
<input type="number">
```

Você também pode especificar limites:

```html
<input type="number" min="1" max="100">
```


---

### `<input type="datetime-local">`

Cria um campo de data e hora combinado em um único campo, com calendário e relógio.

```html
<input type="datetime-local">
```

O navegador pode oferecer um seletor adequado de data e hora.

---

### `<input type="date">`

Cria um campo de data básico.

```html
<input type="date">
```

O navegador pode oferecer um seletor adequado de data.

---

### `<input type="submit">`

Cria um botão que envia o formulário.

```html
<input type="submit" value="Enviar">
```

Você também pode usar:

```html
<button type="submit">Enviar</button>
```


---

# Input Placeholder

### `<input placeholder="">`

Pense no placeholder como **um exemplo discreto escrito dentro de uma caixa vazia**.

>**Mentalidade**:
>**Placeholder é uma dica.**

```html
<input type="text" placeholder="Digite seu nome">
```

Assim que o usuário começa a digitar, o placeholder desaparece.

Por exemplo:

```html
<input
    type="email"
    placeholder="seu_email@provedor.com"
>
```

A distinção importante é entender que o placeholder **não é o valor real**.

---

# Nomes de Input

### `<input name="">`

Pense no `name` como **a etiqueta presa a uma bagagem**.

Quando o formulário é enviado, o servidor precisa saber o que cada informação representa. Um input sem um `name` útil geralmente não contribui com seu valor no envio normal do formulário.

>**Mentalidade**:
> **`name` dá ao dado enviado o seu identificador.**

```html
<input type="text" name="username">
```

Se o usuário digitar:

```text
vangawa
```

Os dados enviados podem ser entendidos conceitualmente assim:

```javascript
username = "vangawa"
```

Outro exemplo:

```html
<input type="email" name="email">
```

Pode produzir:

```javascript
email = "vangawa@provedor.com"
```

---

# Label

### `<label>`

Um label informa ao usuário **para que serve um input**.

Em vez de:

```html
<input type="text">
```

Você pode usar o label para dar ao usuário uma dica sobre a finalidade do campo:

```html
<label>Nome Completo</label>
<input type="text">
```

---

# Vinculando Labels a Inputs Usando IDs

Você pode conectar um `<label>` a um input específico usando:

- `id` no input.
- `for` no label.

Exemplo:

```html
<label for="username">Nome de usuário</label>

<input
    type="text"
    id="username"
    name="username"
>
```

A conexão é:

```text
O "for" do label se conecta a
	    ↓
O "id" do input
```

O que equivale a dizer:

```text
for="username"
       =
id="username"
```

Pense nisso como dar a dois objetos o **mesmo cartão de identificação**.

Seu navegador entende literalmente: "Ahh, entendi! Este label pertence àquele input!"

Isso é especialmente útil para acessibilidade. Também significa que clicar no label pode ativar ou focar o input associado.

---

# Valores de Input

### `<input value="">`

O atributo `value` representa o **valor real associado ao input**.

Por exemplo:

```html
<input type="text" value="Vangawa">
```

Para um botão de opção:

```html
<input
    type="radio"
    name="console"
    value="playstation"
>
```

Se esse botão de opção estiver selecionado, o valor enviado será:

```javascript
console = "playstation"
```

O que basicamente se traduz em:

- **`name` → Como se chama esta informação?**
- **`value` → Qual é a informação?**

---

# Input Required

### `<input required>`

O atributo `required` significa literalmente

> "**O usuário deve fornecer isto antes de enviar o formulário**".

Por exemplo:

```html
<input
    type="text"
    name="username"
    required
>
```

Se o usuário deixar o campo vazio e tentar enviar, o navegador pode interromper o envio e pedir que ele preencha o campo.

Pense em um formulário de papel em que algumas caixas têm um grande `*` ou um rótulo dizendo `OBRIGATÓRIO`.

Você pode simplesmente marcá-las. Não precisa dar um valor; a presença do atributo basta.

```html
<input required>
```

---

# Input Checked

### `<input checked>`

O atributo `checked` se aplica a inputs como **caixas de seleção** e **botões de opção**.

>**Mentalidade**:
> **"Comece com esta opção selecionada"**.

Então, para criar esta caixa de seleção, basta definir seu `type` como `checkbox` e adicionar o atributo `checked`:

```html
<input type="checkbox" checked>
```

Isso faz com que ela comece marcada assim:

```text
☑
```

Botão de opção:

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

Pense na tag `<select>` como um **menu suspenso**.

Em vez de dar ao usuário uma caixa onde ele pode digitar qualquer coisa, você oferece uma lista de opções (geralmente chamamos isso de `menu suspenso`).

```html
<select>
</select>
```

Dentro do `<select>`, você adiciona opções usando a tag `<option>`.

---

### `<option>`

A tag `<option>` é **uma opção dentro do menu suspenso**.

>**Mentalidade**:
>> O **`select` é o menu.**
>>E o **`option` é um item do menu.**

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

O atributo `selected` significa **"comece com esta opção escolhida"**.

>**Mentalidade**:
>>O atributo **`selected` é a escolha padrão.**

```html
<select>
    <option>PlayStation</option>
    <option>Xbox</option>
    <option selected>Nintendo</option>
</select>
```

Isso fará o menu suspenso começar com `Nintendo` selecionado.

---

# Option `disabled`

### `<option disabled>`

O atributo `disabled` significa "esta opção existe, mas o usuário não pode escolhê-la".

>**Mentalidade**:
>> O atributo **`disabled` torna a opção visível, mas indisponível.**

```html
<select>
    <option>PlayStation</option>
    <option>Xbox</option>
    <option disabled>Em breve</option>
</select>
```

O usuário consegue ver que `Em breve` existe, mas não pode selecioná-la.

---

# Option `value`

### `<option value>`

O texto visível e o valor enviado não precisam ser iguais.

>**Mentalidade**:
>>**O texto é o que o ser humano vê.**
>> O atributo **`value` é o que o formulário envia para o back-end.**

```html
<select name="console">
    <option value="ps5">PlayStation 5</option>
    <option value="xbox-series-x">Xbox Series X</option>
    <option value="switch-2">Nintendo Switch 2</option>
</select>
```

Se o usuário escolher PlayStation 5, a informação enviada ao back-end pode ser:

```javascript
console = "ps5"
```


---

### `<form>`

Pense em um formulário como uma **ficha de inscrição em papel**.

Você tem vários espaços em branco onde alguém pode informar dados, marcar caixas, escolher opções e então enviar tudo.

No HTML, `<form>` é o **contêiner que guarda todos esses controles**.

```html
<form>
</form>
```

Por exemplo:

```html
<form>
    <label>Nome:</label>
    <input type="text">

    <button>Enviar</button>
</form>
```

A ideia central é:

> **`<form>` agrupa os inputs para que as informações deles possam ser enviadas depois como um único conjunto de dados.**

---

# Atributo Action do Form

### `<form action="/register">`

O atributo `action` é como um **endereço de e-mail** quando você quer enviar um e-mail. Você preenche um formulário, e então o navegador precisa saber **para onde enviar os dados preenchidos**:

> "Para onde devo enviar estas informações?"

E é exatamente isso que o `action` faz. Ele informa ao navegador **para onde enviar os dados do formulário**, assim como um endereço de e-mail informa ao serviço de e-mail para onde enviar uma mensagem.

```html
<form action="/register">
</form>
```

Quando o formulário é enviado, o navegador envia os dados do formulário para:

```text
/register
```

Um exemplo mais realista:

```html
<form action="/register">
    <input type="text" name="username">
    <button type="submit">Cadastrar</button>
</form>
```

Em resumo, entenda o `action` como **"para onde os dados do formulário devem ir?"**.

---

# Atributo Method do Form

### `method`

O atributo `method` informa ao navegador **como enviar as informações**.

Os dois métodos que você verá com mais frequência são:

- `GET`
- `POST`

Pense em enviar um pacote. Tudo bem, talvez você não faça isso com muita frequência hoje em dia, mas eu moro no Japão, e lá ainda fazemos isso muito.

**`GET`** é mais ou menos como colocar as informações **do lado de fora do pacote**, onde elas passam a fazer parte da URL.

**`POST`** é mais ou menos como colocar as informações **dentro do pacote**.

---

### `<form action="/search" method="get">`

```html
<form action="/search" method="get">
    <input type="text" placeholder="O que você tem em mente?" name="query">
    <button type="submit">Pesquisar</button>
</form>
```

Se você pesquisar por:

```text
A Arte de Estar Certo
```

A URL pode se tornar:

```text
/search?query=a+arte+de+estar+certo
```

`GET` é comumente usado para coisas como **pesquisar ou solicitar informações**.

---

### `<form action="/register" method="post">`

```html
<form action="/register" method="post">
    <input type="text" placeholder="super_usuario" name="username">
    <button type="submit">Cadastrar</button>
</form>
```

Os dados são enviados no corpo da requisição, e não adicionados à URL.

`POST` é comumente usado quando você está **enviando informações para serem processadas**, como ao criar uma conta.

---

# Atributo Target do Form

### `<form action="/search" method="get" target="_blank">`

O atributo `target` informa ao navegador **onde abrir a resposta** depois que o formulário for enviado.

É literalmente como dizer:

> "Quando eu enviar este formulário, onde devo exibir a resposta?"

Por exemplo:

```html
<form action="/search" method="get" target="_blank">
    <input type="text" name="query">
    <button type="submit">Pesquisar</button>
</form>
```

`_blank` informa ao navegador para abrir o resultado em uma **nova aba/janela**.

Valores comuns incluem:
- `target="_self"`: Abre o resultado no contexto de navegação atual.
- `target="_blank"`: Abre em um novo contexto de navegação, geralmente uma nova aba.

---

# Autocomplete do Form

### `<form autocomplete="on">`

Pense no autocomplete como um **assistente prestativo que lembra do que você costuma digitar**, com base nas informações guardadas em cache no seu navegador.

Por exemplo, quando um site pede seu e-mail, se o seu navegador tiver informações em cache porque você não está usando o modo `-InPrivate` ou `-incógnito`, ele pode já saber seu endereço de e-mail e oferecer para preenchê-lo automaticamente.

Você pode ativar o autocomplete definindo `autocomplete="on"`, ou desativá-lo definindo `autocomplete="off"`.

```html
<form autocomplete="on">
</form>
```

```html
<form autocomplete="off">
</form>
```

Você também pode informar ao navegador que tipo de informação um input espera:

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

## Listas de Dados de Input

### `<datalist>`

Imagine digitar o nome de um carro no Google.

Conforme você digita, sugestões aparecem embaixo da caixa de pesquisa. Você pode escolher uma das sugestões ou ignorá-las e digitar o que quiser.

É basicamente isso que o `<datalist>` faz. É como um select, mas vinculado a um input.

Duas partes importantes! O `<input list="cars">` informa ao input qual lista de sugestões usar.

O `<datalist id="cars">` cria a lista de sugestões disponíveis.

O atributo `list` e o `id` precisam coincidir!

```html
<input list="cars" name="cars" placeholder="Digite o nome de um carro">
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

# Créditos

| [<img src="https://github.com/sdkitagawa.png?size=50" width=50><br /><sub>@sdkitagawa</sub>](https://github.com/sdkitagawa) |
| :---: |
