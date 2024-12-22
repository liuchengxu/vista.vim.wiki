```vim
if has('nvim')
    autocmd LspAttach *
                \ if !exists('g:vista_'..&filetype..'_executive') | exe $'let g:vista_{&filetype}_executive = "nvim_lsp"' | endif |
                \ nnoremap <buffer><expr> dp &l:diff ? "dp" : ":<c-u>Vista!!<cr>"
endif
```