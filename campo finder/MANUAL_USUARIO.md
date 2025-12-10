# 📘 Manual de Usuario - Campo Finder

## Sistema de Reservación de Canchas Sintéticas

**Versión:** 1.0  
**Fecha:** Diciembre 2025  
**Plataforma:** Web (Navegadores modernos: Chrome, Firefox, Safari, Edge)

---

## 📋 Tabla de Contenidos

1. [Introducción](#introducción)
2. [Requisitos del Sistema](#requisitos-del-sistema)
3. [Acceso al Sistema](#acceso-al-sistema)
4. [Tipos de Usuario](#tipos-de-usuario)
5. [Manual para Usuarios (Jugadores)](#manual-para-usuarios-jugadores)
6. [Manual para Dueños de Canchas](#manual-para-dueños-de-canchas)
7. [Manual para Administradores](#manual-para-administradores)
8. [Preguntas Frecuentes (FAQ)](#preguntas-frecuentes-faq)
9. [Solución de Problemas](#solución-de-problemas)
10. [Contacto y Soporte](#contacto-y-soporte)

---

## 🎯 Introducción

### ¿Qué es Campo Finder?

Campo Finder es una plataforma web innovadora diseñada para facilitar la **búsqueda y reserva de canchas deportivas sintéticas** en Soacha, Colombia. Nuestro sistema conecta a jugadores con los mejores espacios deportivos, permitiendo reservas rápidas, seguras y sin complicaciones.

### Características Principales

✅ **Exploración Intuitiva**: Visualiza todas las canchas disponibles con información detallada  
✅ **Reservas Instantáneas**: Reserva tu cancha en menos de 2 minutos  
✅ **Sistema de Favoritos**: Guarda tus canchas preferidas para acceso rápido  
✅ **Gestión Completa**: Los dueños pueden administrar sus canchas y reservas  
✅ **Panel de Control**: Estadísticas y métricas en tiempo real  
✅ **Diseño Responsive**: Funciona perfectamente en celulares, tablets y computadoras  
✅ **Geolocalización**: Ordena canchas por cercanía a tu ubicación

### Misión del Proyecto

Transformar la experiencia deportiva digitalizando el proceso de reserva de canchas, mejorando la gestión de instalaciones, promoviendo el deporte y modernizando el acceso a espacios deportivos.

---

## 💻 Requisitos del Sistema

### Hardware Mínimo
- **Computadora**: Intel Core i3 o equivalente, 4GB RAM
- **Celular**: Android 8.0+ / iOS 12.0+
- **Conexión a Internet**: Banda ancha de al menos 2 Mbps

### Navegadores Compatibles
- ✅ Google Chrome 90+
- ✅ Mozilla Firefox 88+
- ✅ Safari 14+
- ✅ Microsoft Edge 90+
- ✅ Opera 76+

### Permisos Requeridos
- 📍 **Ubicación** (opcional): Para ordenar canchas por cercanía
- 🍪 **Cookies**: Para mantener tu sesión activa
- 💾 **Almacenamiento local**: Para guardar preferencias

---

## 🚀 Acceso al Sistema

### Registro de Nueva Cuenta

1. **Acceder a la página principal**
   - Abre tu navegador y ve a: `http://localhost:5000` (desarrollo) o la URL de producción
   - Haz clic en el botón **"Registrarse"** en la barra de navegación

2. **Completar el formulario de registro**
   ```
   📝 Nombre completo: Tu nombre y apellido
   📧 Correo electrónico: ejemplo@correo.com
   🎂 Edad: Debes ser mayor de 18 años
   🔑 Contraseña: Mínimo 6 caracteres
   📍 Dirección (opcional): Tu ubicación aproximada
   👤 Tipo de cuenta: Usuario (Jugador) o Dueño (si tienes canchas)
   ```

3. **Confirmar registro**
   - Lee los términos y condiciones
   - Haz clic en **"Crear cuenta"**
   - Serás redirigido automáticamente a tu dashboard

### Inicio de Sesión

1. **Acceder al login**
   - Haz clic en **"Iniciar Sesión"** en la página principal

2. **Ingresar credenciales**
   ```
   📧 Correo: Tu correo registrado
   🔑 Contraseña: Tu contraseña
   ```

3. **Iniciar sesión**
   - Haz clic en **"Entrar"**
   - Serás redirigido según tu tipo de usuario:
     - **Usuario**: Dashboard de jugador
     - **Dueño**: Dashboard de dueño
     - **Administrador**: Panel administrativo

### Recuperación de Contraseña

⚠️ **Nota**: Actualmente en desarrollo. Si olvidas tu contraseña, contacta al administrador del sistema.

---

## 👥 Tipos de Usuario

Campo Finder tiene **tres tipos de usuarios** con diferentes permisos y funcionalidades:

### 1. 👟 Usuario (Jugador)
**Capacidades:**
- Explorar y buscar canchas
- Hacer reservas
- Gestionar sus propias reservas
- Guardar canchas favoritas
- Ver estadísticas de juego (si disponible)

### 2. 🏟️ Dueño de Cancha
**Capacidades:**
- Todas las de Usuario
- Agregar y gestionar canchas
- Ver reservas de sus canchas
- Configurar horarios y precios
- Ver estadísticas e ingresos

### 3. 👨‍💼 Administrador
**Capacidades:**
- Gestión completa de usuarios
- Gestión completa de canchas
- Ver todas las reservas del sistema
- Acceso a estadísticas globales
- Eliminar contenido inapropiado

---

## 👟 Manual para Usuarios (Jugadores)

### 🎯 Dashboard Principal

Cuando inicias sesión como usuario, verás tu **Dashboard Personal** con:

#### Sección de Estadísticas
```
📊 Tarjetas de Estadísticas:
┌─────────────────────────┐
│ Total Reservas: XX      │
│ Historial completo      │
└─────────────────────────┘

┌─────────────────────────┐
│ Próximas Reservas: XX   │
│ Confirmadas pendientes  │
└─────────────────────────┘

┌─────────────────────────┐
│ Canchas Favoritas: XX   │
│ Guardadas               │
└─────────────────────────┘
```

#### Accesos Rápidos
- 🔍 **Explorar**: Buscar canchas disponibles
- 📋 **Reservas**: Ver tu historial de reservas
- ❤️ **Favoritos**: Acceso rápido a tus canchas guardadas
- 👤 **Mi Perfil**: Editar información personal

---

### 🔍 Explorar Canchas

#### Cómo Buscar Canchas

1. **Acceder a Explorar**
   - Desde el dashboard, haz clic en **"Explorar"**
   - O desde la página principal, baja hasta la sección de canchas

2. **Visualizar Canchas Disponibles**
   Cada tarjeta de cancha muestra:
   ```
   📸 Imagen de la cancha
   ⭐ Calificación (estrellas)
   📍 Ubicación/Dirección
   ⏰ Horarios de funcionamiento
   💰 Precio por hora
   🏷️ Etiquetas: Sintética, Iluminada, 5 vs 5
   ```

3. **Ordenar por Cercanía** (Función GPS)
   - Haz clic en el botón **"📍 Ordenar por Cercanía"**
   - Acepta los permisos de ubicación en tu navegador
   - Las canchas se reordenarán mostrando las más cercanas primero
   - Verás un badge con la distancia en kilómetros

4. **Agregar a Favoritos**
   - Haz clic en el ícono de corazón ❤️ en cualquier tarjeta
   - La cancha se agregará instantáneamente a tus favoritos
   - El corazón se llenará de color rojo

---

### 📅 Hacer una Reserva

#### Proceso Paso a Paso

**Paso 1: Seleccionar Cancha**
1. Navega por las canchas disponibles
2. Haz clic en el botón **"Reservar"** en la cancha que te interesa

**Paso 2: Completar Formulario de Reserva**
```
Formulario de Reserva:
─────────────────────────────────────
📅 Fecha:
   └─ Calendario interactivo
   └─ No puedes reservar fechas pasadas
   └─ Selecciona el día deseado

⏰ Horario:
   └─ Menú desplegable con horarios disponibles
   └─ Ejemplo: 18:00 - 19:00
   └─ Horarios ocupados no aparecerán

📞 Número de Contacto (opcional):
   └─ Tu teléfono para confirmación
   └─ Formato: +57 XXX XXX XXXX

💬 Mensaje Adicional (opcional):
   └─ Comentarios especiales
   └─ Ejemplo: "¿Incluyen balón?"
```

**Paso 3: Confirmar Reserva**
1. Revisa toda la información
2. Haz clic en **"Confirmar Reserva"**
3. Verás un mensaje de confirmación: "¡Reserva confirmada!"
4. Serás redirigido a **"Mis Reservas"**

#### Información Importante sobre Reservas
- ⚠️ El pago se realiza **en el lugar** al momento de llegar
- ⏰ Llega **15 minutos antes** de tu horario reservado
- 📱 Guarda tu número de reserva para presentarlo
- 🎫 No es necesario imprimir comprobantes

---

### 📋 Gestionar Mis Reservas

#### Ver Historial de Reservas

1. **Acceder a Mis Reservas**
   - Desde el dashboard, haz clic en **"Reservas"**
   - O usa el menú superior: **Usuario → Mis Reservas**

2. **Información Mostrada**
   Cada reserva incluye:
   ```
   🏟️ Nombre de la cancha
   📅 Fecha de reserva
   ⏰ Horario reservado
   💰 Precio total
   📍 Dirección de la cancha
   🏷️ Estado: Pendiente / Completada
   📊 Estadísticas del partido (si disponible):
      ⚽ Goles Equipo 1: X
      ⚽ Goles Equipo 2: X
      🟨 Tarjetas Amarillas: X
      🟥 Tarjetas Rojas: X
   ```

#### Cancelar una Reserva

1. **Ubicar la reserva** en tu lista
2. Haz clic en el botón **"Cancelar Reserva"**
3. Confirma la cancelación en el mensaje que aparece
4. ⚠️ **Solo puedes cancelar reservas futuras** (fecha mayor o igual a hoy)
5. La reserva desaparecerá de tu lista instantáneamente

#### Filtrar Reservas

Las reservas se organizan automáticamente por:
- **Más recientes primero**: Ordenadas por fecha y horario descendente
- **Código de colores**:
  - 🟢 Verde: Reserva activa/futura
  - ⚪ Gris: Reserva pasada/completada

---

### ❤️ Gestionar Favoritos

#### Agregar a Favoritos

**Desde Explorar:**
1. Encuentra la cancha que te gusta
2. Haz clic en el ícono de corazón ❤️
3. Verás un mensaje: "Agregado a favoritos"

**Verificar que se agregó:**
- El corazón cambia de vacío a lleno
- El color cambia a rojo

#### Ver Mis Favoritos

1. **Acceder a Favoritos**
   - Dashboard → **"Favoritos"**
   - Menú superior → **Usuario → Favoritos**

2. **Tarjetas de Favoritos**
   Cada favorita muestra:
   ```
   📸 Imagen
   ⭐ Calificación
   📝 Descripción breve
   ⏰ Horarios
   💰 Precio
   🎯 Botón "Reservar Ahora"
   ❌ Botón para eliminar de favoritos
   ```

#### Eliminar de Favoritos

**Opción 1: Desde la lista de favoritos**
1. Ve a **"Favoritos"**
2. Haz clic en el corazón rojo ❤️ en la cancha
3. Se eliminará instantáneamente

**Opción 2: Desde Explorar**
1. Si el corazón está lleno (rojo), haz clic nuevamente
2. Se vaciará y la cancha se quitará de favoritos

---

### 👤 Mi Perfil

#### Ver Información del Perfil

1. **Acceder al Perfil**
   - Dashboard → **"Mi Perfil"**
   - Menú superior → **Usuario → Perfil**

2. **Información Visible**
   ```
   📊 Estadísticas Personales:
   ├─ Total de Reservas Realizadas
   ├─ Canchas Visitadas (únicas)
   └─ Miembro desde: [Fecha de registro]

   👤 Información Personal:
   ├─ Nombre completo
   ├─ Correo electrónico
   ├─ Edad
   └─ Dirección
   ```

#### Editar Perfil

1. **En la página de perfil**, edita los campos:
   ```
   📝 Nombre: Tu nombre completo
   📧 Correo: Tu email de contacto
   🎂 Edad: Tu edad actual
   📍 Dirección: Tu dirección (opcional)
   🔐 Nueva Contraseña: (opcional, mínimo 6 caracteres)
   ```

2. **Guardar Cambios**
   - Haz clic en **"Actualizar Perfil"**
   - Verás el mensaje: "Perfil actualizado exitosamente"

⚠️ **Importante**: Si cambias tu contraseña, asegúrate de recordarla. No hay recuperación automática.

---

### 🏠 Navegación en la Página Principal

#### Secciones de la Página Home

**1. Hero Section (Encabezado Principal)**
```
┌──────────────────────────────────────┐
│  🏟️ Campo Finder                     │
│  Juega como un profesional          │
│                                      │
│  [📍 Ver Canchas]                   │
│                                      │
│  📊 Estadísticas:                   │
│  • 10+ Canchas                      │
│  • Reservas 24/7                    │
│  • 100% Seguro                      │
└──────────────────────────────────────┘
```

**2. Canchas Disponibles**
- Grid de todas las canchas
- Funcionalidad de ordenar por cercanía
- Filtros visuales y búsqueda

**3. Canchas Favoritas** (si has iniciado sesión)
- Acceso rápido a tus favoritas
- Botón directo para reservar

**4. Cómo Funciona**
```
Paso 1: Explora Canchas
├─ Usa mapas interactivos
├─ Ve precios y disponibilidad
└─ Revisa calificaciones

Paso 2: Reserva Rápido
├─ Selecciona fecha y horario
├─ Confirma instantáneamente
└─ Sin llamadas ni esperas

Paso 3: ¡A Jugar! ⚽
├─ Llega al lugar
├─ Paga en el sitio
└─ Disfruta el partido
```

**5. Quiénes Somos**
- Modales interactivos con información sobre:
  - Nuestro Equipo
  - El Origen del Proyecto
  - Nuestra Misión
  - El Proyecto Inicial
  - Nuestro Impacto

---

### 📱 Uso en Dispositivos Móviles

#### Optimizaciones Móviles

Campo Finder está **completamente optimizado** para celulares:

✅ **Diseño Responsive**: Se adapta a cualquier tamaño de pantalla  
✅ **Navegación Táctil**: Botones grandes y fáciles de tocar  
✅ **Carga Rápida**: Imágenes optimizadas y efectos reducidos  
✅ **Menú Hamburguesa**: Navegación colapsable en pantallas pequeñas  
✅ **Gestos**: Desliza para ver más canchas

#### Consejos para Móviles

1. **Activar Ubicación**: Para la función de cercanía
2. **Usar Wi-Fi**: Para mejor experiencia al cargar imágenes
3. **Agregar a Inicio**: 
   - Chrome: Menú → "Agregar a pantalla de inicio"
   - Safari: Compartir → "Agregar a pantalla de inicio"
4. **Notificaciones**: Habilita notificaciones del navegador para recordatorios

---

## 🏟️ Manual para Dueños de Canchas

### 🎯 Dashboard de Dueño

Cuando inicias sesión como dueño, accedes a un **panel completo de gestión**:

#### Estadísticas Principales

```
📊 Tarjetas de Métricas:
┌──────────────────────────┐  ┌──────────────────────────┐
│ 🏟️ Total Canchas: XX    │  │ 📅 Reservas Mes: XX     │
│ Activas y publicadas     │  │ Este mes                │
└──────────────────────────┘  └──────────────────────────┘

┌──────────────────────────┐  ┌──────────────────────────┐
│ 💰 Ingresos: $XXX,XXX    │  │ 📊 Ocupación: XX%       │
│ Del mes actual           │  │ Tasa promedio           │
└──────────────────────────┘  └──────────────────────────┘
```

#### Accesos Rápidos
- ➕ **Agregar Cancha**: Publicar nueva cancha
- 🏟️ **Mis Canchas**: Gestionar canchas existentes
- 📋 **Ver Reservas**: Consultar reservas recientes
- 👤 **Mi Perfil**: Editar información personal

---

### ➕ Agregar Nueva Cancha

#### Proceso Completo

**Paso 1: Acceder al Formulario**
1. Dashboard → **"Agregar Cancha"**
2. O menú superior → **Dueño → Agregar Cancha**

**Paso 2: Completar Información Básica**
```
Formulario de Nueva Cancha:
─────────────────────────────────────

📝 Nombre de la Cancha:
   └─ Ejemplo: "Cancha La 72 - Sintética"
   └─ Debe ser único y descriptivo

💰 Precio por Hora:
   └─ Solo números
   └─ Ejemplo: 80000 (sin puntos ni comas)
   └─ Formato de salida: $80.000

📄 Descripción:
   └─ Detalles de la cancha
   └─ Servicios incluidos
   └─ Ejemplo: "Cancha de fútbol 5 sintética, 
              iluminación LED, baños, parqueadero"

📍 Dirección:
   └─ Dirección completa y específica
   └─ Ejemplo: "Calle 72 #45-32, Soacha Centro"
   └─ Importante para el GPS
```

**Paso 3: Configurar Horarios**
```
⏰ Horarios de Funcionamiento:

Hora de Apertura:
   └─ Formato 24h: 06:00

Hora de Cierre:
   └─ Formato 24h: 22:00
   └─ Debe ser posterior a la apertura
```

**Paso 4: Subir Imagen**
```
📸 Imagen de la Cancha:
   ├─ Formatos aceptados: JPG, PNG, GIF, WEBP
   ├─ Tamaño recomendado: 1200x800 px
   ├─ Peso máximo: 5MB
   └─ Consejos:
      • Toma foto en día soleado
      • Muestra toda la cancha
      • Evita sombras o personas
```

**Paso 5: Publicar**
1. Revisa toda la información
2. Haz clic en **"Agregar Cancha"**
3. Mensaje de confirmación: "Cancha 'Nombre' agregada exitosamente"
4. Redirección automática al dashboard

#### Errores Comunes y Soluciones

❌ **"La hora de cierre debe ser posterior a la hora de apertura"**
- Solución: Verifica que hora_cierre > hora_apertura

❌ **"Error al subir imagen"**
- Solución: Verifica el formato y tamaño del archivo

❌ **"El precio debe ser un número válido"**
- Solución: Ingresa solo números sin símbolos

---

### 🏟️ Gestionar Mis Canchas

#### Ver Lista de Canchas

1. **Acceder a Mis Canchas**
   - Dashboard → **"Mis Canchas"**
   - Vista de todas tus canchas publicadas

2. **Información por Cancha**
   ```
   Cada tarjeta muestra:
   ├─ 📸 Imagen principal
   ├─ 📝 Nombre
   ├─ 💰 Precio por hora
   ├─ 📍 Dirección
   ├─ ⏰ Horarios de funcionamiento
   └─ 🔧 Botones de acción:
      ├─ ✏️ Editar
      └─ 🗑️ Eliminar
   ```

#### Editar Cancha Existente

**Paso 1: Seleccionar Cancha**
1. En "Mis Canchas", busca la cancha a editar
2. Haz clic en el botón **"✏️ Editar"**

**Paso 2: Modificar Información**
- Formulario precargado con datos actuales
- Modifica los campos que necesites:
  ```
  ✏️ Puedes cambiar:
  ├─ Nombre
  ├─ Precio
  ├─ Descripción
  ├─ Dirección
  ├─ Horarios
  └─ Imagen (subir nueva si deseas)
  ```

**Paso 3: Guardar Cambios**
1. Haz clic en **"Actualizar Cancha"**
2. Confirmación: "Cancha 'Nombre' actualizada exitosamente"
3. Los cambios son **inmediatos** en el sistema

#### Eliminar Cancha

⚠️ **Advertencia**: Esta acción es **permanente** y no se puede deshacer.

**Proceso:**
1. En "Mis Canchas", ubica la cancha
2. Haz clic en **"🗑️ Eliminar"**
3. Confirma en el mensaje de advertencia
4. La cancha y todas sus reservas asociadas se eliminan
5. Mensaje: "Cancha 'Nombre' eliminada exitosamente"

**Consideraciones antes de eliminar:**
- ❌ Se pierden todas las reservas asociadas
- ❌ Los usuarios no podrán ver el historial
- ❌ No se puede recuperar
- ✅ Mejor opción: Editar y marcar como "No disponible" en la descripción

---

### 📋 Ver y Gestionar Reservas

#### Acceder a Reservas

1. Dashboard → **"Ver Reservas"**
2. Vista de todas las reservas de tus canchas

#### Información de Reservas

Tabla completa con:
```
Columnas:
├─ 🆔 ID Reserva
├─ 🏟️ Cancha
├─ 📅 Fecha
├─ ⏰ Horario
├─ 👤 Usuario (nombre y correo)
├─ 📞 Número de contacto
├─ 💬 Mensaje adicional
├─ 🏷️ Estado (Confirmada/Completada)
└─ 🎮 Acciones:
   └─ Ver en vivo (para partidos activos)
```

#### Filtrar y Ordenar

Las reservas se organizan automáticamente:
- **Más recientes primero**: Por fecha descendente
- **Filtro por estado**:
  - 🟢 Activas: Futuras o del día actual
  - ⚪ Pasadas: Ya completadas

#### Modo "Partido en Vivo"

Para reservas activas (del día de hoy), puedes:

1. **Acceder al modo en vivo**
   - Haz clic en **"Ver en vivo"** en cualquier reserva activa

2. **Registrar Estadísticas en Tiempo Real**
   ```
   Panel de Control del Partido:
   ┌────────────────────────────────────┐
   │  ⚽ Goles Equipo 1:  [+ -]         │
   │  ⚽ Goles Equipo 2:  [+ -]         │
   │  🟨 Tarjetas Amarillas: [+ -]     │
   │  🟥 Tarjetas Rojas: [+ -]         │
   └────────────────────────────────────┘
   ```

3. **Actualizar Marcador**
   - Haz clic en **[+]** para incrementar
   - Haz clic en **[-]** para decrementar
   - Los cambios se guardan automáticamente
   - Los usuarios pueden ver estas estadísticas en su historial

**Beneficios del Modo en Vivo:**
- 📊 Registra datos del partido
- 🏆 Genera estadísticas para los jugadores
- 📱 Engagement con tus clientes
- 📈 Valor agregado a tu servicio

---

### 💰 Estadísticas e Ingresos

#### Panel de Métricas

El dashboard te muestra **automáticamente**:

**1. Métricas de Canchas**
```
🏟️ Total de Canchas Activas
   └─ Número de canchas publicadas
   └─ Solo cuenta las que tienes activas
```

**2. Métricas de Reservas**
```
📅 Reservas del Mes Actual
   └─ Cuenta desde el día 1 del mes
   └─ Solo reservas confirmadas
   └─ Se actualiza en tiempo real
```

**3. Ingresos Estimados**
```
💰 Ingresos del Mes
   └─ Suma de todas las reservas del mes
   └─ Basado en precio x hora de cada reserva
   └─ Formato: $XXX.XXX
   └─ ⚠️ Recuerda: Pago es presencial
```

**4. Tasa de Ocupación**
```
📊 Porcentaje de Ocupación
   └─ Fórmula: (Reservas / (Canchas × 30 días)) × 100
   └─ Te indica qué tan utilizadas están tus canchas
   └─ Meta recomendada: 60-80%
```

#### Consejos para Aumentar Ingresos

💡 **Tips para Dueños:**
1. **Actualiza fotos regularmente**: Canchas con buenas fotos reciben +40% más reservas
2. **Responde rápido**: Los usuarios valoran la atención
3. **Horarios flexibles**: Ofrece horarios tempranos y tardíos
4. **Promociones**: Considera descuentos para reservas recurrentes
5. **Mantén limpio**: Buen mantenimiento = Mejores reseñas
6. **Iluminación**: Canchas iluminadas tienen más demanda nocturna

---

### 👤 Perfil de Dueño

#### Editar Información Personal

1. **Acceder al Perfil**
   - Dashboard → **"Mi Perfil"**

2. **Información Editable**
   ```
   📝 Nombre completo
   📧 Correo electrónico
   🎂 Edad
   📍 Dirección comercial
   🔐 Nueva contraseña (opcional)
   ```

3. **Guardar Cambios**
   - Botón **"Actualizar Perfil"**
   - Confirmación instantánea

#### Estadísticas Personales

Tu perfil también muestra:
- 🏟️ **Canchas Registradas**: Total de canchas activas
- 📅 **Total de Reservas**: Todas las reservas recibidas
- 📊 **Rendimiento**: Métricas de uso

---

## 👨‍💼 Manual para Administradores

### 🎯 Panel de Administración

Los administradores tienen **acceso completo** al sistema:

#### Dashboard Administrativo

```
📊 Estadísticas Globales:
┌──────────────────────────┐  ┌──────────────────────────┐
│ 👥 Total Usuarios: XXX   │  │ 🏟️ Total Canchas: XX    │
└──────────────────────────┘  └──────────────────────────┘

┌──────────────────────────┐  ┌──────────────────────────┐
│ 🏢 Dueños: XX            │  │ 📅 Reservas: XXXX        │
└──────────────────────────┘  └──────────────────────────┘

📋 Actividad Reciente:
   └─ Últimas 5 reservas del sistema
   └─ Con detalles de usuario, cancha, fecha
```

#### Menú de Administración

Acceso a:
- 👥 **Gestión de Usuarios**
- 🏟️ **Gestión de Canchas**
- 📋 **Gestión de Reservas**
- 📊 **Reportes y Estadísticas**

---

### 👥 Gestión de Usuarios

#### Ver Todos los Usuarios

1. **Acceder**
   - Panel Admin → **"Usuarios"**

2. **Tabla de Usuarios**
   ```
   Columnas Mostradas:
   ├─ 🆔 ID
   ├─ 📝 Nombre
   ├─ 📧 Correo
   ├─ 🎂 Edad
   ├─ 🏷️ Rol (Usuario/Dueño/Admin)
   └─ 🔧 Acciones:
      ├─ ✏️ Editar
      └─ 🗑️ Eliminar
   ```

#### Editar Usuario

**Proceso:**
1. En la lista de usuarios, haz clic en **"✏️ Editar"**
2. Formulario con todos los datos:
   ```
   ✏️ Datos Editables:
   ├─ Nombre
   ├─ Correo
   ├─ Edad
   ├─ Rol (Usuario/Dueño/Admin)
   └─ Nueva Contraseña (opcional)
   ```
3. Haz clic en **"Actualizar Usuario"**
4. Los cambios se aplican inmediatamente

**Casos de uso comunes:**
- Cambiar rol de Usuario a Dueño
- Promover Usuario a Administrador
- Resetear contraseña olvidada
- Corregir errores en datos personales

#### Eliminar Usuario

⚠️ **Advertencia**: Acción permanente e irreversible

**Proceso:**
1. Ubica al usuario en la lista
2. Haz clic en **"🗑️ Eliminar"**
3. Confirma la eliminación

**Qué se elimina:**
- ❌ Cuenta del usuario
- ❌ Todas sus reservas
- ❌ Sus favoritos
- ❌ Sus estadísticas

**Cuándo eliminar:**
- Cuentas duplicadas
- Usuarios que violan términos
- Solicitud del propio usuario
- Cuentas inactivas (política interna)

---

### 🏟️ Gestión de Canchas

#### Ver Todas las Canchas

1. **Acceder**
   - Panel Admin → **"Canchas"**

2. **Vista Completa**
   ```
   Tabla de Canchas:
   ├─ 🆔 ID Cancha
   ├─ 📝 Nombre
   ├─ 💰 Precio
   ├─ 📍 Dirección
   ├─ 👤 Dueño (nombre)
   ├─ 📸 Imagen
   └─ 🗑️ Eliminar
   ```

#### Eliminar Cancha

Los administradores pueden eliminar **cualquier cancha**:

**Cuándo hacerlo:**
- Contenido inapropiado
- Información falsa o engañosa
- Canchas que no existen
- Solicitud del dueño
- Infracciones a las políticas

**Proceso:**
1. En la lista de canchas, haz clic en **"🗑️ Eliminar"**
2. Confirma la acción
3. Se eliminan:
   - La cancha
   - Todas sus reservas asociadas
   - Referencias en favoritos

---

### 📋 Gestión de Reservas

#### Ver Todas las Reservas

1. **Acceder**
   - Panel Admin → **"Reservas"**

2. **Vista Global**
   ```
   Tabla de Reservas:
   ├─ 🆔 ID Reserva
   ├─ 🏟️ Cancha
   ├─ 📅 Fecha
   ├─ ⏰ Horario
   ├─ 👤 Usuario
   └─ 🏷️ Estado
   ```

#### Filtros Disponibles

Las reservas se clasifican automáticamente:
- 🟢 **Activas**: Fecha >= Hoy
- ⚪ **Pasadas**: Fecha < Hoy

#### Acciones Administrativas

Los administradores pueden:
- 📊 Ver estadísticas completas
- 📈 Analizar patrones de uso
- 🔍 Investigar problemas reportados
- 📝 Generar reportes (próximamente)

---

### 📊 Mejores Prácticas Administrativas

#### Gestión de Contenido

**Revisión Periódica:**
- ✅ Verifica canchas nuevas semanalmente
- ✅ Revisa fotos y descripciones
- ✅ Elimina contenido inapropiado
- ✅ Confirma veracidad de información

**Moderación de Usuarios:**
- ✅ Revisa cuentas de dueños nuevos
- ✅ Valida información de contacto
- ✅ Responde a reportes de usuarios
- ✅ Gestiona disputas equitativamente

#### Mantenimiento del Sistema

**Tareas Regulares:**
1. **Diarias**:
   - Revisar nuevos registros
   - Verificar reportes de problemas
   - Monitorear actividad inusual

2. **Semanales**:
   - Revisar estadísticas generales
   - Limpiar datos duplicados
   - Actualizar políticas si es necesario

3. **Mensuales**:
   - Generar reportes de uso
   - Analizar tendencias
   - Planificar mejoras

---

## ❓ Preguntas Frecuentes (FAQ)

### General

**¿Es gratis usar Campo Finder?**
✅ Sí, el registro y uso de la plataforma es completamente gratuito para usuarios y dueños.

**¿Necesito descargar una aplicación?**
❌ No, Campo Finder funciona directamente desde tu navegador web, en cualquier dispositivo.

**¿Está disponible en mi ciudad?**
📍 Actualmente estamos enfocados en Soacha, Colombia. Próximamente expandiremos a más ciudades.

---

### Reservas y Pagos

**¿Cómo pago mi reserva?**
💰 El pago se realiza **presencialmente** en la cancha al momento de tu llegada. No hay pagos en línea.

**¿Puedo cancelar mi reserva?**
✅ Sí, puedes cancelar cualquier reserva futura desde tu panel "Mis Reservas" → Botón "Cancelar".

**¿Qué pasa si llego tarde?**
⏰ Es tu responsabilidad llegar a tiempo. Te recomendamos llegar 15 minutos antes. El tiempo de reserva no se extiende por llegadas tardías.

**¿Las reservas son confirmadas inmediatamente?**
✅ Sí, al hacer clic en "Confirmar Reserva", tu reserva queda automáticamente confirmada.

**¿Recibiré confirmación por correo?**
📧 Actualmente no enviamos confirmaciones por correo. Puedes ver todas tus reservas en tu dashboard.

**¿Puedo reservar para varias horas seguidas?**
✅ Sí, debes hacer una reserva por cada hora que necesites. Por ejemplo, para 2 horas (18:00-20:00), haz dos reservas: una de 18:00-19:00 y otra de 19:00-20:00.

---

### Canchas y Disponibilidad

**¿Cómo sé si una cancha está disponible?**
📅 Al hacer clic en "Reservar", verás solo los horarios disponibles. Los horarios ocupados no aparecen.

**¿Las canchas incluyen balón y chalecos?**
⚽ Depende de cada cancha. Revisa la descripción de la cancha o contacta al dueño usando el número proporcionado.

**¿Puedo ver la cancha antes de reservar?**
👁️ Sí, cada cancha tiene fotos en su tarjeta. También puedes visitar la dirección físicamente antes de reservar.

**¿Hay parqueadero?**
🚗 Depende de la cancha. Revisa la descripción o contacta al dueño.

**¿Las canchas están techadas?**
☔ No todas. Revisa las fotos y descripción de cada cancha.

---

### Cuenta y Perfil

**Olvidé mi contraseña, ¿qué hago?**
🔐 Actualmente no hay recuperación automática. Contacta al administrador del sistema: [correo de soporte]

**¿Puedo cambiar mi tipo de cuenta de Usuario a Dueño?**
✅ Sí, contacta al administrador del sistema para solicitar el cambio.

**¿Puedo tener múltiples cuentas?**
❌ No, solo se permite una cuenta por persona/correo electrónico.

**¿Cómo elimino mi cuenta?**
🗑️ Contacta al administrador del sistema para solicitar la eliminación de tu cuenta.

**¿Mis datos están seguros?**
🔒 Sí, usamos encriptación de contraseñas y prácticas de seguridad estándar. Nunca compartimos tus datos con terceros.

---

### Para Dueños

**¿Cuántas canchas puedo agregar?**
♾️ No hay límite. Puedes agregar todas las canchas que poseas o administres.

**¿Campo Finder cobra comisión por reserva?**
💰 Actualmente no cobramos comisión. El pago se realiza directamente entre usuario y dueño en el lugar.

**¿Puedo bloquear horarios para mantenimiento?**
⚙️ Esta función está en desarrollo. Actualmente no puedes bloquear horarios directamente.

**¿Cómo contacto a un usuario que reservó?**
📞 En tu panel de "Reservas", verás el número de contacto y correo de cada usuario que reservó.

**¿Puedo editar el precio después de que alguien reserve?**
⚠️ Puedes cambiar el precio de tu cancha en cualquier momento, pero las reservas ya hechas mantienen el precio al momento de la reserva.

**¿Qué hago si un usuario no llega?**
👻 Las "no shows" son responsabilidad de la gestión entre dueño y usuario. Te recomendamos contactar al usuario por teléfono.

---

### Técnicas

**¿Por qué no carga el GPS/mapa?**
📍 Asegúrate de dar permisos de ubicación a tu navegador. Si usas modo incógnito, los permisos no se guardan.

**¿Por qué las imágenes no se ven?**
📸 Puede ser un problema de conexión. Intenta recargar la página (F5) o verifica tu conexión a internet.

**La página se ve rara en mi celular**
📱 Asegúrate de usar un navegador actualizado. Recomendamos Chrome o Safari.

**¿Funciona sin internet?**
❌ No, Campo Finder requiere conexión a internet activa.

**¿Puedo usar Campo Finder en mi tablet?**
✅ Sí, funciona en tablets, celulares y computadoras.

---

## 🛠️ Solución de Problemas

### Problemas Comunes

#### No puedo iniciar sesión

**Síntomas:**
- "Credenciales inválidas"
- No me deja entrar

**Soluciones:**
1. ✅ Verifica que tu **correo** esté escrito correctamente
2. ✅ Verifica tu **contraseña** (distingue mayúsculas/minúsculas)
3. ✅ Borra caché y cookies del navegador
4. ✅ Intenta en modo incógnito
5. ✅ Contacta al administrador si el problema persiste

---

#### No puedo registrarme

**Síntomas:**
- "Este correo ya está registrado"
- Error al crear cuenta

**Soluciones:**
1. ✅ Verifica que no tengas una cuenta existente
2. ✅ Usa otro correo electrónico
3. ✅ Asegúrate de que la contraseña tenga mínimo 6 caracteres
4. ✅ Verifica que tu edad sea 18 años o más
5. ✅ Llena todos los campos obligatorios

---

#### No puedo subir foto de mi cancha

**Síntomas:**
- "Error al subir imagen"
- La imagen no se guarda

**Soluciones:**
1. ✅ Verifica el formato: Solo JPG, PNG, GIF, WEBP
2. ✅ Reduce el tamaño de la imagen (máx. 5MB)
3. ✅ Usa un compresor de imágenes online: tinypng.com
4. ✅ Intenta con otra imagen
5. ✅ Verifica tu conexión a internet

---

#### No aparecen horarios al reservar

**Síntomas:**
- El menú de horarios está vacío
- No hay opciones para seleccionar

**Causas y Soluciones:**
1. 🔍 **Todos los horarios están ocupados**
   - Solución: Intenta otra fecha
   
2. 🔍 **La cancha no tiene horarios configurados**
   - Solución: Contacta al dueño o elige otra cancha
   
3. 🔍 **Seleccionaste una fecha pasada**
   - Solución: Selecciona una fecha futura

---

#### El GPS no funciona

**Síntomas:**
- "Tu navegador no soporta geolocalización"
- Los botones de GPS no responden

**Soluciones:**
1. ✅ Da permisos de ubicación al navegador
   - Chrome: Ícono de candado → Permisos → Ubicación → Permitir
   - Firefox: Ícono de candado → Permisos → Ubicación → Permitir
   - Safari: Settings → Privacy → Location Services → Permitir
   
2. ✅ Activa el GPS de tu dispositivo
   
3. ✅ Recarga la página y vuelve a intentar
   
4. ✅ Intenta en otro navegador

---

#### La página está lenta

**Síntomas:**
- Carga demasiado tiempo
- Imágenes no aparecen
- Botones no responden

**Soluciones:**
1. ✅ Verifica tu conexión a internet (mínimo 2 Mbps)
2. ✅ Cierra otras pestañas del navegador
3. ✅ Limpia caché y cookies:
   - Chrome: Ctrl+Shift+Del → Borrar caché
   - Firefox: Ctrl+Shift+Del → Borrar todo
4. ✅ Desactiva extensiones del navegador temporalmente
5. ✅ Usa un navegador actualizado
6. ✅ Si usas celular, conecta a Wi-Fi

---

#### Error al cancelar reserva

**Síntomas:**
- "Reserva no encontrada"
- No se puede eliminar la reserva

**Soluciones:**
1. ✅ Solo puedes cancelar reservas **futuras**
2. ✅ Verifica que seas el dueño de esa reserva
3. ✅ Recarga la página e intenta nuevamente
4. ✅ Verifica que la reserva aún exista en tu lista

---

#### Los cambios no se guardan

**Síntomas:**
- Edito mi perfil pero no se actualiza
- Los cambios desaparecen al recargar

**Soluciones:**
1. ✅ Asegúrate de hacer clic en el botón **"Guardar"** o **"Actualizar"**
2. ✅ Espera el mensaje de confirmación antes de salir
3. ✅ No uses el botón "Atrás" del navegador después de guardar
4. ✅ Verifica tu conexión a internet
5. ✅ Intenta en otro navegador

---

### Errores Técnicos Específicos

#### Error 404 - Página no encontrada

**Qué significa:**
La URL que intentas acceder no existe.

**Soluciones:**
1. ✅ Verifica que la URL esté escrita correctamente
2. ✅ Vuelve a la página principal y navega desde ahí
3. ✅ Limpia caché del navegador

---

#### Error 500 - Error del servidor

**Qué significa:**
Problema interno del sistema.

**Soluciones:**
1. ✅ Espera unos minutos y recarga la página
2. ✅ Si persiste, contacta al administrador
3. ✅ Reporta la acción que estabas realizando cuando ocurrió

---

#### Error de Base de Datos

**Síntomas:**
- Mensaje con "database error"
- Datos no se cargan

**Soluciones:**
1. ✅ Recarga la página (F5)
2. ✅ Espera unos minutos
3. ✅ Cierra sesión e inicia nuevamente
4. ✅ Contacta al administrador si persiste

---

### Consejos de Rendimiento

#### Para Mejorar la Velocidad

**En Computadora:**
1. ✅ Usa Chrome o Firefox (versiones recientes)
2. ✅ Cierra programas que consumen mucha memoria
3. ✅ Actualiza tu navegador
4. ✅ Desactiva extensiones innecesarias

**En Celular:**
1. ✅ Conecta a Wi-Fi (en lugar de datos móviles)
2. ✅ Cierra otras aplicaciones
3. ✅ Actualiza tu sistema operativo
4. ✅ Limpia caché del navegador regularmente

---

### Obtener Ayuda Adicional

Si ninguna de estas soluciones funciona:

1. **Reporta el Problema**
   ```
   Incluye en tu reporte:
   ├─ Descripción del problema
   ├─ Navegador y versión
   ├─ Sistema operativo
   ├─ Pasos para reproducir el error
   └─ Capturas de pantalla (si es posible)
   ```

2. **Contacto Directo**
   - 📧 Email: [correo de soporte]
   - 📱 WhatsApp: [número de soporte]
   - 🕐 Horario: Lunes a Viernes, 8:00 AM - 6:00 PM

3. **Recursos Adicionales**
   - 📚 Documentación técnica: `README.md`
   - 🚀 Guía de despliegue: `README_DEPLOYMENT.md`
   - 🎨 Guía de Tailwind: `TAILWIND_README.md`

---

## 📞 Contacto y Soporte

### Información de Contacto

**Campo Finder - Soporte Técnico**

📧 **Email**: info@campofinder.com  
📱 **WhatsApp**: +57 XXX XXX XXXX  
🌐 **Sitio Web**: www.campofinder.com (producción)  
🏢 **Ubicación**: Soacha, Cundinamarca, Colombia

### Horarios de Atención

```
🕐 Lunes a Viernes: 8:00 AM - 6:00 PM
🕐 Sábados: 9:00 AM - 2:00 PM
❌ Domingos y festivos: Cerrado
```

### Redes Sociales

📱 **Instagram**: @campofinder  
📘 **Facebook**: /campofinder  
🐦 **Twitter**: @campofinder  
📺 **TikTok**: @campofinder

---

## 📄 Términos y Condiciones (Resumen)

### Uso del Servicio

- ✅ Debes ser mayor de 18 años para registrarte
- ✅ Eres responsable de mantener tu contraseña segura
- ✅ No puedes usar el sistema para actividades ilegales
- ✅ Debes proporcionar información veraz

### Reservas

- ✅ Las reservas son un compromiso entre usuario y dueño
- ✅ El pago se realiza directamente con el dueño
- ✅ Campo Finder no es responsable de pagos o disputas
- ✅ Puedes cancelar reservas libremente

### Contenido

- ✅ Los dueños son responsables de la información de sus canchas
- ✅ Campo Finder puede remover contenido inapropiado
- ✅ Las imágenes subidas deben ser propias o con permiso

### Privacidad

- ✅ Tus datos personales están protegidos
- ✅ No compartimos información con terceros sin tu consentimiento
- ✅ Puedes solicitar eliminación de tu cuenta

---

## 🎓 Glosario de Términos

**Dashboard**: Panel de control personal donde ves tus estadísticas y accedes a funciones.

**Favoritos**: Lista de canchas que guardaste para acceso rápido.

**Reserva**: Separación de una cancha para una fecha y horario específico.

**Dueño**: Usuario que posee o administra canchas deportivas.

**Usuario/Jugador**: Persona que busca y reserva canchas.

**Administrador**: Personal de Campo Finder con permisos completos.

**Horario**: Franja de tiempo (generalmente 1 hora) para usar una cancha.

**GPS/Geolocalización**: Tecnología para detectar tu ubicación y mostrar canchas cercanas.

**Responsive**: Diseño que se adapta a cualquier tamaño de pantalla.

**Tarjeta**: Elemento visual que muestra información de una cancha.

**Badge**: Etiqueta pequeña que muestra información adicional (ej: distancia, estado).

**Modal**: Ventana emergente con información detallada.

**Session/Sesión**: Período en que estás conectado al sistema con tu cuenta.

---

## 📚 Recursos Adicionales

### Documentación Técnica

Para desarrolladores o personal técnico:

- 📖 `README.md`: Documentación general del proyecto
- 🚀 `README_DEPLOYMENT.md`: Guía de despliegue en producción
- 🎨 `TAILWIND_README.md`: Guía de estilos y diseño
- 🗄️ `GUIA_MIGRACION_POSTGRESQL.md`: Migración a PostgreSQL

### Archivos de Configuración

- `config.py`: Configuración del sistema
- `requirements.txt`: Dependencias Python
- `package.json`: Dependencias Node.js
- `tailwind.config.js`: Configuración de Tailwind CSS

### Scripts Útiles

- `init_db.py`: Inicializar base de datos
- `crear_admin.py`: Crear cuenta de administrador
- `run.bat`: Ejecutar proyecto en Windows

---

## 📊 Changelog y Versiones

### Versión 1.0 (Actual)

**Características:**
- ✅ Sistema de registro y login
- ✅ Exploración de canchas
- ✅ Sistema de reservas
- ✅ Panel de usuario
- ✅ Panel de dueño
- ✅ Panel administrativo
- ✅ Sistema de favoritos
- ✅ Geolocalización
- ✅ Estadísticas en tiempo real
- ✅ Diseño responsive
- ✅ Modo partido en vivo

**Próximas Funcionalidades (Roadmap):**
- 🔜 Sistema de calificaciones y reseñas
- 🔜 Recuperación de contraseña por email
- 🔜 Notificaciones push
- 🔜 Sistema de mensajería interna
- 🔜 Pagos en línea
- 🔜 Aplicación móvil nativa
- 🔜 Programa de puntos/fidelidad
- 🔜 Calendario visual de disponibilidad
- 🔜 Integración con redes sociales

---

## ✅ Checklist de Inicio Rápido

### Para Nuevos Usuarios

- [ ] Crear cuenta con correo válido
- [ ] Completar perfil (nombre, edad, dirección)
- [ ] Explorar canchas disponibles
- [ ] Activar permisos de ubicación (opcional)
- [ ] Agregar al menos 2 canchas a favoritos
- [ ] Hacer tu primera reserva
- [ ] Guardar el sitio en favoritos del navegador

### Para Nuevos Dueños

- [ ] Crear cuenta seleccionando rol "Dueño"
- [ ] Completar perfil empresarial
- [ ] Agregar tu primera cancha con:
  - [ ] Foto de buena calidad
  - [ ] Descripción detallada
  - [ ] Precio competitivo
  - [ ] Horarios de funcionamiento
  - [ ] Dirección exacta
- [ ] Revisar cómo se ve tu cancha públicamente
- [ ] Activar notificaciones de nuevas reservas
- [ ] Contactar al menos un usuario que reserve

### Para Nuevos Administradores

- [ ] Recibir credenciales de admin del sistema
- [ ] Cambiar contraseña inmediatamente
- [ ] Familiarizarse con el panel administrativo
- [ ] Revisar usuarios existentes
- [ ] Revisar canchas publicadas
- [ ] Configurar preferencias personales
- [ ] Leer políticas de moderación
- [ ] Establecer horarios de revisión

---

## 🎉 ¡Comienza Ahora!

Estás listo para usar **Campo Finder**. Ya sea que busques jugar fútbol o administrar tus canchas, nuestra plataforma te ofrece todas las herramientas que necesitas.

### Primeros Pasos

1. **Regístrate**: Crea tu cuenta gratis en menos de 1 minuto
2. **Explora**: Descubre las mejores canchas de Soacha
3. **Reserva**: Separa tu cancha en 2 clics
4. **Juega**: ¡Disfruta del partido! ⚽

### Necesitas Ayuda?

No dudes en contactarnos:
- 📧 info@campofinder.com
- 📱 WhatsApp: +57 XXX XXX XXXX
- 💬 Chat en vivo (próximamente)

---

## 🙏 Agradecimientos

Gracias por elegir **Campo Finder** para tus reservas deportivas. Estamos comprometidos en brindarte la mejor experiencia posible.

**¡Nos vemos en la cancha!** ⚽🏆

---

**Manual de Usuario - Campo Finder v1.0**  
*Última actualización: Diciembre 2025*  
*Desarrollado con ❤️ en Soacha, Colombia*
