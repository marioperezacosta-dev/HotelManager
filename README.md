# HotelManager — Hospedium

> Aplicación web de gestión hotelera con Spring Boot 4: reservas para el cliente y panel completo para el administrador.

**Demo:** https://hotelmanager-04n8.onrender.com (fuera de horario laboral puede tardar hasta 2 min en arrancar)

![Portada de Hospedium](https://marioperezacosta-dev.github.io/img/hotelmanager.webp)

---

## Qué es

HotelManager es una aplicación para gestionar un hotel: habitaciones, clientes, reservas, servicios y planes de comida. Incluye un área de administración para consultar y actualizar esta información.

Proyecto académico desarrollado aplicando programación orientada a objetos, arquitectura por capas y persistencia con H2.

---

## ✨ Funcionalidades

- 🛏️ **Habitaciones** — Alta, edición, eliminación y consulta de disponibilidad.
- 📅 **Reservas** — Creación, edición y gestión de estados.
- 👤 **Clientes** — Registro, edición y consulta de huéspedes.
- 🧾 **Servicios y planes de comida** — Gestión de extras asociados a la estancia.
- 📊 **Administración** — Consulta de llegadas y habitaciones más utilizadas.

---

## 🛠️ Stack tecnológico

| Tecnología | Uso |
|---|---|
| Java 21 | Lenguaje principal |
| Spring Boot 4 | Framework de aplicación |
| Thymeleaf | Plantillas web del servidor |
| Spring Security | Autenticación y autorización |
| Maven | Gestión de dependencias y compilación |
| H2 Database | Base de datos embebida en memoria |

---

## 🚀 Cómo ejecutar

**Requisito:** Java 21 o superior.

```bash
# En la carpeta del proyecto
./mvnw spring-boot:run
```

En Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

La aplicación estará disponible en `http://localhost:8080`. La base de datos se crea automáticamente al iniciar la aplicación.

---

## 🔑 Usuarios de prueba

| Rol | Usuario | Contraseña |
|-----|---------|------------|
| 🔑 Administrador | `admin` | `admin` |
| 👤 Cliente | `user` | `user` |

Consola H2 → `http://localhost:8080/h2-console`

---

## Qué puede hacer cada rol

### 👤 Cliente (USER)

- Registro y login
- Ver habitaciones disponibles con carrusel de fotos
- Hacer reservas (validación de fechas, aforo y solapamientos incluidos)
- Añadir / quitar servicios extras en una reserva
- Ver el precio actualizado en tiempo real mientras configura la reserva
- Consultar sus reservas y descargar el detalle en PDF
- Cancelar una reserva

### 🔑 Administrador (ADMIN)

Panel completo con gestión CRUD de:

- **Clientes**
- **Habitaciones**
- **Reservas** — incluyendo cambio manual de estado
- **Servicios extras**
- **Planes de comida**

Vistas adicionales:
- Habitaciones más demandadas
- Llegadas previstas para hoy

---

## Lógica de precios

El precio final de una reserva se calcula automáticamente combinando:

```
Precio base de la habitación
  + Ajuste por temporada
  + Plan de comida seleccionado
  + Servicios extras añadidos
─────────────────────────────
= Total de la reserva
```

El resumen se actualiza en tiempo real en el formulario gracias a un pequeño script en JavaScript. Las validaciones de negocio (solapamiento de fechas, aforo máximo) se aplican tanto en frontend como en backend.

---

## Estructura del proyecto

```
src/
├── main/
│   ├── java/.../
│   │   ├── controller/     # Controladores MVC
│   │   ├── model/          # Entidades JPA
│   │   ├── repository/     # Repositorios Spring Data
│   │   └── service/        # Lógica de negocio (BaseService / BaseServiceImpl)
│   └── resources/
│       ├── templates/      # Plantillas Thymeleaf
│       └── static/         # CSS, JS e imágenes
```

---

## Seguridad

Spring Security gestiona la autenticación con dos roles diferenciados (`ADMIN` / `USER`). Se ha implementado un `LoginSuccessHandler` personalizado que redirige a cada rol a su vista correspondiente tras el login.

---

## Notas

- Arquitectura limpia por capas con patrón Service Layer
- Código comentado en las partes más complejas
- Diseño responsive (Bootstrap 5)
- Indicador de carga y mensajes de error claros

---

## 👥 Autor

**Mario Pérez Acosta** · [Portfolio](https://marioperezacosta-dev.github.io) · [GitHub](https://github.com/marioperezacosta-dev) · [LinkedIn](https://www.linkedin.com/in/mario-perez-acosta-0271153a0/)
