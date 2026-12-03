Setup:
```zsh
% source Tests/__init__.zsh
% autocomplete:_main_complete:new() {}
% compstate[nmatches]=0
% compstate[unambiguous]=
%
```

Single match should be inserted on first Tab.
```zsh
% compstate[nmatches]=1
% .autocomplete__tab-or-menu-select__completion-widget
% .autocomplete__tab-or-menu-select__completion-widget:post
% print -r -- ${(q+)compstate[insert]} ${(q+)compstate[list]} $+MENUSELECT
1 'list force' 0
%
```

Multiple matches with an unambiguous substring should insert unambiguous without entering menu-select.
```zsh
% compstate[nmatches]=2
% IPREFIX='$' PREFIX='A' SUFFIX='' ISUFFIX=''
% compstate[unambiguous]='$ASYNC_'
% .autocomplete__tab-or-menu-select__completion-widget:post
% print -r -- ${(q+)compstate[insert]} ${(q+)compstate[list]} $+MENUSELECT
unambiguous 'list force' 0
%
```

Multiple matches without an unambiguous substring should only force-list without inserting or entering menu-select.
```zsh
% compstate[nmatches]=2
% IPREFIX='$' PREFIX='A' SUFFIX='' ISUFFIX=''
% compstate[unambiguous]='$A'
% .autocomplete__tab-or-menu-select__completion-widget:post
% print -r -- ${(q+)compstate[insert]} ${(q+)compstate[list]} $compstate[list_max] $+MENUSELECT
'' 'list force' 999999 0
%
```
