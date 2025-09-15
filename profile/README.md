# 🗺️ MapeAda
![Estado](https://img.shields.io/badge/estado-completado-green)
![Frontend](https://img.shields.io/badge/frontend-React-blue)
![Backend](https://img.shields.io/badge/backend-ASP.NET_Core-purple)
![Arquitectura](https://img.shields.io/badge/clean%20architecture-hexagonal-white)

**MapeAda** es una **aplicación web desarrollada en equipo** como parte de la asignatura **Ingeniería del Software** de la EINA, Universidad de Zaragoza.

Su objetivo es facilitar la **reserva y gestión de espacios** del edificio Ada Byron, ubicado en el campus Río Ebro de la Universidad de Zaragoza, mediante un **mapa interactivo** que permite visualizar y seleccionar espacios disponibles para estudiantes y trabajadores.

## 🚀 Características principales

- **Mapa interactivo** del edificio con visualización por plantas y filtrado por tipo de espacio.
- **Gestión de reservas** con validación automática de disponibilidad y restricciones.
- **Roles y permisos** para usuarios, con opciones avanzadas para gerentes.
- **Notificaciones** cuando una reserva se vuelve inválida o es eliminada.
- **Arquitectura modular** siguiendo principios de *Domain-Driven Design* y *Clean Architecture*.
- **Despliegue en la nube** mediante Render y contenedores Docker.

## 🖼️ Vista previa

### Pantalla principal
![Pantalla principal](./images/home.png)  

### Información de un espacio
![Detalle de espacio](./images/detalle-espacio.png)

### Proceso de reserva de un espacio
![Proceso de reserva - Paso 1](./images/proceso-reserva-1.png)
![Proceso de reserva - Paso 2](./images/proceso-reserva-2.png)
![Proceso de reserva - Paso 3](./images/proceso-reserva-3.png)
![Proceso de reserva - Paso 4](./images/proceso-reserva-4.png)

### Editar información de un espacio
![Edición espacio](./images/editar-espacio.png)

### Reservas del usuario
![Reservas usuario](./images/reservas-usuario.png)

### Reservas vivas (vista gerente)
![Reservas vivas](./images/reservas-vivas.png)


## 📂 Repositorios del proyecto

- [**MapeAda-Frontend**](https://github.com/UNIZAR-30249-2025-MapeAda-Frontend) – Interfaz de usuario (React)
- [**MapeAda-Backend**](https://github.com/UNIZAR-30249-2025-MapeAda-Backend) – Lógica de negocio y API REST (ASP.NET Core)
- [**MapeAda-Middleware**](https://github.com/UNIZAR-30249-2025-MapeAda-Middleware) – Autenticación, autorización y validación rápida de DTOs
- [**MapeAda-Pygeoapi**](https://github.com/UNIZAR-30249-2025-MapeAda-Pygeoapi) – Servidor Pygeoapi para servir datos geoespaciales

## 🏗️ Arquitectura

El proyecto sigue una **arquitectura hexagonal** (Clean Architecture), con cuatro capas principales:

- **Domain:** Entidades, objetos valor, agregados y políticas de negocio.
- **Application:** Orquestación de casos de uso y validación de operaciones.
- **Infrastructure:** Persistencia con Entity Framework Core, autenticación y servicios auxiliares.
- **API:** Controladores HTTP que exponen la funcionalidad a clientes externos.

## 🛠️ Tecnologías usadas

- **Frontend:** React + Leaflet + Figma (diseño)
- **Backend:** ASP.NET Core + EntityFramework Core
- **Base de datos:** PostgreSQL + PostGIS (Code-First con Migrations)
- **Infraestructura:** Docker + Render
- **Control de versiones:** Git + GitHub
- **Testing:** NUnit, Coverlet
- **Otros:** pygeoapi, AutoMapper, JsonPatch, ErrorOr

## ⚙️ Instalación y ejecución en local

> Requisitos:
> - **PostgreSQL 14+** con **PostGIS**
> - **Node.js 18+** y **npm**
> - **.NET SDK 8.0+**

### 1. Backend

Configura el archivo **appsettings.json** (ConnectionStrings > DefaultConnection) y ejecuta el backend.
```
"DefaultConnection": "Host=localhost;Port=5432;Database=mapeada;Username=postgres;Password=postgres;Pooling=true;"
```

> Al ejecutar el Backend, este creará y poblará automáticamente la BD con los espacios del edificio y un usuario:
> - Correo: admin@example.com
> - ID: 999999
> - Rol: gerente

### 2. Middleware

Configura el archivo **appsettings.json** con la URL correspondiente del servidor Backend(BackendConfiguration > BaseUrl) y ejecuta el Middleware en paralelo con el Backend.

### 3. PyGeoAPI

Levanta el servidor siguiendo las instrucciones de instalación y configuración disponibles en https://pygeoapi.io/ y edita el apartado de resources del archivo config.yml por lo siguiente:

```json
resources:
    espacios:
        type: collection
        title: "Espacios Ada Byron"
        description: "Datos de los espacios del edificio Ada Byron"
        keywords:
            - eina
            - espacios
            - geojson
        extents:
            spatial:
                bbox: [-0.889, 41.683, -0.887, 41.684]
                crs: "http://www.opengis.net/def/crs/OGC/1.3/CRS84"
        providers:
            - type: feature
              name: PostgreSQL
              data:
                host: 127.0.0.1
                port: 5432
                dbname: mapeada
                user: postgres
                password: postgres
                search_path: [public]
              id_field: id
              table: espacios
              geom_field: wkb_geometry
```
### 4. Frontend

Crea un archivo .env con las URLs correspondientes del Middleware y el servidor de pygeoapi y ejecuta el Frontend.

```
VITE_API_URL=URL_DEL_MIDDLEWARE
VITE_PYGEOAPI_URL=URL_DEL_SERVIDOR_PYGEOAPI
```

## 👥 Equipo

- **Lizer Bernad**  
- **Miguel Granel**  
- **Lucía Morales**  
- **Elizabeth Lilai Naranjo**  
