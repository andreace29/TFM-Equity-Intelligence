# **COMANDOS DE GITHUB**

## **<u>Configurar usuario Git</u>**
Si es la primera vez que se utiliza Git, hay que configurar el nombre y el correo electrónico:
    1. `git config --global user.name "Nombre Usuario"`
    2. `git config --global user.email "correo@ejemplo.com"`


## **<u>Subir código al repositorio</u>**

Es necesario realizar los siguientes pasos en orden:

1. Ir a la ruta donde se tenga la carpeta del proyecto: `cd C:\TFM-Equity-Intelligence`
2. **Si no se ha hecho antes,** inicializar Git: `git init`
3. Añadir los archivos: `git add .` o `git add nombre-archivo`
4. Crear commit: `git commit -m "Comentario del commit"`
5. Si se quiere configurar la rama principal: `git branch -M main`
6. **Si no se ha hecho antes**, conectar la carpeta con el repositorio de GitHub: `git remote add origin https://github.com/andreace29/TFM-Equity-Intelligence.git`
7. Subir los archivos: `git push -u origin main`


## **<u>Descargas cambios</u>**

- Comprobar que no se tienen cambios pendientes: `git status`
- Descargar los cambios: `git pull origin main`


## **<u>Ramas</u>**

- Actualizar la información de las ramas de GitHub: `git fetch origin --prune`
- Consulta ramas remotas: `git branch -r`

- Eliminar una rama local: `git branch -d actividad-python`
- Eliminar rama de GitHub: `git push origin --delete nombre-rama`
