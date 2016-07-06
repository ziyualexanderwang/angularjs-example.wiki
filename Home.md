# Decoupling your html, css, javascript

https://philipwalton.com/articles/decoupling-html-css-and-javascript/

### Overly Complex Selectors

Instead of long, complex CSS selectors, it’s best to (whenever possible) style all your visual components with one or more classes on the root element of the component itself. For example, if you have submenus in your sidebar, just add the class submenu to each of the submenu elements. Considering the following two methods:

```
/* Bad */
#sidebar ul > li > ul { }

/* Good */
.submenu { }
```