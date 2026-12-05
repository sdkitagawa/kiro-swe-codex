## HTML Introduction

**Translations**

- [EN-US](./html_introduction.md)
- [PT-BR](./pt_br/html_introducao.md)

## Navigation

<details>
<summary><b>Menu</b></summary>
<ul>
    <li><a href="#what-is-html">What is HTML</a></li>
    <li><a href="#how-these-labels-work">How these labels work?</a></li>
    <ul>
        <li><a href="#attributes">Attributes</a></li>
        <li><a href="#self-closing-tags">Self-Closing Tags</a></li>
        <li><a href="#nesting-tags">Nesting Tags</a></li>
        <li><a href="#semantic-tags">Semantic Tags</a></li>
        <ul>
            <li><a href="#the-problem-semantic-tags-solve">The problem Semantic Tags solve</a></li>
            <li><a href="#samples">Samples</a></li>
        </ul>
    </ul>
</ul>
</details>

## What is HTML

HTML stands for **HyperText Markup Language** and it isn't really a programming language.

Basically it is a way for you to label and organize content so the browser knows what it is.

The easiest way to understand an HTML tag is to think about **labels on boxes**.

Imagine you have a pile of things:

- A title.
- A paragraph.
- A picture.
- A video.
- An audio.
- A button.
- A link.

---

## How these labels work?

First these labels are called tags and a tag tells the browser what something is. You can also think of tags as containers.

The **`<h1>`** tells the browser:

> "This is the main heading."

And **`</h1>`** tells it:

> "The heading ends here."

```html
<h1>This my first Heading</h1>
 ↑                         ↑
start                     end
```

The same is also true for paragraphs:

```html
<p>This is my paragraph</p>
 ↑                       ↑
start                   end
```

```md
                     ┌──────────────────────┐
                     │ This is my paragraph │
                     └──────────────────────┘
                                ↑
                               <p>
"Hey browser, this is the "container" I created for a paragraph"
```

---

### Attributes

Sometimes have extra information and we call those `attributes`.

```html
<a href="https://google.com">Visit Google</a>
```

Let's break it down:

```md
<a             → What it is: An Anchor link
href="..."     → Where the link goes (href stand for Hyper Reference)
Visit Google   → What the user sees
</a>           → End of the link

```

---

### Self-Closing Tags

Some tags don't need a closing tag because they are `self-closing tags`.

```html
<img src="my_image.jpg">
```
```jsx
<img src="my_image.jpg" />
```

Let's break it down again:

```md
<img           → What it is: Image loader
src="..."      → Where the image is being loaded from (src stand for Source)
>              → Self-Closing tag

Or following the HTMX and JSX format:

/>             → Self-Closing tag
```

---

### Nesting Tags

Tags can go inside other tags and this is where HTML starts becoming more "powerful".

```html
<div>
  <h1>This my first Heading</h1>
  <p>This is my paragraph</p>
  <a href="https://google.com">Visit Google</a>
  <img src="my_image.jpg">
  <button>Click me</button>
</div>
```

A **div** (`division`) is an invisible container for you to nest things in. Here's a visual representation of how it looks like for your browser, even though for it produces zero visual representation.

```md
┌────────────────────────────────────────┐
│ div                                    │
│                                        │
│   ┌────────────────────────────────┐   │
│   │ h1: This my first Heading      │   │
│   └────────────────────────────────┘   │
│                                        │
│   ┌───────────────────────────────┐    │
│   │ p: This is my paragraph       │    │
│   └───────────────────────────────┘    │
│                                        │
│   ┌───────────────────────────────┐    │
│   │ a: Visit Google               │    │
│   └───────────────────────────────┘    │
│                                        │
│   ┌───────────────────────────────┐    │
│   │ img: my_image.jpg             │    │
│   └───────────────────────────────┘    │
│                                        │
│   ┌────────────────────────────────┐   │
│   │ button: Click me               │   │
│   └────────────────────────────────┘   │
└────────────────────────────────────────┘
```

---

### Semantic Tags

The simplest way to understand semantic tags is to imagine being in a place you're unfamiliar with, with labels on all the doors. This means you can see that they're there, but they don't actually do anything other than give you a hint about what each room is for.

```html
<!-- Header is a semantic tag -->
<header>
  <h1>This is my first Heading</h1>

<!-- Nav is a semantic tag -->
  <nav>
    <a href="https://google.com">Visit Google</a>
    <a href="page/about.html">About Me</a>
  </nav>
</header>

<!-- Main is a semantic tag -->
<main>
  <p>This is my paragraph</p>
  <img src="my_image.jpg">
  <button>Click me</button>
</main>
```

---

### The problem Semantic Tags solve

Suppose you build a webpage like this:

```html
<div>
  <h1>This is my first Heading</h1>
  <div>
    <a href="https://google.com">Visit Google</a>
    <a href="page/about.html">About Me</a>
  </div>
  <p>This is my paragraph</p>
</div>
```

A browser can display this, but there's a problem, **everything is just a `<div>`.**

It's like building a house where every room is simply called **“Room.”**

Now compare it with:

```html
<header>
  <h1>This is my first Heading</h1>
  <nav>
    <a href="https://google.com">Visit Google</a>
    <a href="page/about.html">About Me</a>
  </nav>
</header>

<main>
  <p>This is my paragraph</p>
</main>
```

And now things make much more sense and are much more semantic because the structure communicates meaning:

```md
<header>
    ↓
"This is the top/header area."

<nav>
    ↓
"This contains navigation."

<main>
    ↓
"This is the main content."

<p>
    ↓
"This is a paragraph."

```

---

### Samples

<table>
        <td>
            <img src="./assets/images/non_semantic_html.png">
        </td>
        <td>
            <img src="./assets/images/semantic_html_01.png">
        </td>
        <td>
            <img src="./assets/images/semantic_html_02.png">
        </td>
</table>

---

[**➔ Proceed to HTML Must Know**](html_must_know.md).
# Credits

| [<img src="https://github.com/sdkitagawa.png?size=50" width=50><br /><sub>@sdkitagawa</sub>](https://github.com/sdkitagawa) |
| :---: |
