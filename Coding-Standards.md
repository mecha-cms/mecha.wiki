Mecha mostly contains CSS, HTML, JavaScript, JSON, PHP, and YAML files.

## CSS

### Colors

Always use HEX color code to declare a solid color, and RGBA color code to declare a color with opacity. Always use lower-case letters, and use the shortest color code version.

~~~ .css
foo {
  bar: #b4d455;
  baz: #def;
  qux: rgba(255, 255, 0, .5);
}
~~~

### Declarations

Sort declarations alphabetically, unless you want to override the previous declaration.

~~~ .css
foo {
  bar: 1px baz #000;
  bar-baz: 0;
  foo: 1px;
  qux: 1px;
}
~~~

### Fraction Values

Always remove zero prefix in fractions.

~~~ .css
foo {
  bar: .25em .5em;
  baz: 1.25em;
}
~~~

### Indentation

Use two `<Space>`s to represent single indent.

~~~ .css
@foo bar {
  foo {
    bar: 1px;
  }
}
~~~

### Key-Value Pairs

Add a `<Space>` after colon.

~~~ .css
@foo (bar: baz) {
  foo {
    bar: baz;
  }
}
~~~

### Selectors

Add a line-break after comma, sort selectors alphabetically.

~~~ .css
h1,
h2,
h3,
h4,
h5,
h6 {}
~~~

Use single quote for attribute selector value, and for non-empty string value. Use double quote for empty string value.

~~~ .css
[foo='bar'] {
  baz: "";
  qux: foo('bar');
}
~~~

### Semi-Colon

Ensure semi-colon at the end of declaration.

~~~ .css
foo {
  bar: 1px;
  baz: 1px;
}
~~~

### Zero Values

Remove unit in zero values except `0%` and `0deg`.

~~~ .css
foo {
  bar: 0 0 1px 1px;
  baz: 0%;
}
~~~

## HTML

### Indentation

Use two `<Space>`s to represent single indent.

~~~ .html
<foo>
  <bar></bar>
  <baz></baz>
</foo>
~~~

### Attributes and Names

Use lower-case letter, sort attributes alphabetically.

~~~ .html
<foo bar="1" baz="1" qux="1">
~~~

### Boolean Attributes

Always remove values.

~~~ .html
<foo bar baz='qux'>
~~~

### Attribute&rsquo;s Value

Always use double quote, even on empty value.

~~~ .html
<foo bar="" baz="1">
~~~

### Void Elements

Do not add `/` before `>` in void elements.

~~~ .html
<img alt="" src="/photo.jpg">

<hr>
~~~