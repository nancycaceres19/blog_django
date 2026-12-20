# Blog Django

Proyecto de un blog web desarrollado con Django.

## Descripción

Proyecto Django (`blog_project`) con una app llamada `posts`. Incluye templates con herencia,
archivos estáticos (CSS), un modelo `Post` en SQLite, panel de administración y un CRUD
completo de posts con imágenes.

## Requisitos

- Python 3.12 o superior
- Git

## Instalación

```bash
git clone https://github.com/nancycaceres19/blog_django.git
cd blog_django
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

Instalar dependencias, crear la base de datos y ejecutar el servidor:

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Operaciones CRUD disponibles

| Operación | URL |
|---|---|
| Listar posts | `/posts/` |
| Ver detalle | `/posts/<id>/` |
| Crear post | `/posts/crear/` |
| Editar post | `/posts/<id>/editar/` |
| Eliminar post (con confirmación) | `/posts/<id>/eliminar/` |

## Manejo de imágenes

- El modelo `Post` tiene un campo `imagen` (`ImageField`, opcional) que guarda los archivos en `media/posts/`.
- En `settings.py` se definieron `MEDIA_URL = '/media/'` y `MEDIA_ROOT = BASE_DIR / 'media'`.
- En `blog_project/urls.py` se sirven los archivos media en desarrollo.
- `posts/forms.py` define `PostForm` (un `ModelForm`) y las vistas de crear y editar reciben `request.FILES`.
- El formulario `post_form.html` usa `enctype="multipart/form-data"`.

## Dependencia nueva

Se instaló **Pillow** (necesaria para `ImageField`). Está en `requirements.txt`.

## Cómo probar la carga de imágenes

1. Ejecutar el servidor y entrar a http://127.0.0.1:8000/posts/crear/
2. Completar el formulario, elegir una imagen y guardar.
3. En la página de detalle se ve la imagen. También se puede cambiar desde **Editar**.

## Panel de administración

Crear un superusuario con `python manage.py createsuperuser` y entrar a http://127.0.0.1:8000/admin/.
