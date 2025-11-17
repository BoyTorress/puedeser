# Brandon Sus Finanzas - Uber Driver Finance Tracker

## Overview

Brandon Sus Finanzas es una aplicación de seguimiento financiero personal diseñada específicamente para conductores de Uber en Chile. La aplicación ayuda a los conductores a gestionar sus turnos, calcular ganancias netas después de gastos (costos de combustible y comisión de Uber), seguir el progreso hacia metas financieras y administrar pagos semanales de alquiler de vehículos. La aplicación presenta un diseño minimalista inspirado en Apple con tipografía limpia, espaciado generoso y componentes UI enfocados en datos.

El sistema proporciona cálculos financieros en tiempo real, seguimiento de historial de turnos y visualización de progreso para ayudar a los conductores a entender sus ganancias reales y trabajar hacia metas de ingresos mensuales.

## User Preferences

Estilo de comunicación preferido: Lenguaje simple y cotidiano.

## System Architecture

### Frontend Architecture

**Framework**: React con TypeScript usando Vite como herramienta de construcción

**Routing**: Wouter (enrutamiento ligero del lado del cliente)

**State Management**: 
- TanStack Query (React Query) para gestión de estado del servidor y obtención de datos
- Estado local de componentes con hooks de React para estado de UI

**UI Component Library**: 
- Componentes Shadcn/ui construidos sobre primitivas de Radix UI
- Tailwind CSS para estilos con tokens de diseño personalizados inspirados en Apple
- Sistema de diseño que sigue las Apple Human Interface Guidelines con énfasis en claridad, espacios en blanco y decoración mínima

**Decisiones clave de diseño**:
- Diseño responsive mobile-first con breakpoints para tablet/desktop
- Soporte de modo oscuro con toggle de tema
- Autenticación basada en sesiones sin tokens JWT
- Actualizaciones optimistas de UI para mejor rendimiento percibido

### Backend Architecture

**Runtime**: Node.js con servidor Express.js

**Diseño de API**: API JSON RESTful con los siguientes endpoints:
- `/api/auth/*` - Autenticación (registro, login, logout, verificación de sesión)
- `/api/configuration` - Gestión de configuración de usuario
- `/api/shifts` - Operaciones CRUD de turnos

**Gestión de sesiones**: 
- Express-session con almacenamiento en memoria (MemoryStore)
- Cookies HTTP-only para tokens de sesión
- Expiración de sesión de 7 días

**Lógica de negocio**:
- Cálculo de comisión fija de Uber del 14%
- Cálculo automático de costos de combustible basado en: horas trabajadas × km promedio/hora ÷ eficiencia del vehículo × precio del combustible
- Ganancias netas = ganancias brutas - comisión de Uber - costos de combustible
- Seguimiento de alquiler semanal (opcional)

### Data Storage

**Database**: SQLite con driver better-sqlite3

**ORM**: Drizzle ORM con enfoque schema-first

**Diseño de esquema**:
- `users` - Cuentas de usuario con contraseñas hasheadas con bcrypt
- `user_configurations` - Configuraciones por usuario (estado de alquiler, metas, métricas de vehículo, precios de combustible)
- `shifts` - Registros individuales de turnos de trabajo con fecha, horas, ganancias y costos calculados

**Integridad de datos**:
- Restricciones de claves foráneas con eliminaciones en cascada
- Timestamps para pistas de auditoría
- Modo WAL (Write-Ahead Logging) habilitado para mejor concurrencia

**Razón del diseño**: SQLite elegido por simplicidad, configuración cero y adecuación para aplicación de usuario único. Todos los datos almacenados localmente en `./data/brandon-finanzas.db`.

### Authentication & Authorization

**Estrategia de autenticación**: Autenticación basada en sesiones
- Contraseñas hasheadas con bcryptjs (10 salt rounds)
- Sesiones almacenadas en SQLite con connect-sqlite3
- Sin tokens JWT para reducir complejidad

**Almacenamiento de sesiones**:
- **Desarrollo**: SQLite local en `./data/sessions.db`
- **Producción (Fly.io)**: SQLite en volumen persistente `/data/sessions.db`
- Permite múltiples instancias compartiendo el mismo almacenamiento de sesiones

**Seguridad de sesión**:
- Cookies HTTP-only previenen ataques XSS
- Flag Secure habilitado en producción
- SameSite: lax para protección CSRF
- Duración de sesión de 7 días
- Trust proxy habilitado para reconocer HTTPS detrás del proxy de Fly.io

**Autorización**: Acceso a datos con alcance de usuario aplicado en la capa de almacenamiento usando claves foráneas `userId`

## External Dependencies

### UI Component Libraries
- **Radix UI**: Primitivas de componentes sin estilo y accesibles (accordion, dialog, dropdown, select, etc.)
- **Shadcn/ui**: Implementaciones de componentes pre-construidos usando Radix UI + Tailwind CSS
- **Lucide React**: Biblioteca de iconos para iconografía consistente

### Data Visualization
- **Recharts**: Biblioteca de gráficos para visualización de ganancias (gráficos de barras con contenedores responsive)

### Form Management
- **React Hook Form**: Gestión de estado de formularios con validación
- **Zod**: Validación de esquemas para inputs de formularios type-safe
- **@hookform/resolvers**: Integración entre React Hook Form y Zod

### Styling
- **Tailwind CSS**: Framework CSS utility-first con configuración personalizada
- **class-variance-authority**: Gestión de variantes type-safe para componentes
- **tailwind-merge + clsx**: Utilidad para fusionar clases de Tailwind

### Data Fetching
- **TanStack Query (React Query)**: Gestión de estado del servidor, caché y sincronización
- **Wouter**: Biblioteca de enrutamiento ligera (< 2KB)

### Database & ORM
- **better-sqlite3**: Bindings sincrónicos de SQLite3 para Node.js
- **Drizzle ORM**: ORM TypeScript-first con cero overhead en runtime
- **Drizzle Kit**: Migraciones y gestión de esquemas

### Build Tools
- **Vite**: Herramienta de construcción rápida y servidor de desarrollo con HMR
- **TypeScript**: Verificación de tipos estáticos
- **ESBuild**: Bundler rápido de JavaScript para builds de producción

### Development Tools (específicos de Replit)
- **@replit/vite-plugin-runtime-error-modal**: Overlay de errores para desarrollo
- **@replit/vite-plugin-cartographer**: Navegación de código
- **@replit/vite-plugin-dev-banner**: Indicadores de entorno de desarrollo

### Security
- **bcryptjs**: Biblioteca de hashing de contraseñas
- **express-session**: Middleware de sesiones
- **memorystore**: Almacenamiento de sesiones en memoria

### Utilities
- **nanoid**: Generación de IDs únicos para registros
- **date-fns**: Manipulación de fechas

## Recent Changes (November 17, 2025)

### Importación y Configuración Inicial
- Importado repositorio desde GitHub (https://github.com/BoyTorress/UBER)
- Instalado Node.js 20 y todas las dependencias
- Configurado Vite para funcionar correctamente en Replit (host: 0.0.0.0, port: 5000, HMR clientPort: 443)
- Configurado workflow para ejecutar el servidor de desarrollo
- Verificado que la aplicación funciona correctamente con página de login visible

### Correcciones para Producción (Fly.io)
**Problema identificado**: Las sesiones no persistían después del login en Fly.io, impidiendo el acceso al dashboard

**Soluciones implementadas**:
1. **Trust Proxy**: Agregado `app.set('trust proxy', true)` en `server/index.ts`
   - Fly.io usa un proxy que termina SSL/HTTPS
   - Sin esta configuración, Express no reconocía las conexiones como seguras
   - Las cookies con `secure: true` no funcionaban correctamente

2. **Almacenamiento Persistente de Sesiones**: Cambiado de MemoryStore a SQLiteStore
   - Instalado `connect-sqlite3` y `@types/connect-sqlite3`
   - Las sesiones ahora se guardan en `./data/sessions.db` (desarrollo) o `/data/sessions.db` (producción)
   - Permite que múltiples instancias de Fly.io compartan el mismo almacenamiento de sesiones
   - El volumen persistente `/data` en Fly.io mantiene las sesiones entre reinicios y escalado
   - Agregado `data/sessions.db` al .gitignore

**Resultado**: El login ahora funciona correctamente en producción y las sesiones persisten entre requests
