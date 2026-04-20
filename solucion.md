Bring It On

Create a file called song.txt and put there half the text of your favorite song.
Make a commit called "add first half of my favorite song" and send it to the server.
Make sure github has a song.txt file with the lyrics.

This new task is performed immediately after the previous one (I Can Win).

1. Add a .gitignore file to the project and configure it to hide files with the extension .db, .log and directories with the names target or bin.

# Ignore database and log files
*.db
*.log

# Ignore specific build directories
target/
bin/

2. Create a feature branch and add two commits to it

Para crear una rama (branch) en Git tienes un par de opciones dependiendo de si solo quieres crearla o si quieres empezar a trabajar en ella de inmediato.

     2.1. La forma rápida (Crear y saltar a la rama)
Casi siempre que creamos una rama es porque queremos empezar a programar en ella enseguida. Para hacer ambas cosas en un solo paso, usa:

Bash
git checkout -b feature
O, si prefieres la sintaxis más moderna de Git:

Bash
git switch -c feature
(La -b o -c significan "create").

     2.2 Solo crear la rama
Si solo quieres crearla para usarla después, pero prefieres quedarte en la rama donde estás ahora:

Bash
git branch feature
3. ¿Cómo saber si funcionó?
Para verificar que tu rama se creó correctamente y ver en cuál estás posicionado, escribe:

Bash
git branch
La rama que tenga un asterisco (*) y esté resaltada en color es la rama activa.

para cambiar al branch feature
git checkout feature

Un pequeño consejo de "flujo"
Es como cuando estás practicando un solo de guitarra y decides probar una variación diferente sin arruinar la melodía principal; creas una rama para experimentar y, si el resultado suena bien (o el código funciona), luego lo integras al "tema" principal (main).

3. Merge the feature branch in master
- Switch to master: git checkout master
- Merge feature: git merge feature

4. Return to feature and create the arrows.txt file with the following contents:
 - Switch to feature: git checkout feature
- Create arrows.txt with:
     ```
     The ship glides gently on the waves
     As day turns into night
     ```
git add arrows.txt
git commit -m "Add arrows.txt with ship poem"

5. Go to master. Create the arrows.txt file there and add the following text:
- Switch to master: git checkout master
- Create the arrows.txt file
- Add
"
One thousand burning arrows
Fill the starlit sky
"
- git add arrows.txt 
- git merge feature
- When the conflict in arrows.txt appears, edit arrows.txt so it contains all 4 lines in this order:
     ```
     The ship glides gently on the waves
     As day turns into night
     One thousand burning arrows
     Fill the starlit sky

     ```
- Edita el conflicto en el editor git que el programa sugiere. de entre las dos opciones selecciona "accept Combine incoming + current", y despues resolver en el editor. en la parte baja el editor se muestran las lineas propuestas, edita manualamente, separando el segundo parrafo del primero con un enter y cuando quede como quieres lo cierras y continuas con los siguientes pasos:
- git add arrows.txt
- git commit -m "Merge feature into master, resolve arrows.txt conflict with all lines"
- git push



