# Ejercicio M7_AE2  
Por Álvaro Ortega Hamel  

**Django con MySQL y Operaciones CRUD**


---

## 📋 Tabla de Contenidos
- [Objetivo del Ejercicio](#objetivo-del-ejercicio)
- [Requisitos Previos](#requisitos-previos)
- [Pasos del Ejercicio](#pasos-del-ejercicio)
  - [1. Instalación de Dependencias](#1-instalación-de-dependencias)
  - [2. Creación del Proyecto Django](#2-creación-del-proyecto-django)
  - [3. Configuración de MySQL](#3-configuración-de-mysql)
  - [4. Creación de la Aplicación `productos`](#4-creación-de-la-aplicación-productos)
  - [5. Definición del Modelo `Producto`](#5-definición-del-modelo-producto)
  - [6. Aplicación de Migraciones](#6-aplicación-de-migraciones)
  - [7. Operaciones CRUD con el ORM](#7-operaciones-crud-con-el-orm)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Ejecutar el Proyecto](#ejecutar-el-proyecto)
- [Solución de Problemas Comunes](#solución-de-problemas-comunes)

---

## 🎯 Objetivo del Ejercicio
Configurar Django para que se conecte a una base de datos MySQL y realizar operaciones CRUD (Crear, Leer, Actualizar, Borrar) utilizando el ORM de Django, siguiendo los pasos detallados a continuación.

---

## 🔧 Requisitos Previos
- Python 3.11 o superior
- MySQL Server instalado y en ejecución
- pip (gestor de paquetes de Python)
- Conocimientos básicos de Django y SQL

---

## 🚀 Pasos del Ejercicio

### 1. Instalación de Dependencias
En tu entorno virtual instala el conector necesario para usar MySQL con Django (`pymysql` como alternativa a `mysqlclient`):

```bash
pip install django pymysql
```

---

### 2. Creación del Proyecto Django
Crea un nuevo proyecto llamado `mi_proyecto`:

```bash
django-admin startproject mi_proyecto
cd mi_proyecto
```

---

### 3. Configuración de MySQL
#### a) Crea una base de datos en MySQL:
```sql
CREATE DATABASE m7_ae2_db;
```

#### b) Configura Django para usar MySQL:
Edita `mi_proyecto/settings.py` y modifica la sección `DATABASES`:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'm7_ae2_db',
        'USER': 'tu_usuario_mysql',
        'PASSWORD': 'tu_contraseña_mysql',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

#### c) Configura `pymysql` como backend:
Abre `mi_proyecto/__init__.py` y agrega:

```python
import pymysql
pymysql.install_as_MySQLdb()
```

---

### 4. Creación de la Aplicación `productos`
Crea una nueva aplicación dentro del proyecto:

```bash
python manage.py startapp productos
```

Agrega `'productos'` a la lista `INSTALLED_APPS` en `mi_proyecto/settings.py`:

```python
INSTALLED_APPS = [
    ...
    'productos',
]
```

---

### 5. Definición del Modelo `Producto`
Dentro de `productos/models.py`, define el modelo `Producto` con los siguientes atributos:

```python
from django.db import models

class Producto(models.Model):
    nombre = models.CharField(max_length=100, unique=True)
    descripcion = models.TextField()
    precio = models.DecimalField(max_digits=10, decimal_places=2)
    stock = models.IntegerField()
    fecha_creacion = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.nombre
```

| Atributo         | Tipo               | Descripción                          |
|------------------|--------------------|--------------------------------------|
| `nombre`         | `CharField`        | Nombre único del producto.           |
| `descripcion`    | `TextField`        | Descripción detallada del producto.  |
| `precio`         | `DecimalField`     | Precio con dos decimales.            |
| `stock`          | `IntegerField`     | Cantidad disponible en inventario.   |
| `fecha_creacion` | `DateTimeField`    | Fecha de creación automática.       |

---

### 6. Aplicación de Migraciones
Genera y aplica las migraciones para crear las tablas en la base de datos:

```bash
python manage.py makemigrations
python manage.py migrate
```

---

### 7. Operaciones CRUD con el ORM
Utiliza la consola interactiva de Django para realizar las siguientes operaciones:

```bash
python manage.py shell
```

#### a) **Crear un producto (Create):**
```python
from productos.models import Producto
p = Producto(nombre="Laptop", descripcion="Laptop de 15 pulgadas", precio=999.99, stock=10)
p.save()
```

#### b) **Consultar el producto (Read):**
```python
producto = Producto.objects.get(nombre="Laptop")
print(producto.nombre, producto.precio, producto.stock)
```

#### c) **Modificar el precio (Update):**
```python
producto.precio = 899.99
producto.save()
```

#### d) **Eliminar el producto (Delete):**
```python
producto.delete()
```

---

## 🗃 Estructura del Proyecto
```
mi_proyecto/
│
├── mi_proyecto/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── ...
│
├── productos/
│   ├── migrations/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
│
└── manage.py
```

---

## 🚀 Ejecutar el Proyecto
Inicia el servidor de desarrollo:

```bash
python manage.py runserver
```

Abre tu navegador y visita: [http://127.0.0.1:8000](http://127.0.0.1:8000)

---

## ⚠ Solución de Problemas Comunes

### Error: `ModuleNotFoundError: No module named 'MySQLdb'`
**Solución:** Asegúrate de tener `pymysql` instalado y configurado en `__init__.py`:
```python
import pymysql
pymysql.install_as_MySQLdb()
```

### Error de Conexión a MySQL
**Solución:** Verifica que MySQL esté en ejecución y que las credenciales en `settings.py` sean correctas.

### Migraciones que Fallan
**Solución:** Borra las migraciones existentes y vuélvelas a crear:
```bash
rm -rf productos/migrations/*
python manage.py makemigrations
python manage.py migrate
```

---

## 📝 Notas Adicionales
- Este ejercicio está diseñado para fines educativos y prácticos.
- Puedes extender el proyecto agregando vistas, plantillas HTML y un panel de administración.
- Para entornos de producción, usa variables de entorno para las credenciales de la base de datos.
