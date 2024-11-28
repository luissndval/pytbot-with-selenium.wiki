# Descripción del Proyecto
PytBot con Selenium es un framework de automatización diseñado para pruebas funcionales en aplicaciones web, utilizando Selenium y Python. Proporciona herramientas para escribir, organizar y ejecutar pruebas de manera eficiente.

# Características principales:
Soporte para navegadores como Google Chrome y Mozilla Firefox.
Configuración flexible mediante variables de entorno.
Compatible con múltiples sistemas operativos (Windows, macOS, Linux).

# Requisitos Previos
Antes de usar este proyecto, asegúrate de que:

Tienes Python 3.9 o superior instalado.
Has instalado el navegador que deseas usar para las pruebas (Google Chrome o Mozilla Firefox).
Has descargado el ChromeDriver o GeckoDriver correspondiente al navegador elegido.
Tienes instalado Git para clonar el repositorio.
Instalación
Clonar el repositorio

## bash

`git clone https://github.com/luissndval/pytbot-with-selenium.git`

`cd pytbot-with-selenium`

## Configurar un entorno virtual

## Linux/Mac:

## bash

`python -m venv venv`
`source venv/bin/activate`

## Windows:

## bash


`python -m venv venv`
6+
'
`pip install -r requirements.txt`


## Configurar el Driver del Navegador


## Configuración

El archivo environments.env contiene configuraciones clave para personalizar tu entorno de pruebas. Modifica este archivo según sea necesario:


`BROWSER=chrome`
`BASE_URL=https://example.com`

## Drivers de navegador
Asegúrate de que el driver correspondiente al navegador esté disponible y configurado correctamente:

Linux/Mac: Añade el driver al directorio /usr/local/bin o similar.
Windows: Coloca el driver en una carpeta incluida en tu variable de entorno PATH.
**Ejecución de Pr
