Toda a estrutura para tipografia estão bem definidas conforme as escolhas de design pensadas.

<br/>
<br/>

## Fonte

### Variáveis
Por padrão a Bevi utiliza da fonte Nunito apenas, tanto para títulos quanto para fontes, então o BeviCSS manterá a fonte por padrão, porém tem a possibilidade de trocar de fonte pelo [Painel de controle](https://github.com/BeviProjects/BeviCSS/wiki/Painel-de-controle#font-family)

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


