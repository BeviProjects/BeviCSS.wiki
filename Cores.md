As cores utilizadas no BeviCSS são definidas com base na identidade visual da Bevi, com todos os tons usados na marca com suas variações.

<br/>
<br/>

## Cores
### Primary
```css
--bv-primary-01: hsl(238, 33%, 20%) / rgb(255, 255, 255) / #222343;
--bv-primary-02: hsl(185, 72%, 50%) / rgb(37, 203, 219)  / #25CBDB;
--bv-primary-03: hsl(0, 0%, 100%)   / rgb(34, 35, 67)    / #FFFFFF;
```

<br/>

### Secondary
```css
--bv-secondary-01: hsl(258, 84%, 18%) / rgb(30, 7, 83)    / #1E0753;
--bv-secondary-02: hsl(92, 90%, 43%)  / rgb(103, 206, 11) / #67CE0B;
--bv-secondary-03: hsl(230, 90%, 20%) / rgb(5, 20, 96)    / #051460;
--bv-secondary-04: hsl(230, 90%, 20%) / rgb(252, 190, 11) / #FCBE0B;
```

<br/>

### Violet
```css
--bv-violet-01: hsl(238, 32%, 80%) / rgb(187, 188, 221) / #BBBCDD;
--bv-violet-02: hsl(238, 32%, 60%) / rgb(120, 122, 186) / #787ABA;
--bv-violet-03: hsl(238, 32%, 40%) / rgb(69, 71, 135)   / #454787;
```

<br/>

### Ciano
```css
--bv-ciano-01: hsl(185, 72%, 90%)  / rgb(211, 245, 248) / #D3F5F8;
--bv-ciano-02: hsl(185, 72%, 70%)  / rgb(124, 224, 233) / #7CE0E9;
--bv-ciano-03: hsl(185, 100%, 50%) / rgb(1, 234, 255)   / #01EAFF;
```

<br/>

### Gray
```css
--bv-gray-01: hsl(0, 0%, 95%) / rgb(242, 242, 242) / #F2F2F2;
--bv-gray-02: hsl(0, 0%, 80%) / rgb(204, 204, 204) / #CCCCCC;
--bv-gray-03: hsl(0, 0%, 50%) / rgb(128, 128, 128) / #808080;
--bv-gray-04: hsl(0, 0%, 20%) / rgb(51, 51, 51)    / #333333;
```

<br/>

### Purple
```css
--bv-purple-01: hsl(258, 84%, 40%) / rgba(68, 16, 188, 1) / #4410BC;
```

<br/>

### Lemon
```css
--bv-purple-01: hsl(92, 90%, 63%) / rgba(156, 245, 76, 1) / #9CF54C;
```

<br/>

### Blue
```css
--bv-purple-01: hsl(230, 90%, 60%) / rgba(61, 91, 245, 1) / #3D5BF5;
```

<br/>

### Yellow
```css
--bv-purple-01: hsl(45, 98%, 72%) / rgba(253, 217, 114, 1) / #FDD972;
```

<br/>

### Cherry
```css
--bv-purple-01: hsl(348, 92%, 42%) / rgba(204, 9, 47, 1) / #CC092F;
```

<br/>
<br/>

## Classes
As classes **css** no **html** são definidas com o mesmo nome utilizado nas variáveis **css**. Porém tem a possibilidade de aplicar a cor tanto como `color:` ou `background-color:`.
### Color
Para aplicar a cor diretamente na cor da fonte, é preciso adicionar o prefixo `color-` antes do nome da cor

**Exemplo:**
```html
<p class="color-primary-02">Hello world</p>
```

<br/>

### Background color
Assim como as cores aplicadas em fonte, ao aplicar como background de um elemento é preciso utilizar com o prefixo `bgc-`.

**Exemplo:**
```html
<div class="bgc-primary-01">
  <p>Hello world</p>
</div>
```

<br/>

### Hover
Também tem a possibilidade de aplicar o efeito hover, quando o mouse é passado pelo item gerando uma alteração de atributos css. Para aplicação de hover é necessário utilizar outro prefixo `hover:`, porém antes dos prefixos `color-` e `bgc-`.

**Exemplo:**
```html
<div class="bgc-gray-04 hover:bgc-primary-01">
  <p class="color-primary-03 hover:color-primary-02">Hello world</p>
</div>
```

<br/>

### Opacity
Em algumas situações pode ser necessário alterar a intensidade da cor, tornando mais clara que o normal. Para isso pode utilizar a classe `opacity` que altera automaticamente o hsla da cor.

**Exemplo:**
```html
<div class="bgc-primary opacity-70">
  <p>Hello world</p>
</div>
```