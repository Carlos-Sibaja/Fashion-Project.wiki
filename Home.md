# GitHub Ayudas.
Para que tus colaboradores puedan trabajar en una rama específica en GitHub, si no pueden verla en su repositorio local, ellos deben traer esa rama desde el repositorio remoto. Aquí te explico los pasos que deben seguir:

## 1. Ver las ramas remotas disponibles:
Los colaboradores pueden listar todas las ramas disponibles en el repositorio remoto usando:

**git fetch**
**git branch -r**
Esto actualizará el listado de ramas remotas y permitirá ver todas las ramas existentes en el repositorio remoto.

## 2. Cambiar a la rama remota:
Si los colaboradores quieren trabajar directamente en una rama que existe en GitHub, pueden cambiar a esa rama usando el comando:


**git checkout nombre-de-la-rama**
Si la rama no está disponible localmente, deben usar:


**git checkout -b nombre-de-la-rama origin/nombre-de-la-rama**
Este comando hace dos cosas:

Crea una copia local de la rama remota llamada nombre-de-la-rama.
Cambia automáticamente a esa nueva rama local.

## 3. Actualizar la rama remota si hay cambios:
Una vez que estén trabajando en la rama, para asegurarse de que tienen los cambios más recientes, deben ejecutar:


**git pull origin nombre-de-la-rama**
Este comando traerá cualquier cambio nuevo de la rama remota.

## 4. Pushing cambios a la rama remota:
Una vez que han hecho cambios, pueden enviarlos a la rama remota con:

**git push origin nombre-de-la-rama**
Resumen para tus colaboradores:
Ver las ramas remotas disponibles:

**git fetch**
**git branch -r**
Cambiar a la rama deseada:

**git checkout -b nombre-de-la-rama origin/nombre-de-la-rama**
Traer los últimos cambios:

**git pull origin nombre-de-la-rama**
Subir cambios:

**git push origin nombre-de-la-rama**
De esta forma, tus colaboradores pueden trabajar directamente en la rama que has creado en GitHub, aunque inicialmente no la puedan ver en su repositorio local.
