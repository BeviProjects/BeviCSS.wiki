A estrutura de layout é de extrema importância para criação de páginas bem feitas com conteúdo responsivo para todos os dispositivos, sua principal função é definir o centro da página utilizando o container, e suas divisões com linhas e colunas.

<br/>
<br/>

## Container

### Objetivo
O principal objetivo de um container é de centralizar todo o conteúdo no meio da tela do usuário, e adaptar todo o conteúdo independente do tamanho da tela do usuário.

<br/>

### Sintaxe
Para utilização de containers no projeto é necessário adicionar o prefixo da Bevi `bv-` juntamente com o nome container `container` e seu respectivo tamanho.

<br/>

### Tamanhos
Todos os containers podem ser divididos em 4 tamanhos diferentes, são eles:

| Nome | Tamanho máximo |
| --- | --- |
| bv-container-lg | 1536px |
| bv-container-md | 1280px |
| bv-container-sm | 1024px |
| bv-container-full | 100% |

<br/>
<br/>

## Linha

### Objetivo
As linhas tem o objetivo de receber colunas, dessa forma é possível criar colunas ficam na horizontal em dispositivos maiores, possa se tornar vertical em dispositivos menores;

### Sintaxe
A sintaxe é simples, apenas o prefixo da Bevi `bv-` junto com o nome da linha `row` dessa forma:
```html
<div class="bv-row"> </div>
```

<br/>
<br/>

## Coluna

### Objetivo
As colunas são responsáveis por dividir o conteúdo em sessões dentro das linhas, permitindo ser quebrada em dispositivos menores. Por padrão cada coluna dentro de uma linha ajustará a largura automaticamente, mas o ideal é limitar ao máximo de 12 colunas por linhas.

### Sintaxe
A sintaxe é simples, apenas o prefixo da Bevi `bv-` junto com o nome da coluna `col` dessa forma:
```html
<div class="bv-col"> </div>
```

<br/>

## Coluna específica
Por padrão as colunas vão ter o mesmo tamanho se ajustando automaticamente dentro da linha. Porém, é possível definir tamanhos específicos para uma coluna.
### Sintaxe
Ao aplicar deve definir sempre junto com a coluna, sua sintaxe vem com o prefixo `is-` junto com o tamanho da coluna que deseja definir dessa forma:
```html
<div class="bv-col is-08"> </div>
```

<br/>

### Tamanhos
Os tamanhos vão de 1 a 12, para o padrão de 12 colunas por linha.
