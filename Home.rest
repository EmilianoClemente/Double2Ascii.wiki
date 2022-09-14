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

"statusline
  set statusline=%<     " 行が長すぎるときに切り詰める位置
  set statusline+=%m    " %m 修正フラグ
  set statusline+=%r    " %r 読み込み専用フラグ
  set statusline+=%h    " %h ヘルプバッファフラグ
  set statusline+=%w    " %w プレビューウィンドウフラグ
  set statusline+=%f    " バッファ内のファイルのフルパス
  set statusline+=%=    " 左寄せ項目と右寄せ項目の区切り
  set statusline+=%1l   " 何行目にカーソルがあるか
  set statusline+=/
  set statusline+=%L    " バッファ内の総行数
  set statusline+=,
  set statusline+=%c    " 何列目にカーソルがあるか
  set statusline+=%V    " 画面上の何列目にカーソルがあるか
  set statusline+=\ \   " 空白スペース2個
  set statusline+=%P    " ファイル内の何％の位置にあるか
  set statusline+=\ \   " 空白スペース2個
  set statusline+=%{(&fenc!=''?&fenc:&enc)}  " fencとffを表示
  set statusline+=\ \   " 空白スペース2個
  set statusline+=%{fugitive#statusline()}  " Gitのブランチ名を表示


"asyncgrep
nnoremap ,grep :term<CR>vim<CR>q:ivim<space>**/*\|cw<esc>

