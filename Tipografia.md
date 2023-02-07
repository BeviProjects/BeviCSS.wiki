Toda a estrutura para tipografia estão bem definidas conforme as escolhas de design pensadas.

<br/>
<br/>

## Família de fonte
Por padrão a Bevi utiliza da fonte **Nunito** apenas, tanto para títulos quanto para fontes, então o BeviCSS manterá a fonte por padrão, porém tem a possibilidade de trocar de fonte pelo [Painel de controle](https://github.com/BeviProjects/BeviCSS/wiki/Painel-de-controle#font-family)

<br/>
<br/>

## Headings

### Tamanhos
Os headings são estilos de títulos já existentes no HTML, são representados por `<h.../>` e são divididos em até 6 tamanhos diferentes. Com o BeviCSS os tamanhos são diferentes do padrão do HTML. São eles:

| Tag | PX | EM |
| --- | --- | --- |
| &#60;h1&#62; | 40px | 2.5em |
| &#60;h2&#62; | 32px | 2em |
| &#60;h3&#62; | 24px | 1.5em |
| &#60;h4&#62; | 20px | 1.25em |
| &#60;h5&#62; | 16px | 1em |
| &#60;h6&#62; | 12px | 0.75em |

<br/>

### Classes
Caso desejar aplicar o tamanho de um heading em outro, é possível utilizar também as classes pré-definidas, são elas:

| Variáveis | PX | EM |
| --- | --- | --- |
| --bv-heading-01 | 40px | 2.5em |
| --bv-heading-02 | 32px | 2em |
| --bv-heading-03 | 24px | 1.5em |
| --bv-heading-04 | 20px | 1.25em |
| --bv-heading-05 | 16px | 1em |
| --bv-heading-06 | 12px | 0.75em |

<br/>

### Como utilizar

```html
<h4 class="heading-01">Título</h4>
```

<br/>
<br/>

## Display
As fontes display tem como foco criar textos com tamanhos maiores que o convencional, e são definidos com a função `clamp()` do css para não ter conflito com tamanhos de telas difentes.

### Tamanhos
Assim como os headings os display possuem seus respectivos tamanhos, são eles:

| Variável | Valor |
| --- | --- |
| --bv-display-sm | 4.5em |
| --bv-display-md | clamp(4.5em, 5vw, 6em) |
| --bv-display-lg | clamp(6em, 10vw, 12em) |

<br/>

### Como utilizar

```html
<h1 class="display-lg">Título</h1>
```

<br/>
<br/>

## Título

### Tamanhos
Assim como os headings os títulos possuem seus respectivos tamanhos, são eles:

| Variável | PX | EM |
| --- | --- | --- |
| --bv-title-sm | 24px | 1.5em |
| --bv-title-md | 32px | 2em |
| --bv-title-lg | 40px | 2.5em |

<br/>

### Como utilizar

```html
<h3 class="title-md">Título</h3>
```

<br/>
<br/>

## Texto
As configurações de texto são responsáveis por todas as tags de texto disponíveis no HTML

### Tamanhos
Assim como os headings os textos possuem seus respectivos tamanhos, são eles:

| Variável | PX | EM |
| --- | --- | --- |
| --bv-text-xs | 10px | 0.625rem |
| --bv-text-sm | 12px | 0.75rem |
| --bv-text-md | 16px | 1em |
| --bv-text-lg | 20px | 1.25em |
| --bv-text-xl | 24px | 1.5em |

<br/>

### Como utilizar
Diferente das outras classes de tipografia, os tamanhos de texto são especificados pela propriedade css `font-size`, então para aplicar deve definir que é o font size junto com o tamanho desejado dessa forma:

```html
<p class="font-size-lg">Texto</p>
```

<br/>
<br/>

## Block Content
Um block de conteúdo para textos longos, com divisão de parágrafos ajustável.

### Tamanhos
Assim como os headings os textos possuem seus respectivos tamanhos, são eles:

| Classes | PX | REM |
| --- | --- | --- |
| .sm | 8px | 0.5rem |
| .md | 16px | 1rem |
| .lg | 24px | 1.5rem |

<br/>

### Como utilizar
É preciso definir que seu elemento é um `block-content`, em seguida o tamanho que deseja para espaçar os conteúdos dentro dele.

```html
<div class="block-content md">
  <p>Lorem, ipsum dolor sit amet consectetur adipisicing elit.</p>
  <p>Id iste reiciendis laudantium quia tempora sunt dolor debitis et?</p>
  <p>Sapiente nam tenetur dolores magnam adipisci, doloribus eaque cupiditate corporis natus voluptates!</p>
</div>
```

**Ps:** Caso queira algum outro tamanho de espaçamento, é possível combinar com a propriedade `gap` presente na estrutura de GAP.

<br/>
<br/>

## Auxiliares
Essas são classes que auxiliam no desenvolvimento de páginas, trazendo mais atributos css de utilidade.

### text-align

| Classes | Valores |
| --- | --- |
| .text-align | left |
| .text-align | right |
| .text-align | center |
| .text-align | justify |

**Como utilizar:**
```html
<p class="text-align-center">Texto</p>
```

<br/>

### text-transform

| Classes | Valores |
| --- | --- |
| .text-transform | none |
| .text-transform | capitalize |
| .text-transform | uppercase |
| .text-transform | lowercase |
| .text-transform | full-width |
| .text-transform | full-size-kana |

**Como utilizar:**
```html
<p class="text-tranform-uppercase">Texto</p>
```

<br/>

### text-decoration

| Classes | Valores |
| --- | --- |
| .text-transform | none |
| .text-transform | capitalize |
| .text-transform | uppercase |
| .text-transform | lowercase |
| .text-transform | full-width |
| .text-transform | full-size-kana |

**Como utilizar:**
```html
<p class="text-tranform-uppercase">Texto</p>
```

<br/>

### font-weight

| Classes | Valores |
| --- | --- |
| .font-weight | 200 _ou_ extra-light |
| .font-weight | 300 _ou_ light |
| .font-weight | 400 _ou_ regular |
| .font-weight | 500 _ou_ medium |
| .font-weight | 600 _ou_ semi-bold |
| .font-weight | 700 _ou_ bold |
| .font-weight | 800 _ou_ extra-bold |
| .font-weight | 900 _ou_ black |
| .font-weight | 1000 _ou_ weight |

**Como utilizar:**
```html
<p class="font-weight-700">Texto</p>
<!-- Ou -->
<p class="font-weight-bold">Texto</p>
```

<br/>

### font-style

| Classes | Valores |
| --- | --- |
| .font-style | normal |
| .font-style | italic |
| .font-style | oblique |

**Como utilizar:**
```html
<p class="font-style-italic">Texto</p>
```

<br/>

### line-height

| Classes | Valores |
| --- | --- |
| .line-height-normal | 1.4 |
| .line-height-none | 1 |

**Como utilizar:**
```html
<p class="line-height-none">Texto</p>
```