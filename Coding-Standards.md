Mecha mostly contains CSS, HTML, JavaScript, JSON, PHP, and YAML files.

## CSS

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

### Fraction Values

Always remove zero prefix in fractions.

~~~ .css
foo {
  bar: .25em .5em;
  baz: 1.25em;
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