# Athletix

![Athletix](src/assets/athletix-banner.jpg)

**Plataforma de gestión deportiva multiplataforma con inteligencia artificial**

Proyecto Capstone de Ingeniería en Informática, Duoc UC (2026). Athletix centraliza la administración de clubes deportivos, la planificación de entrenamientos, el seguimiento individual y la comunicación entre entrenadores y deportistas mediante una aplicación web responsiva y una aplicación híbrida para Android.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black) ![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black) ![Supabase](https://img.shields.io/badge/Supabase-Backend-3ECF8E?logo=supabase&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-Edge_Functions-3178C6?logo=typescript&logoColor=white) ![Capacitor](https://img.shields.io/badge/Capacitor-8-119EFF?logo=capacitor&logoColor=white)

> Proyecto académico colaborativo aprobado. Este repositorio contiene una copia del código fuente preparada para portafolio, con las configuraciones privadas y los artefactos generados excluidos. No conserva el historial de commits del repositorio original ni constituye un despliegue público del servicio.

## Problemática y propuesta de valor

Los clubes deportivos suelen distribuir sus registros de asistencia, rutinas, calendarios y comunicaciones entre planillas, documentos físicos y aplicaciones de mensajería. Athletix propone un entorno integrado que mejora la organización de estas actividades y facilita el acceso a la información según el perfil del usuario.

El proyecto evolucionó desde un MVP de gestión de un club hacia una solución que incorpora servicios multimedia, inteligencia artificial, geolocalización, comunidad en tiempo real y compilación móvil. El modelo de negocio estudiado contempla una modalidad freemium para deportistas y suscripciones para clubes; no incluye una pasarela de pagos operativa.

## Funcionalidades

| Dominio | Características presentes en el código fuente |
| --- | --- |
| Autenticación y cuentas | Acceso mediante RUT, registro, recuperación de contraseña, perfiles y administración de cuentas. |
| Gestión deportiva | Administración de usuarios y equipos, vínculos entre entrenadores y deportistas, asistencia, calendario y avisos. |
| Entrenamiento | Biblioteca de ejercicios y videos, creación y asignación de rutinas, entrenamiento guiado, seguimiento y evaluaciones. |
| Inteligencia artificial | Asistente deportivo, entrenador IA Pro, análisis de alimentos y búsqueda de videos de ejercicios. |
| Nutrición | Registro de alimentación, estimaciones nutricionales, seguimiento y objetivos. |
| Athletix Match | Mapa de recintos deportivos, creación de partidos, gestión de participantes y cupos. |
| Comunidad | Mensajería, solicitudes de conversación, privacidad, presencia y moderación. |
| Servicios transversales | Notificaciones, soporte, reportes administrativos y gestión de archivos multimedia. |
| Aplicación móvil | Proyecto Android mediante Capacitor, cámara, geolocalización y configuración de notificaciones push. |

### Perfiles de acceso

La versión de código incluida define tres roles principales en `src/App.js` y vistas diferenciadas en `src/Dashboard.js`:

- **Administrador:** gestión de usuarios y equipos, biblioteca multimedia, reportes y moderación.
- **Entrenador:** planificación de rutinas y ejercicios, asistencia, seguimiento deportivo y administración de sus equipos.
- **Deportista:** consulta de rutinas, calendario, asistencia, progreso, nutrición y funcionalidades comunitarias.

La presencia de controles en la interfaz no sustituye la validación de permisos en el backend. La separación efectiva de datos requiere verificar las políticas y funciones en un entorno configurado.

## Arquitectura tecnológica

![Arquitectura del sistema](documentation/architecture/System_Architecture.png)

La solución utiliza una arquitectura de tres capas con servicios gestionados en la nube:

- **Presentación:** React 19, JavaScript, CSS, React Leaflet y Capacitor 8 para Android.
- **Lógica de negocio:** funciones serverless en Supabase Edge Functions, escritas en TypeScript sobre Deno.
- **Persistencia y servicios cloud:** PostgreSQL, PostGIS, Supabase Auth, Storage y Realtime.

Las integraciones externas contemplan Cloudflare Turnstile, Gemini, YouTube, Geoapify, OpenStreetMap y Firebase Cloud Messaging. Su funcionamiento depende de la configuración, permisos y cuotas de cada proveedor.

### Backend — Edge Functions

| Función | Responsabilidad |
| --- | --- |
| `login-rut` | Flujo de acceso mediante RUT. |
| `registro-deportista` | Registro de cuentas y validaciones del servidor. |
| `crear-usuario` | Creación administrativa de usuarios. |
| `eliminar-usuario` | Eliminación de cuentas. |
| `purgar-usuarios` | Procesos controlados de purga de usuarios. |
| `asistente-athletix` | Consultas al asistente de IA. |
| `analizar-alimento` | Análisis nutricional asistido por IA. |
| `buscar-video-ejercicio` | Búsqueda de videos de ejercicios. |
| `match-recintos` | Consulta de recintos deportivos. |
| `athletix-push` | Envío de notificaciones push. |

Código: [`Supabase/functions/`](Supabase/functions/).

### Base de datos y seguridad

El respaldo [`schema.sql`](Supabase/backups/schema.sql) contiene 53 tablas del esquema `public`, 53 instrucciones de habilitación de RLS y 137 definiciones de políticas. Incluye relaciones, restricciones, procedimientos y extensiones de PostgreSQL. No se incluyen volcados de filas de usuarios en el archivo inspeccionado.

Los principales mecanismos de seguridad contemplados son autenticación gestionada por Supabase, control por roles (RBAC), Row Level Security (RLS), validaciones de servidor, procedimientos RPC y protección anti-bots mediante Turnstile.

El [modelo entidad-relación inicial](documentation/database/MVP_Entity_Relationship_Diagram.png) y el [diccionario de datos del MVP](documentation/database/MVP_Data_Dictionary.xlsx) documentan once entidades de la etapa de diseño. El esquema SQL refleja una etapa posterior y es la referencia para los nombres y relaciones de las tablas incluidas en esta copia. El modelo resumido del informe final no representa todas las tablas.

## Desarrollo y aportes individuales

El proyecto se desarrolló en equipo mediante iteraciones funcionales, con planificación de doce semanas y control de versiones en GitHub.

Mi participación se centró en el desarrollo de la aplicación, el diseño y la integración de funcionalidades. Los aportes documentados incluyen:

- Diseño y desarrollo de las interfaces de acceso y dashboard, navegación, estilos CSS e identidad visual.
- Desarrollo del módulo de rutinas y ejercicios, gestión de videos e integración con Supabase Storage.
- Participación en el modelamiento de datos, configuración del entorno, autenticación, seguridad y gestión de equipos.
- Trabajo colaborativo en geolocalización, Athletix Match, adaptación móvil con Capacitor, cámara y compilación Android. Mi participación en la aplicación móvil fue especialmente significativa.
- Integración y ajustes de interfaces durante las iteraciones, pruebas y documentación técnica.

La [carta Gantt](documentation/project-planning/Project_Gantt_Chart.docx) y el [informe individual de desarrollo](documentation/project-planning/Project_Progress_and_Contributions.docx) permiten distinguir responsabilidades y etapas del proyecto. El informe individual refleja un momento anterior a la incorporación de varios módulos; no es un registro exhaustivo de la contribución final.

## Ejecución en un entorno de desarrollo

### Requisitos previos

- Node.js 22 o superior (requisito de Capacitor CLI 8 incluido en el lockfile) y npm.
- Un proyecto Supabase propio, preferiblemente de desarrollo o pruebas, con sus servicios configurados.
- Supabase CLI para gestionar el backend y las funciones.
- Para Android: Android Studio, JDK compatible con Gradle y Android SDK 36. El proyecto declara `minSdkVersion = 24`.

### Preparar el frontend

```bash
git clone https://github.com/dracudoll/athletix.git
cd athletix
npm ci
cp .env.example .env
```

Completar `.env` con los valores públicos del proyecto de desarrollo propio:

```dotenv
REACT_APP_SUPABASE_URL=
REACT_APP_SUPABASE_ANON_KEY=
REACT_APP_TURNSTILE_SITE_KEY=
REACT_APP_RECOVERY_URL=
```

La URL de recuperación es opcional y debe coincidir con las redirecciones autorizadas. Nunca colocar la clave `service_role`, secretos de proveedores ni credenciales administrativas en variables `REACT_APP_*`, ya que se incorporan al código del cliente.

```bash
npm start
```

El comando inicia el servidor de desarrollo de Create React App. La aplicación requiere un backend correctamente preparado para autenticarse y utilizar sus módulos.

### Preparar el backend

1. Crear un entorno Supabase aislado y revisar las extensiones, funciones, permisos y dependencias de `Supabase/backups/schema.sql` antes de adaptarlo. Es un respaldo de esquema, no una migración de instalación probada desde cero.
2. Configurar Auth, Storage, Realtime, perfiles y datos de prueba; revisar las políticas RLS y los permisos de las funciones RPC.
3. Utilizar `Supabase/config.toml` y las carpetas de funciones como referencia. El directorio original conserva la mayúscula `Supabase`; adaptar la ruta al formato de trabajo de la CLI (`supabase/`) cuando corresponda.
4. Configurar secretos de servidor por función: `GEMINI_API_KEY`, `YOUTUBE_API_KEY`, `GEOAPIFY_API_KEY`, `TURNSTILE_SECRET_KEY`, `FIREBASE_SERVICE_ACCOUNT`, `ATHLETIX_PUSH_SECRET` y `LOGIN_RUT_PEPPER`, según el módulo. Los valores de conexión y privilegios de Supabase deben proporcionarse por el entorno de servidor. El código de purga contiene además controles de ejecución que deben revisarse antes de habilitarlo.
5. Revisar la autenticación de cada Edge Function antes del despliegue. No deshabilitar la verificación JWT de manera general ni ejecutar purgas contra cuentas reales desde este entorno de portafolio.

No se proporciona una instancia cloud ni credenciales de demostración compartidas.

### Compilación Android

Con el backend y las variables de entorno configurados:

```bash
npm run build
npx cap sync android
npx cap open android
```

El identificador de aplicación es `cl.athletix.app`. Android Studio permite generar un APK de depuración utilizando Gradle. Para habilitar las notificaciones push, se necesita el archivo `android/app/google-services.json` de un proyecto Firebase propio y configurar FCM en el servidor. Los archivos generados por Capacitor se regeneran durante la sincronización.

El APK original no está incluido. La compilación y el despliegue de esta copia dependen de las configuraciones descritas y no se han vuelto a ejecutar ni validar de extremo a extremo.

## Pruebas y aseguramiento de calidad

El código incluye una prueba de interfaz de login en [`src/App.test.js`](src/App.test.js). Para ejecutar las pruebas automatizadas disponibles:

```bash
npm test -- --watchAll=false
```

El informe final también documenta nueve escenarios de pruebas funcionales, de seguridad, integridad de datos y funcionamiento móvil. Ocho figuran aprobados y la prueba de presencia Realtime en segundo plano figura en ajuste. La presentación de defensa declara nueve de nueve aprobados; se conservan ambas versiones sin alterar los resultados originales.

| Indicador | Resultado declarado en el informe final |
| --- | ---: |
| Usabilidad (SUS) | 84,5/100 |
| Autenticación | 1.120 ms |
| Carga de rutinas y videos | 890 ms |
| Sincronización Realtime | 240 ms |
| Inferencia IA | 2.650 ms |

Estas cifras corresponden a las mediciones reportadas en el proyecto académico. No son resultados de una nueva ejecución ni de una auditoría independiente. Las evidencias de las primeras iteraciones se incluyen con datos identificativos y configuraciones privadas ocultados.

## Documentación técnica

| Etapa | Entregable |
| --- | --- |
| Planificación | [Carta Gantt](documentation/project-planning/Project_Gantt_Chart.docx) |
| Planificación | [Informe individual de avance y aportes](documentation/project-planning/Project_Progress_and_Contributions.docx) |
| Arquitectura | [Requerimientos del MVP](documentation/architecture/MVP_Requirements.docx) |
| Arquitectura | [Diagrama de casos de uso del MVP](documentation/architecture/MVP_Use_Case_Diagram.png) |
| Arquitectura | [Diagrama de arquitectura del sistema](documentation/architecture/System_Architecture.png) |
| Base de datos | [Modelo entidad-relación del MVP](documentation/database/MVP_Entity_Relationship_Diagram.png) |
| Base de datos | [Diccionario de datos del MVP](documentation/database/MVP_Data_Dictionary.xlsx) |
| Pruebas | [Evidencias funcionales del MVP — versión anonimizada](documentation/testing/MVP_Functional_Test_Evidence.docx) |
| Pruebas | [Evidencias de avance — versión anonimizada](documentation/testing/Development_Progress_Test_Evidence.docx) |
| Entrega final | [Informe técnico final](documentation/final-report/Athletix_Final_Technical_Report.docx) |
| Entrega final | [Presentación de defensa](documentation/final-report/Athletix_Final_Presentation.pptx) |

El informe final reúne además el estudio de mercado, factibilidad, modelo de negocio, evaluación económica, matriz de riesgos y registro de programación. Sus estimaciones comerciales y afirmaciones de cumplimiento normativo corresponden al análisis académico; no equivalen a resultados financieros reales ni a una certificación legal o de seguridad.

## Estructura del repositorio

```text
athletix/
├── android/                 # Proyecto nativo Android
├── public/                  # Recursos públicos del frontend
├── src/                     # Componentes React, estilos y recursos
│   ├── assets/
│   ├── App.js
│   ├── Dashboard.js
│   ├── Login.js
│   └── supabase.js
├── Supabase/
│   ├── backups/
│   │   └── schema.sql
│   ├── functions/           # 10 Edge Functions
│   └── config.toml
├── documentation/
│   ├── project-planning/
│   ├── architecture/
│   ├── database/
│   ├── testing/
│   └── final-report/
├── .env.example
├── .gitignore
├── capacitor.config.ts
├── package-lock.json
├── package.json
└── README.md
```

## Alcance de esta publicación

- Se excluyen configuraciones privadas, credenciales, APK, dependencias instaladas y archivos compilados. Se conserva una plantilla de variables de entorno.
- Los documentos del MVP muestran la evolución del proyecto y pueden diferir de la implementación final.
- Las propuestas de expansión comercial, pagos, wearables y publicación en tiendas no se presentan como funcionalidades desplegadas.
- La copia de portafolio no ha sido sometida a una auditoría integral de seguridad. Antes de un despliegue real, se deben revisar autenticación, autorización, aislamiento de datos, secretos, dependencias y procedimientos de eliminación de cuentas.
- El análisis nutricional y las recomendaciones de IA son estimaciones orientativas; no sustituyen asesoría profesional.

## Créditos

**Catalina Marambio Casanova** — [dracudoll](https://github.com/dracudoll) · Desarrollo de aplicación e integración de funcionalidades.

**Felipe Mardones** — [Feliipee22](https://github.com/Feliipee22) · Codesarrollo del proyecto.

**Docente guía:** Juan Carlos Saba Samur.

**Duoc UC — Ingeniería en Informática · Capstone 002D · 2026.**

Repositorio de portafolio derivado del trabajo colaborativo original, publicado con el acuerdo de los integrantes. No se atribuye la totalidad del código a una sola persona. No se ha añadido una licencia de redistribución del proyecto.
