Welcome to the cachef wiki!

# zsh fzf integration
```zsh
function select_cache_file() {
    if ! which cachef &> /dev/null; then
        return 0
    fi

    local cachefile=$(cachef --cache-file)
    local selected=$(fzf --tac --no-sort < $cachefile)

    [ -z "$selected" ] && return 0

    print -z -- "$selected"
}
alias ca='select_cache_file'
```

# fzf completion integration
`/path/to/.fzf/shell/completion.zsh`

```zsh
_fzf_cachef_completion() {
    if ! which cachef &> /dev/null; then
        return 0
    fi

    local cachefile=$(cachef --cache-file)
    local selected=$(fzf --tac --no-sort < $cachefile)

    [ -z "$selected" ] && selected=""

    LBUFFER="$lbuf$selected"

    zle reset-prompt
}
```

```zsh
  # Trigger sequence given
  if [ ${#tokens} -gt 1 -a "$tail" = "$trigger" ]; then
    # skip..

  # Add elif branch
  elif [ ${#tokens} -gt 1 -a "$tail" = "##" ]; then
      [ -n "${tokens[-1]}" ] && lbuf=${lbuf:0:-${#tokens[-1]}}

      _fzf_cachef_completion "$lbuf"
  # Fall back to default completion
  else
    zle ${fzf_default_completion:-expand-or-complete}
  fi
```