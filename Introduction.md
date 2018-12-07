# Introduction

Blazorise is a component library for [Blazor](https://blazor.net/) that allows you to easily build single page web applications. It allows you to choose from a multiple supported CSS frameworks like Bootstrap, Bulma or Material.

## Why Blazorise
The idea is to have a predefined list of components that will replace writing "native" html tags. For example you can create a button by writing

```
<SimpleButton Color="Color.Primary">Click me</SimpleButton>
```

and it will render for you a button tags with all required classes and attributes, eg.

**Bootstrap.css**
```
<button type="button" class="btn btn-primary" style="">Click me</button>
```

**Bulma.css**
```
<button class="button is-primary">Button</button>
```