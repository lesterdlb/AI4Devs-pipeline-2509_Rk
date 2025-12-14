En este ejercicio vamos a trabajar en la creación de un pipeline en GitHub Actions que nos permitirá pasar unos tests de backend, generar un build y desplegar el backend en un EC2. El pipeline se disparará con un push a una rama con un Pull Request abierto.

# Pre-requisitos:

Para este ejercicio usaremos la capa gratuita de AWS y Github Actions.

# Realiza el ejercicio

Tu misión en este ejercicio es crear un pipeline en GitHub Actions que, tras el trigger "push a una rama con un Pull Request abierto", siga los siguientes pasos:

-   Pase unos tests de backend.
-   Genere un build del backend.
-   Despliegue el backend en un EC2

Para ello, debes seguir estos pasos:

-   Configurar el workflow de GitHub Actions en un archivo .github/workflows/pipeline.yml.
-   Asegúrate de que el pipeline se dispare con un push a una rama con un Pull Request abierto.
