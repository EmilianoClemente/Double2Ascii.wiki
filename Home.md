Welcome to the Double2Ascii wiki!
Just use this wiki as a private memo.

".vimrc
nnoremap <C-]>  :sp<CR><C-w>j<C-]>
set foldmethod=indent
set formatoptions-=ro
nnoremap ; <C-w>+
nnoremap - <C-w>-
nnoremap <C-,>  <C-w><
nnoremap <C-.>  <C-w>>

set t_Co=256
"colorscheme codedark
colorscheme jellybeans
"colorscheme pablo
"highlight Pmenu ctermbg=gray guibg=gray
"highlight StatusLine ctermfg=white ctermbg=DarkMagenta
highlight StatusLine ctermfg=white ctermbg=red

nnoremap K :LspHover<CR>
nnoremap gd :LspDefinition<CR>
nnoremap gr :LspReferences<CR>
let g:lsp_diagnostics_echo_cursor = 1

nnoremap H gT
nnoremap L gt

nnoremap e :LspNextDiagnostic<CR>


"dein.toml
[[plugins]]
repo = 'ctrlpvim/ctrlp.vim'

[[plugins]]
repo='tomasiser/vim-code-dark'

[[plugins]]
repo='nanotech/jellybeans.vim'

[[plugins]]
repo = 'prabirshrestha/vim-lsp'

[[plugins]]
repo = 'mattn/vim-lsp-settings'

[[plugins]]
repo= 'prabirshrestha/asyncomplete.vim'

[[plugins]]
repo= 'prabirshrestha/asyncomplete-lsp.vim'

[[plugins]]
repo='tpope/vim-fugitive'
