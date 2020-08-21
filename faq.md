#### Sidebar doesn't open when using coc as the default executive

`:Vista coc` relys on the API of coc.nvim `CocActionAsync('documentSymbols', Callback)`/`CocAction('documentSymbols')`. There are some reasons that this API returns `v:null`:

- Your didn't setup the LSP environmennt properly.
- The related language server is slow and takes a lot of time to response.

If `CocAction('documentSymbols')` returns `v:null`, vista.vim will not continue to show the results, so the sidebar won't open. This behaviour can be improved to show some more friendly prompts instead of doing nothing, feel free to open up a PR for that.

The suggestion is to use `ctags` as the default executive since it normally runs much faster, and specify the LSP executive for these filetypes you ensure _they always work as expected_, see `:h g:vista_executive_for` for more information.

#### No display of public/private signs

Only ctags executive has this support, the LSP executives don't have this kind of info.

#### tree view

Currently only the `ctags` and `coc` executive supports the tree view tags, otherwise the symbols will be organized by the type. Ensure you are using these two executive if you want the tree view.