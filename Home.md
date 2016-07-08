# Decoupling your html, css, javascript

https://www.smashingmagazine.com/2012/04/decoupling-html-from-css/
https://smacss.com/book/categorizing
https://philipwalton.com/articles/decoupling-html-css-and-javascript/

### Overly Complex Selectors

Instead of long, complex CSS selectors, it’s best to (whenever possible) style all your visual components with one or more classes on the root element of the component itself. For example, if you have submenus in your sidebar, just add the class submenu to each of the submenu elements. Considering the following two methods:

```
/* Bad */
#sidebar ul > li > ul { }

/* Good */
.submenu { }
```

### Depth of Applicability

https://smacss.com/book/applicability

A typical block of CSS that you might find on a web site

```
How we tightly couple our CSS to our HTML
#sidebar div {
    border: 1px solid #333;
}

#sidebar div h3 { 
    margin-top: 5px;
}

#sidebar div ul {
    margin-bottom: 5px; 
}
```

There are two particular concerns with the example CSS:

* I am relying heavily on a defined HTML structure.
* The depth of HTML to which the selectors apply is too deep.

Instead of 

```
Duplication of rules

#sidebar div, #footer div {
    border: 1px solid #333;
}

#sidebar div h3, #footer div h3 { 
    margin-top: 5px;
}

#sidebar div ul, #footer div ul {
    margin-bottom: 5px; 
} 
```

We should use
```
.pod {
    border: 1px solid #333;
}

.pod > h3 { 
    margin-top: 5px;
}

.pod > ul {
    margin-bottom: 5px; 
} 
```

And instead of 
```
Duplication of rules

.pod > ul, .pod > ol, .pod > div {
    margin-bottom: 5px; 
} 
```

We should use
```
Simplifying with a class

.pod-body {
    margin-bottom: 5px; 
}

An example Mustache template
<div class="pod">
    <h3>{{heading}}</h3>
    <ul class="pod-body">
        {{#items}}
        <li>{{item}}</li>
        {{/items}}
    </ul>
</div> 
```