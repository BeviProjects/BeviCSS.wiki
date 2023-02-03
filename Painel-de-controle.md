O painel de controle é um arquivo **.css** que você pode adicionar em seu projeto, este arquivo será responsável por determinar todas as variáveis padrões usadas em seu projeto, sendo assim é possível alterar configurações presentes no framework, tornando mais customizável para cada projeto.

<br/>
<br/>

## Como utilizar
Crie seu arquivo **.css**/**.scss** principal do projeto, e adicione o seguinte código css:
```css
:root {

}
```

### Importante
É preferível que as informações contidas no painel de controle, possam ser visível por todo o projeto, todos os arquivos **.css**

<br/>

## Exemplo
Crie seu arquivo **.css**/**.scss** principal do projeto, e adicione o seguinte código css:
```css
:root {
  --bv-title-md: 2em;
  --bv-text-md: 1.25em;
}
```

<br/>
<br/>

## Typography
### Font family
**Valor padrão:**

```css
--bv-font-heading: Nunito, Arial, sans-serif;
--bv-font-text: Nunito, Arial, sans-serif;
--bv-font-form: Nunito, Arial, sans-serif;
```

<br/>

### Font weight
**Valor padrão:**

```css
--bv-title-weight: 700;
--bv-heading-weight: 700;
--bv-font-weight: 400;
```

<br/>

### Font color
**Valor padrão:**

```css
--bv-title-color: #000000;
--bv-text-color: #212121;
```

<br/>

### Classe heading / Tag <h.../>
**Valor padrão:**

```css
--bv-heading-01: 2.5em;
--bv-heading-02: 2em;
--bv-heading-03: 1.5em;
--bv-heading-04: 1.25em;
--bv-heading-05: 1em;
--bv-heading-06: 0.75em;
```

<br/>

### Classe title
**Valor padrão:**

```css
--bv-title-sm: 1.5em;
--bv-title-md: 2em;
--bv-title-lg: 2.5em;
```

<br/>

### Classe text / Classe font-size
**Valor padrão:**

```css
--bv-text-xs: 0.625em;
--bv-text-sm: 0.75em;
--bv-text-md: 1em;
--bv-text-lg: 1.25em;
--bv-text-xl: 1.5em;
```

<br/>

### Classe block-content
**Valor padrão:**

```css
--bv-block-content-sm: 0.5rem;
--bv-block-content-md: 1rem;
--bv-block-content-lg: 1.5rem;
```

<br/>
<br/>

## Transition
### Transition duration
**Valor padrão:**

```css
--bv-duration-fast: 64ms;
--bv-duration-normal: 256ms;
--bv-duration-slow: 384ms;
```

<br/>

### Transition timing function
**Valor padrão:**

```css
--bv-ease-linear: linear;
--bv-ease-in: cubic-bezier(0.47, 0, 0.75, 0.71);
--bv-ease-out: cubic-bezier(0.39, 0.57, 0.56, 1);
--bv-ease-in-out: cubic-bezier(0.44, 0.05, 0.55, 0.95);
```

<br/>

## Scrollbar
**Valor padrão:**

```css
--bv-scrollbar-size: .75rem;
--bv-scrollbar-background: var(--bv-gray-02);
--bv-scrollbar-radius: var(--bv-radius-md);
--bv-scrollbar-color: var(--bv-violet-03);
--bv-scrollbar-color-hover: var(--bv-primary-01);
```
