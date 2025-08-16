# proyect

#!/bin/bash
# Reemplaza con el nombre de tu repositorio
REPO_NAME="mi-proyecto"
# Crea directorio y entra
mkdir $REPO_NAME
cd $REPO_NAME
# Inicializa Git
git init
# Crea README
echo "# $REPO_NAME" > README.md
# Agrega y commitea
git add .
git commit -m "Primer commit"
# Conecta con GitHub (reemplaza con tu URL)
git remote add origin https://github.com/tu-usuario/$REPO_NAME.git
git push -u origin main
vd
