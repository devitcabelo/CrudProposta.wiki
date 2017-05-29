# Bem vindo ao CrudProposta wiki!

## Requerimentos:
<p>Possuir ruby 2.2.6p396 instalado</p>
<p>Possuir rails 5.0.0.1 instalado</p>

## Procedimento:
Abra seu terminal./n
Caminhe até a pasta de seus projetos(ou de sua preferência).
Rode em seu terminal o comando 
    git clone git@github.com:DevItCabelo/CrudProposta.git
Assim que o projeto for clonado, entre na pasta CrudProposta através de seu terminal.
Rode em seu terminal o comando 
    bundle install
Ao terminar o comando bundle install rode em seu terminal o comando 
    rake db:create db:migrate
Ao terminar o comando acima, rode o comando 
    rake db:seed
Ao fim do comando rake db:seed, rode o comando 
    rails server
Abra o navegador de sua preferência e acesse a página "localhost:3000" sem as aspas.
