## Introdução ao HTML

**Traduções**

- [EN-US](./../html_introduction.md)
- [PT-BR](./html_introducao.md)

## Navegação

<details>
<summary><b>Menu</b></summary>
<ul>
    <li><a href="#what-is-html">O que é HTML</a></li>
    <li><a href="#how-these-labels-work">Como essas etiquetas funcionam?</a></li>
    <ul>
        <li><a href="#attributes">Atributos</a></li>
        <li><a href="#self-closing-tags">Tags de Autofechamento</a></li>
        <li><a href="#nesting-tags">Tags Aninhadas</a></li>
        <li><a href="#semantic-tags">Tags Semânticas</a></li>
        <ul>
            <li><a href="#the-problem-semantic-tags-solve">O problema que as Tags Semânticas resolvem</a></li>
            <li><a href="#samples">Exemplos</a></li>
        </ul>
    </ul>
</ul>
</details>

## O que é HTML

HTML significa **HyperText Markup Language** (Linguagem de Marcação de Hipertexto) e, na verdade, não é uma linguagem de programação.

Basicamente, é uma forma de você rotular e organizar o conteúdo para que o navegador saiba o que ele é.

A maneira mais fácil de entender uma tag HTML é pensar em **etiquetas em caixas**.

Imagine que você tem uma pilha de coisas:

- Um título.
- Um parágrafo.
- Uma imagem.
- Um vídeo.
- Um áudio.
- Um botão.
- Um link.

---

## Como essas etiquetas funcionam?

Primeiro, essas etiquetas são chamadas de tags, e uma tag diz ao navegador o que é algo. Você também pode pensar nas tags como contêineres.

A **`<h1>`** diz ao navegador:

> "Este é o título principal."

E a **`</h1>`** diz:

> "O título termina aqui."

```html
<h1>Este é meu primeiro título</h1>
 ↑                              ↑
início                         fim
```

O mesmo vale para parágrafos:

```html
<p>Este é meu parágrafo</p>
 ↑                       ↑
início                  fim
```

```md
                     ┌──────────────────────┐
                     │ Este é meu parágrafo │
                     └──────────────────────┘
                                ↑
                               <p>
"Ei, navegador, este é o "contêiner" que criei para um parágrafo"
```

---

### Atributos

Às vezes, as tags têm informações extras, e chamamos essas informações de `atributos`.

```html
<a href="https://google.com">Acesse o Google</a>
```

Vamos destrinchar:

```md
<a             → O que é: um link âncora
href="..."     → Para onde o link leva (href vem de Hyper Reference, referência de hipertexto)
Acesse o Google → O que o usuário vê
</a>           → Fim do link

```

---

### Tags de Autofechamento

Algumas tags não precisam de uma tag de fechamento porque são `tags de autofechamento`.

```html
<img src="minha_imagem.jpg">
```
```jsx
<img src="minha_imagem.jpg" />
```

Vamos destrinchar novamente:

```md
<img           → O que é: carregador de imagem
src="..."      → De onde a imagem é carregada (src vem de Source, origem)
>              → Tag de autofechamento

Ou seguindo o formato HTMX e JSX:

/>             → Tag de autofechamento
```

---

### Tags Aninhadas

Tags podem ficar dentro de outras tags, e é aqui que o HTML começa a ficar mais "poderoso".

```html
<div>
  <h1>Este é meu primeiro título</h1>
  <p>Este é meu parágrafo</p>
  <a href="https://google.com">Acesse o Google</a>
  <img src="minha_imagem.jpg">
  <button>Clique aqui</button>
</div>
```

Uma **div** (`division`, divisão) é um contêiner invisível onde você aninha coisas. Veja uma representação visual de como o navegador a enxerga, embora ela não produza nenhuma representação visual.

```md
┌────────────────────────────────────────┐
│ div                                    │
│                                        │
│   ┌────────────────────────────────┐   │
│   │ h1: Este é meu primeiro título │   │
│   └────────────────────────────────┘   │
│                                        │
│   ┌───────────────────────────────┐    │
│   │ p: Este é meu parágrafo       │    │
│   └───────────────────────────────┘    │
│                                        │
│   ┌───────────────────────────────┐    │
│   │ a: Acesse o Google            │    │
│   └───────────────────────────────┘    │
│                                        │
│   ┌───────────────────────────────┐    │
│   │ img: minha_imagem.jpg         │    │
│   └───────────────────────────────┘    │
│                                        │
│   ┌────────────────────────────────┐   │
│   │ button: Clique aqui            │   │
│   └────────────────────────────────┘   │
└────────────────────────────────────────┘
```

---

### Tags Semânticas

A forma mais simples de entender tags semânticas é imaginar que você está em um lugar desconhecido, com placas em todas as portas. Você pode ver que elas existem, mas elas não fazem nada além de dar uma dica sobre a finalidade de cada cômodo.

```html
<!-- Header é uma tag semântica -->
<header>
  <h1>Este é meu primeiro título</h1>

<!-- Nav é uma tag semântica -->
  <nav>
    <a href="https://google.com">Acesse o Google</a>
    <a href="page/about.html">Sobre mim</a>
  </nav>
</header>

<!-- Main é uma tag semântica -->
<main>
  <p>Este é meu parágrafo</p>
  <img src="minha_imagem.jpg">
  <button>Clique aqui</button>
</main>
```

---

### O problema que as Tags Semânticas resolvem

Suponha que você construa uma página web assim:

```html
<div>
  <h1>Este é meu primeiro título</h1>
  <div>
    <a href="https://google.com">Acesse o Google</a>
    <a href="page/about.html">Sobre mim</a>
  </div>
  <p>Este é meu parágrafo</p>
</div>
```

O navegador consegue exibir isso, mas há um problema: **tudo é apenas uma `<div>`.**

É como construir uma casa em que todos os cômodos se chamam simplesmente **"Cômodo"**.

Agora compare com:

```html
<header>
  <h1>Este é meu primeiro título</h1>
  <nav>
    <a href="https://google.com">Acesse o Google</a>
    <a href="page/about.html">Sobre mim</a>
  </nav>
</header>

<main>
  <p>Este é meu parágrafo</p>
</main>
```

E agora tudo faz muito mais sentido e é muito mais semântico, porque a estrutura comunica o significado:

```md
<header>
    ↓
"Esta é a área do topo/cabeçalho."

<nav>
    ↓
"Esta parte contém a navegação."

<main>
    ↓
"Este é o conteúdo principal."

<p>
    ↓
"Este é um parágrafo."

```

---

### Exemplos

<table>
        <td>
            <img src="./../assets/images/non_semantic_html.png">
        </td>
        <td>
            <img src="./../assets/images/semantic_html_01.png">
        </td>
        <td>
            <img src="./../assets/images/semantic_html_02.png">
        </td>
</table>

---

[**➔ Continue para HTML Must Know**](html_must_know.md).
# Créditos

| [<img src="https://github.com/sdkitagawa.png?size=50" width=50><br /><sub>@sdkitagawa</sub>](https://github.com/sdkitagawa) |
| :---: |
