# Proyecto Mi Tienda – Ecommerce Django

Este proyecto corresponde a la entrega final del Módulo 8 – Ecommerce, donde se implementa un catálogo de productos con carrito de compras y gestión de productos para administración.

## 1. Repositorio público

Repositorio del proyecto:  
https://github.com/isitatoledoit-maker/mi-tienda-django

## 2. Requisitos e instalación

- Python 3.10+
- Git

Clonar el repositorio:

```bash
git clone https://github.com/isitatoledoit-maker/mi-tienda-django.git
cd mi-tienda-django
3. Cómo ejecutar en local
Aplicar migraciones:

bash
python manage.py migrate
Crear superusuario (opcional):

bash
python manage.py createsuperuser
Levantar el servidor:

bash
python manage.py runserver
El proyecto quedará disponible en:
http://127.0.0.1:8000/

4. Rutas principales
/products/ – Lista de productos.
/products/crear/ – Crear nuevo producto (solo administrador).
/products/editar/<id>/ – Editar producto existente (solo administrador).
/products/eliminar/<id>/ – Eliminar producto (solo administrador).
/login/ – Inicio de sesión de usuarios (si está configurado en el proyecto).
/logout/ – Cerrar sesión.
/admin/ – Panel de administración de Django.

5. Usuarios de prueba
Administrador:

Usuario: admin

Contraseña: admin123

Cliente:

Usuario: cliente1

Contraseña: cliente123

6. Funcionalidades principales
Autenticación de usuarios (cliente y administrador).

Catálogo de productos con nombre, precio, stock y categoría.

Carrito de compras: agregar, quitar y actualizar cantidades, mostrando subtotal y total.

Registro de órdenes de compra asociadas al usuario autenticado.

Panel de administración para gestionar productos (crear, editar, eliminar).# mi-tienda-django
