## TL;DR

 1. 4 spaces instead of 1 tab.
 2. No `\r`, only `\n`.
 3. No end of line.
 4. UTF-8.

### Vim

~~~ .vim
" Indent with 4 space(s)
set softtabstop=4
set tabstop=4
set shiftwidth=4

" Remove EOL where possible
set binary
set noeol
set nofixeol
autocmd BufWritePre * setlocal noeol
~~~

### Visual Studio Code

~~~ .json
~~~