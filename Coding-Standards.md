Mecha mostly contains CSS, HTML, JavaScript, JSON, PHP, and YAML files.

## CSS

### Indentation

Use two `<Space>` to represent single indent.

~~~ .css
@foo bar {
  foo {
    bar: 1px;
  }
}
~~~

### Semi-colon

Ensure semi-colon at the end of declaration.

~~~ .css
foo {
  bar: 1px;
  baz: 1px;
}
~~~

### Zero Values

Remove unit in zero value except `%` and `deg` units.

~~~ .css
foo {
  bar: 0 0 1px 1px;
  baz: 0%;
}
~~~

### Fraction Values

Always remove zero prefix.

~~~ .css
foo {
  bar: .25em .5em;
  baz: 1.25em;
}
~~~