## TL;DR

 1. 4 spaces instead of 1 tab.
 2. No `\r`, only `\n`.
 3. No end of line.
 4. UTF-8.

### Vim

~~~ .vim
" Use `\n`
set fileformat=unix

" Use 4 spaces
set shiftwidth=4
set softtabstop=4
set tabstop=4

" Remove `<EOL>`
set binary
set noeol
set nofixeol

" Remove `\r` and `<EOL>` on write
autocmd BufWritePre * setlocal fileformat=unix
autocmd BufWritePre * setlocal noeol
~~~

### Visual Studio Code

~~~ .json
~~~