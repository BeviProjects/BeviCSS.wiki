Flexbox é um grupo de atributos css que funcionam de forma conjunta para auxiliar no alinhamento de conteúdo em tela.

<br/>
<br/>

## Display
Para tornar o elemento html flexível, é preciso definir como seu `display` dessa forma:

```html
<div class="ds-flex">
  <div class="box"></div>
  <div class="box"></div>
  <div class="box"></div>
</div>
```

### Variações
| Classe | Função |
| --- | --- |
| .ds-flex | aplica `display: flex` |
| .ds-flex-center | aplica `display: flex` e centraliza todo o conteúdo |
| .ds-inline-flex | aplica `display: inline-flex` |
| .ds-inline-flex-center | aplica `display: inline-flex` e centraliza todo o conteúdo |

### Responsivo
Todos as classes de display possuem variações para responsividade, caso queira saber como usar é só acessar: [Classes responsivas](https://github.com/BeviProjects/BeviCSS/wiki/Responsivo#classes).

<br/>
<br/>

## Flow
Para o alinhamento do conteúdo, é possível definir a sua direção, e se é desejado quebra ou não caso seja necessário dessa forma:

```html
<div class="ds-flex flow-col-nw">
  <div class="box"></div>
  <div class="box"></div>
  <div class="box"></div>
</div>
```

### Variações
| Classe | Valor |
| --- | --- |
| .flow-row-wr | row wrap |
| .flow-row-nw | row nowrap |
| .flow-row-reverse-wr | row-reverse wrap |
| .flow-row-reverse-nw | row-reverse nowrap |
| .flow-col-wr | column wrap |
| .flow-col-nw | column nowrap |
| .flow-col-reverse-wr | column-reverse wrap |
| .flow-col-reverse-nw | column-reverse nowrap |

### Responsivo
Todos as classes de flow possuem variações para responsividade, caso queira saber como usar é só acessar: [Classes responsivas](https://github.com/BeviProjects/BeviCSS/wiki/Responsivo#classes).

<br/>
<br/>

## Justify
Justify content é um atributo css que permite o controle de alinhamento de conteúdo e distribuição deles pelo espaço dessa forma:

```html
<div class="ds-flex flow-col-nw justify-between">
  <div class="box"></div>
  <div class="box"></div>
  <div class="box"></div>
</div>
```

### Variações
| Classe | Valor |
| --- | --- |
| .justify-start | flex-start|
| .justify-center | center |
| .justify-end | flex-end |
| .justify-between | space-between |
| .justify-around | space-around |
| .justify-evenly | space-evenly |

<br/>
<br/>

## Align
Align items é uma propriedade css que permite o alinhamento de conteúdo dessa forma:

```html
<div class="ds-flex flow-col-nw justify-center align-stretch">
  <div class="box"></div>
  <div class="box"></div>
  <div class="box"></div>
</div>
```

### Variações
| Classe | Valor |
| --- | --- |
| .align-start | flex-start |
| .align-center | center |
| .align-end | flex-end |
| .align-stretch | stretch |
| .align-baseline | baseline |