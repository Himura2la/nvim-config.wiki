EDIT
==========

**i** _insert_ [wor|_d] (**I** to BOL)  
**a** _append_ [word|_] (**A** to EOL)
**o** _open a new line_ [A+\n] (**O** inv)  
**J** _combile lines_ (delete \n)  
  
**d<motion>** _delete_ (**dd** _whole line_)  
**x** _delete char_  
  
**r** _replace char_ (**R** _freely_)  
**c<motion>** _change_ [**d** _then_ **i**] (**cc**)  
**C** change from cursor to EOL
  
**y<motion>** _yank (copy)_ (**yy ** _line_) 
**p** _paste/put_ [_+<buffer>] (**P** _inv_)  
  
**gU<motion>** _uppercase_ (**u**,**~**)
 
**>>, <<** _shift line_
**==** _auto-indent_
 
**.** _repeat_
 
UNDO
==========

**u** _undo_ (**U** the
whole line)  
** _Ctrl+r_ ** _redo_
 
  
MOTIONS
==========

**w** _word_ (**W** any char)
**$** EOL
**^** BOL (**0** in NORMAL)  
**%** _matching bracket_
** _m,t,b_ ** _middle, top, bottom_


SEARCH
==========

**/<pattern>** | **n** ->   
**?<pattern>** | **N** <-  
/<pattern>**\c** _ignore case_
** _:set ic_ ** _always ignore case_  

**:s/<old>/<new>**   _sub. 1st in line_  
:s/<old>/<new>**/g** _globally in line_  
**:%s** _sub. in all lines of file_  
**/gc** _ask before sub._
/<pattern>**/d** _delete_  
  
** _:set hls_ ** _highlight found_
 
NAVIGATION
==========

** _Ctrl+g_ ** _status_  
** _<line>G_ ** _go to line_
**g<motion>** _go in visible_  
**G** _go to_ EOF  
**gg** _go to_ BOF  
**Ctrl+i** _return_  
**Ctrl+o** _forward_
** _<0-100>%_ ** _jump to percent_
 
VISUAL
==========

**v** VISUAL_mode_  
**y** _yank (copy)_  
** _:'<,'>w_ ** _save slected_  
**I** _prepend to each block line_
**o** _switch cursor_
 
WINDOWS
==========

** _:[v]split <file>_ **
** _Ctrl+W_ W/hjkl** _navigate (**HJKL** _move_)
** _Ctrl+W_ [n]+-** _size_
 
 
COMMANDS
==========

** _:r <file>_ ** _retrieve file_  
** _:!<command>_ **
 
** _:wq_ ** = **ZZ**
** _:q!_ ** = **ZQ**
 
**Esc = _Ctrl+[_ **
 
 
REGISTERS
==========

** _:reg_ ** _registers_
** _:echo @<reg>_ **
**“_ ** _black hole_
**“/ ** _search pattern_
**“0 ** _yank_
**“1** big _delete _(**“2..9** _stack_)
**“- ** _small delete_
**“+ ** _clipboard_
**“a..z ** _user space (_ **“A..Z ** _append)_
**q<reg> ** _record_
** _@<reg>_ ** _ playback (**@@** repeat)_