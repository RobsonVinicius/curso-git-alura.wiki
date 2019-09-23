Comandos Básicos Git:

* git config --local user.name nome
* git config --global user.email. email@nome.com

* git config user.nome<br>
robson

* git config user.email<br>
email@nome.com

***

* git add .
* git commit -m 'Mensagem descritivas'
* git push 

* git log
* git log --oneline
* git log -p


***

Adicionar repositório remoto
* git remote add local caminho/repo
* git remote 
* git remote -v

***
Criando branches

* git branch dev
* git checkout -b dev

***
Visualizando modificações mais especificadamente

* git diff hash..hash (235c378..263cef7)
Voltando para a branch principal

* git checkout master
*** 
Juntando alterações na branch principal
* git checkout master
* git merge dev (nome da branch de desenvolvimento)

*** R
Unindo alterações e commits no branch principal
* git checkout master
* git rebase dev (nome da branch de desenvolvimento) 

***
Guardando para depois
* git stash

Pegando o stash 
* git stash pop



