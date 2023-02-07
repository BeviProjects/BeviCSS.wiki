Por padrão o framweork está preparado para 5 tamanhos diferentes de telas, sempre seguindo a regra desktop-first onde a criação do site é feita para dispositivos maiores e modificado para dispositivos menores.

<br/>
<br/>

## Tamanhos

| Nome | Tamanho de tela |
| --- | --- |
| 2XL | 1536px |
| XL | 1280px |
| LG | 1024px |
| MD | 768px |
| SM | 640px |

<br/>
<br/>

## Classes
Em algumas classes já criadas no framework é possível definir diretamente o responsivo, então para utilizar é preciso apenas definir o nome da tela que deseja aplica, junto com a classe que será aplicada, dessa forma:

```css
<div class="ds-flex lg:ds-none"> </div>
```