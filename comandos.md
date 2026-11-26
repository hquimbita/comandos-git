# Comandos Git útiles

## Configuración inicial

- **git --version**: muestra la versión de Git instalada
- **git config --global user.name**: muestra el nombre configurado

## Flujo básico de trabajo

- **git init**: inicia un repositorio en la carpeta actual
- **git status**: muestra el estado de los archivos (untracked, modified, staged)
- **git add archivo**: pasa un archivo al staging area
- **git add .**: pasa todos los cambios al staging area
- **git commit -m "mensaje"**: crea un commit con los cambios del staging area
- **git log**: muestra el historial de commits

## Deshacer cambios

- **git rm --cached archivo**: saca un archivo del staging area sin borrarlo del disco
- **git restore --staged archivo**: deshace el git add de un archivo
- **git restore archivo**: descarta los cambios del working directory (se pierden)