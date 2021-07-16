### Accessing methods and props from markup and style
> We built the component structure with a way in which we can access all `props` & `methods` from `<template>` & `<style>` tags

```html
<template>
  <div class="ComponentName">
    width is ${this.width}
  </div>
</template>

<script>
  export default class ComponentName {
    width = 50
    data() {
      return {
        name: "ComponentName",
        components: { Child },
        template: this.template(),
        style: this.style(),
        render: this.render.bind(this),
      };
    }

    render() {}
  }
</script>

<style lang="scss">
  .ComponentName {
    width: ${this.width}px;
  }
</style>
```
* As you realized above we defined `width` property in the class of the script tag
* Then we got access on `width` property in `<template>` & `<style>` tags through `${}` this is because all inner content of `<template>` & `<style>` tags are template literals

### Don'ts
* Don't invoke `data` method from inside `<template>` or `<style>` tags because it will lead to infinite loop just call any prop in `data` method directly so `this.style()` instead of `this.data().style` 
* Don't remove `<style>` or `<template>` tag even if they are empty.