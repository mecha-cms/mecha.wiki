## TL;DR

 1. 4 `<Space>` instead of 1 `<Tab>`.
 2. No `<CR>`, only `<LF>`.
 3. No `<EOL>`.
 4. UTF-8.

### Vim

~~~ .vim
" Use `<LF>`
set fileformat=unix

" Use 4 `<Space>`
set shiftwidth=4
set softtabstop=4
set tabstop=4

" Remove `<EOL>`
set binary
set noeol
set nofixeol

" Remove `<CR>` and `<EOL>` on write
autocmd BufWritePre * setlocal fileformat=unix
autocmd BufWritePre * setlocal noeol
~~~

### Visual Studio Code

~~~ .json
{
  "files.eol": "\n",
  "files.trimFinalNewlines": true
}
~~~