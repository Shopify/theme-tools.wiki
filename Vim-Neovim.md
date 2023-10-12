## [neovim/nvim-lspconfig](/neovim/nvim-lspconfig) Configuration

Add the following initialization code to your `init.vim`:

```
lua << EOF
require'lspconfig'.theme_check.setup{}
EOF
```

More details in [nvim-lspconfig's CONFIG.md](https://github.com/neovim/nvim-lspconfig/blob/master/CONFIG.md#theme_check)

## [neoclide/coc.nvim](/neoclide/coc.nvim) Configuration

In `coc-settings.json` opened by `:CocConfig` , add:

```json
{
  "languageserver": {
    "liquid": {
      "command": "shopify theme language-server",
      "filetypes": [
        "liquid"
      ],
      "rootPatterns": [
        ".theme-check.yml"
      ]
    }
  }
}
```

## [dense-analysis/ale](/dense-analysis/ale) Configuration

```viml
" in vimrc (or config/nvim/init.vim) somewhere
let g:ale_linters = {}
let g:ale_linters.liquid = ['liquid-language-server']

function! ThemeCheckGetProjectRoot(buffer) abort
  let l:project_root = ale#path#FindNearestFile(a:buffer, '.theme-check.yml')
  return !empty(l:project_root) ? fnamemodify(l:project_root, ':h') : ''
endfunction

call ale#linter#Define('liquid', {
\   'name': 'liquid-language-server',
\   'lsp': 'stdio',
\   'executable': system('which shopify | tr -d "\n" '),
\   'project_root': function('ThemeCheckGetProjectRoot'),
\   'command': '%e theme language-server',
\})
```