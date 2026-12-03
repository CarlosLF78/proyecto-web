# Mi Proyecto Web

Este proyecto consiste en una página web sencilla desarrollada en HTML5 como práctica para aprender a utilizar **Git** y **GitHub**, gestionar repositorios, trabajar de forma organizada mediante ramas e integrar cambios a través de *Pull Requests*.

## Índice

- [Instalación](#instalación)
- [Estructura](#estructura)
- [Mejoras](#mejoras)
- [Control de versiones](#control-de-versiones)

## Instalación

Para obtener una copia local del proyecto y visualizarlo en tu ordenador, sigue estos pasos:

1. Abre una terminal en tu equipo.
2. Clona el repositorio ejecutando el siguiente comando:

```bash
git clone [https://github.com/CarlosLF78/proyecto-web.git](https://github.com/CarlosLF78/proyecto-web.git)
```

3. Accede a la carpeta del proyecto:

```bash
cd proyecto-web
```

4. Abre el archivo `index.html` haciendo doble clic sobre él (o desde tu navegador web) para visualizar la página.

## Estructura

El repositorio cuenta con la siguiente organización de archivos:

```text
├── index.html          # Página principal con estructura semántica, navegación y tabla informativa
└── README.md           # Documentación general del proyecto y guía de uso
```

## Mejoras

Durante el desarrollo en ramas independientes antes de su integración en `main`, se implementaron las siguientes mejoras:

- **Menú de navegación interno (`<nav>`):** Se añadió una barra de navegación en la parte superior con enlaces internos que permiten desplazarse directamente a las distintas secciones de la página (*Sobre el proyecto*, *Información del proyecto* y *Contacto*).
- **Tabla de información del proyecto (`<table>`):** Se incorporó una sección con una tabla estructurada (`thead` y `tbody`) que resume los elementos principales de la práctica (**HTML**, **Git** y **GitHub**), junto con su descripción y función.

## Control de versiones

- **Utilidad de Git:** Git es un sistema de control de versiones que permite registrar todo el historial de cambios realizados en el código de un proyecto. Facilita revertir errores, revisar versiones anteriores y trabajar de forma segura sin perder información.
- **Diferencia entre Git y GitHub:** **Git** es la herramienta de software que funciona de manera local en nuestro ordenador para gestionar las versiones del proyecto, mientras que **GitHub** es una plataforma en la nube que aloja nuestros repositorios en Internet, permitiendo hacer copias de seguridad remotas, compartir el código y colaborar en equipo.
- **Ventajas de trabajar mediante ramas:** Las ramas permiten desarrollar nuevas funcionalidades (como el menú o la tabla) de forma aislada sin alterar ni poner en riesgo el código estable de la rama principal (`main`). Una vez comprobado que todo funciona correctamente, los cambios se fusionan de manera controlada mediante un *Pull Request*.
