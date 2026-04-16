# Cuestionario Práctico - Máquinas Virtuales, Docker y GitHub Actions

## Alumno: Arruabarrena Rocio
## Fecha: 16/04/2026

---

## Máquinas Virtuales

1. ¿Qué es una máquina virtual y para qué se utiliza?
Una maquina virtual es un espacio en la nube o localmente donde podemos administrar recursos. Generalmente nos brindan recursos de hardware y nosotros configuramos el software. Se utiliza para crear diferentes proyectos utilizando otro sistema operativo que el de tu pc, o tambien cuando es un equipo grande donde no todos trabajan con el mismo sistema en sus computadoras, por ende precisan que el proyecto sea creado en un mismo sistema

2. Nombrá dos diferencias entre una máquina virtual y una computadora física.
Una de las diferencias es que las maquinas virtuales pueden estar desplegadas en la nube y poder verla de cualquier lugar, a diferencia de las fisicas que claramente solo pueden estar en un lugar a la vez. 
Otra de las diferencias es que las maquinas virtuales pueden clonarse y tener varias vm's juntas por diferentes motivos, pc fisica podrias tener mas de una pero es mas complicada la idea de clonarla y que sean todas iguales

3. ¿Qué función cumple un hipervisor?
Un hipervisor es el software que permite crear y configurar las maquinas virtuales. Se encarga de el hardware físico y repartirlo entre las vm's, controlando el acceso a CPU, RAM, disco y red 
4. Mencioná dos programas que permitan crear máquinas virtuales
Dos programas que nos permiten crear maquinas virtuales son>
VirtualBox y VMware Workstation.
5. ¿Qué significa asignar 4 GB de RAM a una máquina virtual?
Significa reservar 4 GB de la memoria RAM fIsica para el uso exclusivo de esa VM. Mientras este en ejecucion, esa memoria no va a estar disponible para el sistema operativo de la pc
6. ¿Qué es una imagen ISO y para qué sirve?
Es un archivo que contiene una copia de un disco. Se usa para instalar sistemas operativos en maquinas virtuales sin que sea necesario un disco físico
7. ¿Para qué se utiliza SSH al conectarse a una máquina virtual Linux?
SSH (Secure Shell) se utiliza para acceder de forma remota y segura a la terminal de una máquina virtual Linux. Cifra toda la comunicacion, nos permite ejecutar comandos, transferir archivos y administrar el sistema sin acceder fisicamente. Tambien es la herramienta que utilizamos para conectarnos a una maquina virtual desde la nube

8. Escribí el comando para conectarte por SSH al usuario `admin` en la IP `192.168.1.50`
ssh admin@192.168.1.50
9. ¿Qué significa que una máquina virtual sea efímera?
Que es temporal y descartable: se crea para una tarea especifica y se elimina al terminar. 
10. ¿Qué ventaja tiene usar snapshots en una VM?
Permiten guardar el estado exacto de una VM en un momento justo. Si algo sale mal, se puede revertir al snapshot anterior en segundos, sin reinstalar nada.
---

## Docker

11. ¿Cuál es la diferencia entre imagen Docker y contenedor Docker?
La imagen Docker es una plantilla estatica de solo lectura, mientras que el contenedor es una instancia en ejecucion de una imagen
12. ¿Qué comando muestra los contenedores en ejecución?
El comando que muestra los contenedores en ejecucacion es docker ps
13. ¿Qué comando muestra todos los contenedores, incluso detenidos?
 El comando que muestra los contenedores en ejecucacion, incluso los detenidos es docker ps -a
14. ¿Qué comando se usa para descargar una imagen de Ubuntu?
El comando que se usa para descargar es curl -O (URL)
15. ¿Qué comando crea y ejecuta un contenedor Ubuntu interactivo?
El comando para crear y ejecutar es docker run -it ubuntu bash
16. ¿Qué significa mapear el puerto `8080:80`?
Significa que el puerto 8080 del host redirige trafico al puerto 80 del contenedor. Si alquien quiere entrar a localhost:8080 en la pc local va a correr lo que escucha el servicio en puerto 80.
17. Nombrá tres estados posibles de un contenedor Docker.
Tres estados posibles en docker son "Up", "Paused" y "Exited"
18. ¿Qué comando detiene un contenedor llamado `webapp`?
El comando que detiene es docker stop webapp
19. ¿Qué comando elimina un contenedor llamado `mysql-db`?
El comando que elimina es docker remove mysql-db
20. Escribí un ejemplo simple de `docker run` con nginx exponiendo puerto 8080.
docker run -d -p 8080:80 --name mi-nginx nginx
---

## GitHub Actions

21. ¿Qué es GitHub Actions?
GitHub Action es una herramiento o servicio que brinda GitHub donde nos permite testear los codigos con una maquina virtual

22. ¿Para qué sirve un archivo YAML en GitHub Actions?
El archivo yml tiene la configuracion de lo que yo quiero que escuche y haga el servicio
23. ¿En qué carpeta se guardan los workflows?
Los worflows se guardan dentro de la carpeta .github y dentro de ella otra carpeta de worflows
24. ¿Qué evento ejecuta un workflow cuando se hace push al repositorio?
Esto le indica a GitHub Actions que debe ejecutar el workflow cada vez que se suba codigo (push) a la rama indicada. Si se omite branches, el workflow se dispara ante cualquier push sin importar la rama.
25. ¿Qué hace la action `actions/checkout`?
Funciona como una imagen, hace checkout dentro del codigo
26. ¿Qué hace la action `actions/setup-node`?
Esto instala node en la maquina virtual
27. ¿Para qué sirve automatizar tests en CI/CD?
Para detectar errores automaticamente cada vez que se sube codigo, significa que cada cambio no rompa el codigo existente,y reduce el riesgo de llevar bugs a produccion
28. Escribí una estructura mínima de workflow con `push`.
name: CI
on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Ejecutar script
        run: "Script ejecutado"
29. ¿Qué ventaja tienen las runners efímeras?
Cada ejecucion del pipeline corre en un entorno limpio y descartable. Esto evita que configuraciones o archivos de ejecuciones anteriores contaminen las nuevas, garantizando reproducibilidad y seguridad.
30. ¿Qué pasaría si falla un test en el pipeline?
El pipeline se detiene y marca la ejecucion como fallida. GitHub Actions notifica al equipo y bloquea (si esta configurado) el merge del pull request, impidiendo que el codigo roto llegue a la branch main.
---

## Práctica

31. Escribí el comando para crear una carpeta llamada `proyecto_vm`.
mkdir proyecto_vm
32. Escribí el comando Linux para entrar en esa carpeta.
cd proyecto_vm 
33. Escribí el comando para crear un archivo llamado `app.js`.
touch app.js
34. Escribí un Dockerfile mínimo usando Node.js.
FROM node:latest

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

CMD ["node", "app.js"]
35. Escribí un workflow de GitHub Actions que ejecute `npm install` y `npm test`.

name: Node.js CI

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Configurar Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Instalar dependencias
        run: npm install

      - name: Ejecutar tests
        run: npm test