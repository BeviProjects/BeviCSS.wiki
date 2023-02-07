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

<br/>
<br/>

## Flow
Para o alinhamento do conteúdo, é possível definir a sua direção, e se é desejado quebra ou não caso seja necessário

| Classe | Valor |
| --- | --- |
| flow-row-wr | row wrap |
| flow-row-nw | row nowrap |
| flow-row-reverse-wr | row-reverse wrap |
| flow-row-reverse-nw | row-reverse nowrap |
| flow-col-wr | column wrap |
| flow-col-nw | column nowrap |
| flow-col-reverse-wr | column-reverse wrap |
| flow-col-reverse-nw | column-reverse nowrap |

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