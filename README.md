# Blog Django

Proyecto de un blog web desarrollado con Django.

## Descripción

Este repositorio contiene un proyecto Django (`blog_project`) con una aplicación llamada `posts`.
Incluye templates con herencia, archivos estáticos (CSS) y un modelo `Post` guardado en SQLite,
que se administra desde el panel de Django.

## Requisitos

- Python 3.12 o superior
- Git

## Instalación

Clonar el repositorio:

```bash
git clone https://github.com/nancycaceres19/blog_django.git
```

Entrar a la carpeta del proyecto:

```bash
cd blog_django
```

Crear el entorno virtual:

```bash
python -m venv venv
```

Activar el entorno virtual.

En Windows PowerShell:

```bash
.\venv\Scripts\Activate.ps1
```

En Linux o macOS:

```bash
source venv/bin/activate
```

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

Crear la base de datos local:

```bash
python manage.py migrate
```

Ejecutar el servidor de desarrollo:

```bash
python manage.py runserver
```

## Páginas del sitio

- Inicio: http://127.0.0.1:8000/
- Posts (lista dinámica desde la base de datos): http://127.0.0.1:8000/posts/
- Acerca de: http://127.0.0.1:8000/acerca/

## Panel de administración

1. Crear un superusuario (solo la primera vez):

```bash
python manage.py createsuperuser
```

2. Con el servidor encendido, entrar a http://127.0.0.1:8000/admin/ e iniciar sesión.
3. En la sección **Posts** hacer clic en **Agregar** para cargar publicaciones.
4. Solo los posts con estado **Publicado** aparecen en la página `/posts/`.

## Modelo Post

Campos: `titulo`, `contenido`, `autor`, `fecha_creacion` (automática) y `estado`
(borrador, publicado o archivado).

## Aplicaciones

- **posts**: aplicación para manejar las publicaciones del blog.
