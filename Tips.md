# `Gin commit`

#### Display diff and files changed on `Gin commit`

![](https://user-images.githubusercontent.com/546312/158045963-f0fc7bfe-a95d-4d71-9dba-fd50ad5bf4a0.png)

```vim
function! s:my_gitcommit() abort
  " Other configurations

  if winnr('$') is# 1
    let winid = win_getid()
    botright vsplit | Gin! ++buffer diff --cached | set filetype=diff
    leftabove 10split | Gin! ++buffer diff --cached --stat
    call win_gotoid(winid)
  endif
endfunction

augroup my-gin
  autocmd!
  autocmd FileType gitcommit silent! call s:my_gitcommit()
augroup END
```

**NOTE:** [lambdalisue/guise.vim](https://github.com/lambdalisue/guise.vim) is required
