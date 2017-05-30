`		set nocompatible              " required
		filetype off                  " required

		" set the runtime path to include Vundle and initialize
		set rtp+=~/.vim/bundle/Vundle.vim
		"call vundle#begin()
		"
		" " alternatively, pass a path where Vundle should install plugins
		" "call vundle#begin('~/some/path/here')
		"
		" " let Vundle manage Vundle, required
		"Plugin 'gmarik/Vundle.vim'
		"Plugin 'Valloric/YouCompleteMe'

		"
		" " Add all your plugins here (note older versions of Vundle used Bundle
				" instead of Plugin)
		"Plugin 'tmhedberg/SimpylFold'
		"Plugin 'vim-scripts/indentpython.vim'
		"Plugin 'scrooloose/syntastic'

		"
		" " All of your Plugins must be added before the following line
		"call vundle#end()            " required
		" filetype plugin indent on    " required

		call pathogen#infect()
		call pathogen#helptags()

		filetype plugin indent on  
		syntax enable  

		"if (has("termguicolors"))
		"	set termguicolors
		"endif
		set background=dark
		"let g:solarized_termtrans=1
		"let g:solarized_termcolors=256
		"set t_Co=256
		"colorscheme solarized
		"colorscheme spacemacs-theme
		"colorscheme spring-night


		let g:go_disable_autoinstall = 0

		" Highlight
		let g:go_highlight_functions = 1  
		let g:go_highlight_methods = 1  
		let g:go_highlight_structs = 1  
		let g:go_highlight_operators = 1  
		let g:go_highlight_build_constraints = 1  

		"Basic Setting
		set fileformats=unix
		" set number  
		" set nu
		set hlsearch
		set autoindent
		set ruler
		set showmode
		"set bg=dark
		syntax on
		set ts=4
		set sw=4
		set cindent
		set showmatch
		set foldmethod=indent
		set foldlevel=99

		" Mapping
		:map <space> viw

		:map <F5> :grep -nR <C-R><C-W> *<CR>
		:map <F6> I/* <ESC>A */<ESC>
		:map <F7> ^xxx$xxx
		:map <F8> :TagbarToggle<CR> 
		:map <F9> ^xxx$xxx<ESC>kdd

		" Ctrl+<Key>, simular as windows
		" Crtl+A: Select All
		:map <C-A> ggVG

		" Ctrl+C: Copy and paste one line
		:map <C-C> Vyp<Esc>

		" Ctrl+X: Save the document
		:map <C-X> :w<CR>

		" Ctrl+G: Add "#" at the beginning of block
		:map <C-G> I#<Esc><Esc>

		" Tab related
		" Ctrl+O: Open new tab
		":map <C-O> :tabedit 
		" Ctrl+W: Switch to next tab
		":map <C-W> :tabn<CR>
		" Ctrl+E: Switch to previous tab
		":map <C-E> :tabp<CR>
		" F4: Close all tab
		map <F4> :qa<CR>

		set hlsearch
		nnoremap <F3> :set hlsearch!<CR>
		" goggle line number
		set nu!
		nnoremap <F2> :set nu! <CR>

		" Enable folding with the spacebar
		nnoremap <space> za
		"au BufRead,BufNewFile *.py,*.pyw,*.c,*.h match BadWhitespace /\s\+$/
		let g:ycm_autoclose_preview_window_after_completion=1
		map <leader>g  :YcmCompleter GoToDefinitionElseDeclaration<CR>
		let python_highlight_all=1
		" Fix Python Path (for YCM)
		"let g:ycm_path_to_python_interpreter="/usr/bin/python"
		set cursorline
		hi CursorLine  cterm=bold ctermbg=black  
		"hi CursorColumn cterm=NONE ctermbg=darkred ctermfg=white guibg=darkred guifg=white
		"nnoremap <Leader>c :set cursorline! cursorcolumn!<CR>
		"
		"Source Explorer
		let g:SrcExpl_jumpKey = "<ENTER>"
		let g:SrcExpl_gobackKey = "<SPACE>" 
		let g:SrcExpl_pluginList = [ 
			 \"__Tag_List__", 
				 \"_NERD_tree_"
				 \]
		let g:SrcExpl_searchLocalDef = 1 
		let g:SrcExpl_isUpdateTags = 0
		let g:SrcExpl_updateTagsCmd = "ctags --sort=foldcase -R ." 
		let g:SrcExpl_updateTagsKey = "<F12>"
		let g:SrcExpl_prevDefKey = "<F5>" 
		let g:SrcExpl_nextDefKey = "<F6>" 

		" Pymode settings
		" Override go-to.definition key shortcut to Ctrl-]
		let g:pymode_rope_goto_definition_bind = "<C-]>"
		"
		" " Override run current python file key shortcut to Ctrl-Shift-e
		let g:pymode_run_bind = "<C-S-e>"
		"
		" " Override view python doc key shortcut to Ctrl-Shift-d
		let g:pymode_doc_bind = "<C-S-d>"

		" NERDTree
		let NERDTreeIgnore=['\.o$', '\.so$', '\.a$', '\~$']

		" Go lint
		set rtp+=$GOPATH/src/github.com/golang/lint/misc/vim
`