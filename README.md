# RutaXRuta — Medellín

**RutaXRuta** es un **proyecto académico** desarrollado durante un semestre universitario como prototipo (MVP) de una plataforma web de *carpooling* (transporte compartido) enfocada en estudiantes y trabajadores de **Medellín y el Valle de Aburrá**.

El objetivo del proyecto es conectar a **conductores** que realizan trayectos diarios y tienen cupos disponibles en su vehículo con **pasajeros** que comparten una ruta similar, promoviendo una movilidad más económica, colaborativa y sostenible.

> **Estado del proyecto:** Prototipo académico funcional a nivel de demostración. Contiene vulnerabilidades de seguridad, bugs detectados y funcionalidades pendientes documentadas al final de este archivo.

---

## Funcionalidades implementadas

- **Landing page informativa (`src/app/page.js`)**: presentación del proyecto, propuesta de valor, vista previa visual de un viaje (`TripCard`) y diseño responsive.
- **Registro de usuarios (`src/app/registro/page.js` · `POST /api/registro`)**: creación de cuentas en MySQL seleccionando rol (`pasajero` o `conductor`) y registro de placa de vehículo para conductores.
- **Inicio de sesión (`src/app/login/page.js` · `POST /api/login`)**: autenticación contra la tabla `usuarios` y redirección al dashboard.
- **Dashboard por roles (`src/app/dashboard/page.js`)**:
  - **Conductor**: formulario para indicar placa, hora de salida y marcar origen/destino en el mapa para publicar una ruta.
  - **Pasajero**: visualización del listado de viajes disponibles publicados en base de datos.
  - **Diseño responsive**: pestañas `Panel` / `Mapa` en móvil y barra de navegación con menú lateral (`src/components/Navbar.jsx`).
- **Mapa interactivo (`src/components/Mapa.jsx`)**: mapa centrado en Medellín con Leaflet, buscador de direcciones (`leaflet-control-geocoder`) y marcadores SVG personalizados para origen y destino.
- **API de rutas (`src/app/api/rutas/route.js`)**: endpoints `GET` y `POST` para consultar y publicar viajes en MySQL.

---

## Stack tecnológico

- **Frontend / Fullstack:** Next.js 16 (App Router), React 19 (React Compiler), Tailwind CSS v4
- **Mapas:** Leaflet, `react-leaflet`, `leaflet-control-geocoder`
- **UI y animaciones:** Lucide React, Framer Motion
- **Base de datos:** MySQL (`mysql2/promise`)

---

## Estructura del proyecto

```text
rutaxruta/
├── database/
│   └── setup.sql                  # Esquema SQL (usuarios, vehiculos, viajes)
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── login/route.js     # Autenticación de usuarios
│   │   │   ├── registro/route.js  # Registro de usuarios y vehículos
│   │   │   └── rutas/route.js     # Consulta y publicación de viajes
│   │   ├── dashboard/page.js      # Panel principal (conductor / pasajero)
│   │   ├── login/page.js          # Vista de inicio de sesión
│   │   ├── registro/page.js       # Vista de registro
│   │   ├── layout.js              # Layout raíz
│   │   └── page.js                # Landing page
│   ├── components/
│   │   ├── Mapa.jsx               # Mapa interactivo con Leaflet + geocoder
│   │   └── Navbar.jsx             # Barra superior y drawer móvil
│   └── lib/
│       └── db.js                  # Pool de conexiones MySQL
└── package.json
```

---

## Ejecución en local

### Requisitos
- Node.js 20+
- Servidor MySQL en ejecución

### Pasos
1. Clonar el repositorio e instalar dependencias:
   ```bash
   npm install
   ```
2. Crear la base de datos ejecutando el script [`database/setup.sql`](database/setup.sql) en MySQL.
3. Ajustar las credenciales de conexión a MySQL en [`src/lib/db.js`](src/lib/db.js) *(ver sección de seguridad: se recomienda migrarlas a `.env.local`)*.
4. Iniciar el servidor de desarrollo:
   ```bash
   npm run dev
   ```
5. Abrir [http://localhost:3000](http://localhost:3000) en el navegador.

---

## Auditoría técnica: errores y limitaciones encontradas

Al revisar el repositorio al finalizar el semestre, se identificaron los siguientes problemas de seguridad, bugs en el código y funcionalidades incompletas:

### 1. Problemas críticos de seguridad
- **Credenciales de MySQL expuestas en el código (`src/lib/db.js`)**: el usuario y la contraseña de la base de datos están hardcodeados directamente en el repositorio público. Deben moverse a variables de entorno (`.env.local` + `.env.example`) y rotarse.
- **Contraseñas en texto plano (`src/app/api/registro/route.js`, `src/app/api/login/route.js`)**: las contraseñas se almacenan y comparan sin cifrar en MySQL. Debe implementarse hashing seguro con `bcrypt` o `argon2`.
- **Autenticación únicamente en cliente (`localStorage`) y API desprotegida (`src/app/login/page.js`, `src/app/dashboard/page.js`, `src/app/api/rutas/route.js`)**: la sesión se guarda en `localStorage` (`usuarioRutaX`) y los endpoints no verifican identidad ni permisos en servidor. Cualquier cliente puede modificar su `rol` en `localStorage` o enviar un `usuario_id` arbitrario en `POST /api/rutas`. Se requiere manejo de sesión en servidor (cookies `HttpOnly` con JWT o Auth.js/NextAuth).

### 2. Errores funcionales (bugs)
- **Bloqueo al registrar pasajeros (`src/app/registro/page.js`)**: el campo `placa` solo se oculta con CSS (`max-h-0 opacity-0`), pero permanece montado en el DOM con el atributo `required`. Al intentar enviar el formulario como `pasajero`, la validación HTML5 bloquea el envío por un campo obligatorio oculto y vacío.
- **Columnas de base de datos mal mapeadas (`src/app/api/rutas/route.js`, `src/app/dashboard/page.js`)**: `POST /api/rutas` inserta `nombre_conductor` dentro de la columna `origen` y `placa` dentro de `destino`. Aunque el dashboard lee esos mismos campos para mostrar nombre y placa, se pierde la semántica del esquema. Lo correcto es guardar las direcciones reales y obtener el conductor y vehículo mediante `JOIN` con `usuarios` y `vehiculos`.
- **Error de zona horaria al publicar viajes (`src/app/api/rutas/route.js`)**: la fecha de salida se construye con `new Date().toISOString().split('T')[0]` (UTC). En Colombia (UTC-5), cualquier ruta publicada después de las 7:00 PM se guarda con fecha del día siguiente.
- **Registro sin transacción y manejo de errores incompleto (`src/app/api/registro/route.js`, `src/app/api/rutas/route.js`)**:
  - En `/api/registro`, los `INSERT` en `usuarios` y `vehiculos` no están dentro de una transacción SQL: si falla la inserción de la placa (por ejemplo, duplicada), el usuario queda creado sin vehículo. Tampoco se diferencian errores de conflicto (`409`) de errores internos (`500`).
  - En `/api/rutas`, se devuelve `error.message` crudo de MySQL al cliente, exponiendo detalles internos de la base de datos.
  - En `publicarRuta` (`src/app/dashboard/page.js`), no se reinicia `infoExtra` (`placa` y `hora`), no se muestran errores cuando `!res.ok` ni existe estado de carga para evitar envíos duplicados.
- **Problemas de estado y renderizado en Leaflet (`src/components/Mapa.jsx`, `src/app/dashboard/page.js`)**:
  - El `useEffect` del componente `Buscador` omite `onLocationSelect` en sus dependencias, generando un *stale closure* respecto al estado `inicio`.
  - En móvil, el mapa inicia oculto con `hidden` (`display: none`) y al cambiar a la pestaña `Mapa` no se invoca `map.invalidateSize()`, lo que puede provocar tiles incompletos o mal dimensionados.
  - Conflicto de alturas entre el contenedor padre (`clamp(280px, 45vw, 480px)`) y el wrapper interno fijo (`h-[450px]`).
- **Código y librerías sin uso efectivo**:
  - `motion` se importa en `src/app/page.js` sin utilizarse.
  - `<AnimatePresence>` en `src/app/dashboard/page.js` envuelve `<div>` estándar sin componentes `motion.*`.
  - Quedan archivos SVG de plantilla de Next.js en `public/` (`next.svg`, `vercel.svg`, `globe.svg`, `file.svg`, `window.svg`).

### 3. Funcionalidades incompletas
- **Rutas no visibles en el mapa**: el componente `<Mapa />` no recibe el arreglo `rutas` ni dibuja los viajes publicados por conductores; solo muestra los puntos temporales seleccionados por el usuario actual.
- **Sin flujo real de reserva de cupos**: el botón *"Solicitar cupo"* en `src/app/dashboard/page.js` no tiene manejador `onClick`, y `database/setup.sql` no incluye una tabla de `reservas`/`solicitudes` para descontar `cupos_disponibles`.
- **Elementos de UI decorativos sin acción**: botón *"¿Olvidaste tu contraseña?"* en login, *"Unirse al viaje"* en la landing y las opciones *"Mi Perfil"*, *"Configuración"* y *"Notificaciones"* en `src/components/Navbar.jsx`.
- **Rol `ambos` sin soporte en UI**: existe en el `ENUM` de `database/setup.sql`, pero ni el registro ni el dashboard permiten usarlo.

---

## Próximos pasos recomendados

- [ ] Mover credenciales de `src/lib/db.js` a `.env.local` y crear `.env.example`.
- [ ] Hashear contraseñas con `bcrypt` e implementar sesiones seguras en servidor (`HttpOnly` JWT / Auth.js).
- [ ] Corregir el atributo `required` condicional de `placa` en `src/app/registro/page.js`.
- [ ] Corregir el modelo de `/api/rutas` usando `JOIN` con `usuarios`/`vehiculos` y fechas en zona horaria local.
- [ ] Agregar tabla `reservas` en `database/setup.sql` y completar el flujo de solicitud/aceptación de cupos.
- [ ] Renderizar las rutas activas y sus trazados dentro de `src/components/Mapa.jsx`.
