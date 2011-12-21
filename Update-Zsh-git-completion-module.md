Expanding on bobthecow's instructions.

# Ubuntu

Replace /usr/share/zsh/functions/Completion/Unix/_git with the latest version available here: [[_git|http://zsh.git.sourceforge.net/git/gitweb.cgi?p=zsh/zsh;a=blob_plain;f=Completion/Unix/Command/_git;hb=HEAD]]

# Mac OS X

Replace /usr/share/zsh/x.x.xx/functions/_git with the latest version available here: [[_git|http://zsh.git.sourceforge.net/git/gitweb.cgi?p=zsh/zsh;a=blob_plain;f=Completion/Unix/Command/_git;hb=HEAD]]

## Notes

* I have no idea when this file is loaded. You may need to logout/login to get flow completion working.
* Flow completion only functions after you have typed "git flow" (e.g., "git fl&lt;tab&gt;" will expand to _git reflog_, while "git flow fe&lt;tab&gt;" will expand to _git flow feature_).