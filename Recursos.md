Como se comentó durante el desarrollo del tutorial, algunos ficheros del proyecto no se definen pues quedan fuera del alcance inicial. Sin embargo, los mismos pueden ser descargados del repositorio para que todo funcione correctamente de igual manera que el proyecto original.

## Obtención de los recursos desde Github
![Github logo](http://davidmogar.leakedbits.com/uploads/github/4fun/wiki/github.png)

A continuación se muestran los comandos necesarios para actualizar el proyecto con los ficheros necesarios:
```
$ cd /var/www/4fun/htdocs
$ wget https://raw.githubusercontent.com/davidmogar/4fun-client/master/client/index.html -P client
$ wget https://raw.githubusercontent.com/davidmogar/4fun-client/master/client/css/reset.css -P client/css
$ wget https://raw.githubusercontent.com/davidmogar/4fun-client/master/client/css/style.css -P client/css
$ wget https://raw.githubusercontent.com/davidmogar/4fun-client/master/panel/index.html -P panel
$ wget https://raw.githubusercontent.com/davidmogar/4fun-client/master/panel/css/reset.css -P panel/css
$ wget https://raw.githubusercontent.com/davidmogar/4fun-client/master/panel/css/style.css -P panel/css
$ wget https://raw.githubusercontent.com/davidmogar/4fun-client/master/panel/assets/grass.png -P panel/assets
$ wget https://raw.githubusercontent.com/davidmogar/4fun-client/master/panel/assets/player-bald.png -P panel/assets
$ wget https://raw.githubusercontent.com/davidmogar/4fun-client/master/panel/assets/player-beard.png -P panel/assets
$ wget https://raw.githubusercontent.com/davidmogar/4fun-client/master/panel/assets/player-young.png -P panel/assets
```