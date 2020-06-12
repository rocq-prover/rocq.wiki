# Problem 
2 or more people in different parts of the world want to collaboratively edit Coq file(s) in an IDE like setting (syntax highlighting, coqtop queries, jump to definition etc. should work).
Below are different ways to achieve this.

## emacs+company-coq console mode over tmux shared terminal
Among the participants, one person should decide to be the host, and others will be guests. The host should be a participant whose computer has the Coq files and can open them in emacs+[company-coq](https://github.com/cpitclaudel/company-coq) IDE. Also, the host needs to have a public IP. Either the public IP must be static or must be bound some static hostname (say `hostname`) using a dynamic DNS service. There are free ones like `duckdns.org`.