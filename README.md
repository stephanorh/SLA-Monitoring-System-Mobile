<div align="center">

# 📱 SLA Monitoring System - Mobile

### Sistema de Control y Seguimiento de Indicadores SLA

**Aplicación móvil Android** para la gestión integral, monitoreo en tiempo real y análisis de **Service Level Agreements (SLA)**. Sistema móvil diseñado para el seguimiento de indicadores de servicio, gestión de solicitudes, alertas automáticas, asistente inteligente con IA y generación de reportes analíticos.

![Kotlin](https://img.shields.io/badge/Kotlin_1.9-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android_API_34+-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose_1.6-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_9.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_15+-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Groq AI](https://img.shields.io/badge/Groq_API_LLaMA_3.1-FF6B35?style=for-the-badge&logo=openai&logoColor=white)

---

### 🎓 Proyecto Académico-Empresarial

**Alianza:** [Tata Consultancy Services](https://www.tcs.com/) & [Universidad ESAN](https://www.ue.edu.pe/pregrado/)  
**Programa:** Desarrollo de Aplicaciones Móvil | Ciclo 7 - 2025  
**Propuesta:** Proyecto Final presentado por TCS para validación de competencias en arquitectura móvil moderna, APIs REST, seguridad (OWASP), IA conversacional y desarrollo nativo Android.

</div>

---

## 📱 Versiones del Sistema

| Plataforma | Repositorio | Estado |
|------------|-------------|--------|
| **🌐 Web** | [SLA-Monitoring-System-Web](https://github.com/stephanorh/SLA-Monitoring-System-Web) | ✅ Completado |
| **📱 Móvil** (Este repo) | [SLA-Monitoring-System-Mobile](https://github.com/stephanorh/SLA-Monitoring-System-Mobile) | ✅ Completado |

---

## 🔗 Arquitectura del Proyecto Móvil

| Componente | Repositorio | Tecnología |
|------------|-------------|------------|
| **Backend API** | [sla_api_mobile](https://github.com/stephanorh/SLA-Monitoring-System-Mobile/tree/main/sla_api_mobile) | .NET 9 + PostgreSQL + EF Core + Groq AI |
| **Frontend Mobile** | [SLA_APP](https://github.com/stephanorh/SLA-Monitoring-System-Mobile/tree/main/SLA_APP) | Kotlin + Jetpack Compose + Material 3 |

---

## 📋 Tabla de Contenidos

- [🎯 Características Principales](#-características-principales)
- [📸 Capturas del Sistema](#-capturas-del-sistema)
- [🛠️ Stack Tecnológico](#️-stack-tecnológico)
- [📐 Arquitectura](#-arquitectura)
- [🚀 Instalación](#-instalación-y-configuración)
- [📚 Documentación](#-documentación-adicional)
- [👥 Equipo](#-equipo-de-desarrollo)

---

## 🎯 Características Principales

<table>
<tr>
<td width="50%">

### 🔐 Autenticación y Seguridad
- Autenticación JWT con tokens Bearer
- Persistencia segura con DataStore
- Control de acceso basado en sesión
- Validación de credenciales
- Logout con limpieza de sesión

### 📊 Dashboard de Indicadores
- KPIs de cumplimiento de SLAs
- Gráficos interactivos con Vico Charts
- Filtros por fecha, rol y tipo de SLA
- Visualización de estados en tiempo real
- Análisis de regresión lineal para predicciones

### 📁 Gestión de Solicitudes
- Carga masiva desde archivos Excel
- Registro manual mediante formularios
- Edición y eliminación de solicitudes
- Validación de datos obligatorios
- Seguimiento de solicitudes por usuario

### 🔮 Análisis Predictivo
- Regresión lineal para proyecciones
- Gráficos de tendencias con predicciones
- Análisis basado en datos históricos
- Visualización de línea de tendencia
- Marcadores de puntos históricos

</td>
<td width="50%">

### 📄 Reportes PDF y Excel
- Generación de reportes PDF
- Exportación a Excel con filtros
- Compartir reportes vía aplicaciones
- Filtros por tipo de SLA y fechas
- Descarga local de archivos

### 🔔 Sistema de Alertas
- Configuración de alertas por email
- Programación de reportes automáticos
- Notificaciones de incumplimientos
- Alertas de SLAs próximos a vencer
- Gestión de destinatarios de correo

### 🤖 Asistente Inteligente con IA
- Chatbot con Groq API (LLaMA 3.1)
- Respuestas sobre datos de SLA
- Consultas sobre métricas y tendencias
- Entrada por texto y voz
- Historial de conversaciones persistente

### 👤 Gestión de Perfil
- Actualización de datos personales
- Cambio de contraseña seguro
- Selección de temas (4 disponibles)
- Información de usuario
- Configuración de idioma

</td>
</tr>
</table>

---

## 🛠️ Stack Tecnológico

### Frontend (Android - Kotlin)

```mermaid
graph LR
    A[Jetpack Compose] --> B[Material 3]
    A --> C[Vico Charts]
    A --> D[Retrofit 2]
    A --> E[DataStore]
    A --> F[Navigation Compose]
```

| Categoría | Tecnologías | Versión |
|-----------|-------------|---------|
| **Lenguaje** | Kotlin | 1.9+ |
| **UI Framework** | Jetpack Compose + Material 3 | 1.6 / BOM 2024 |
| **Arquitectura** | MVVM (ViewModel + Repository) | - |
| **Networking** | Retrofit 2 + OkHttp 3 | 2.11.0 / 5.0.0 |
| **Visualización** | Vico Charts | 1.16.0 |
| **Navegación** | Navigation Compose | 2.8.0 |
| **Estado** | StateFlow + Compose State | - |
| **Persistencia** | DataStore Preferences | 1.1.1 |
| **Autenticación** | JWT Decode | 2.0.2 |
| **Async** | Kotlin Coroutines | 1.8.1 |
| **Background Tasks** | WorkManager | 2.9.0 |
| **Reconocimiento de Voz** | Speech Recognition API | Android SDK |

### Backend (.NET 9)

```mermaid
graph LR
    A[ASP.NET Core 9] --> B[PostgreSQL]
    A --> C[Entity Framework Core]
    A --> D[JWT + BCrypt]
    A --> E[Groq API AI]
    A --> F[iText7 + EPPlus]
```

| Categoría | Tecnologías | Versión |
|-----------|-------------|---------|
| **Framework** | ASP.NET Core | 9.0 |
| **Base de Datos** | PostgreSQL (Aurora) | 15+ |
| **ORM** | Entity Framework Core (Npgsql) | 9.0 |
| **Autenticación** | JWT Bearer + BCrypt | - |
| **IA/Chatbot** | Groq API (LLaMA 3.1-405B) | REST API |
| **PDF Generation** | iText7 + iText7.pdfhtml | 8.0+ |
| **Excel** | EPPlus + ExcelDataReader | 7.0+ |
| **Email Service** | MailKit | 4.0+ |
| **Math/ML** | MathNet.Numerics | 5.0+ |
| **Deployment** | Render | - |
| **API URL** | https://sla-api.onrender.com/ | - |

### Características Android

**✨ Características UI:**
- ✅ Material Design 3 con 4 temas personalizados
- ✅ Navegación con Bottom Navigation Bar
- ✅ Animaciones fluidas y transiciones suaves
- ✅ Responsive design adaptable
- ✅ Soporte para modo claro (temas coloridos)
- ✅ Iconos Material Icons Extended

**🔧 Características Técnicas:**
- ✅ Inyección de dependencias manual (AppContainer)
- ✅ Sealed classes para estados (Resource)
- ✅ Interceptor JWT automático (TokenInterceptor)
- ✅ Persistencia con DataStore (Flow-based)
- ✅ WorkManager para tareas en segundo plano
- ✅ Compose State Management

---

## 📐 Arquitectura

### 🔄 Flujo de Comunicación

```mermaid
sequenceDiagram
    participant U as Usuario
    participant A as Android App
    participant D as DataStore
    participant R as Retrofit + JWT
    participant API as API (.NET)
    participant DB as PostgreSQL
    participant G as Groq API
    
    U->>A: Interacción
    A->>D: Cargar JWT Token
    D-->>A: Token JWT
    A->>R: HTTP Request + Token
    R->>API: REST Call
    API->>API: Validación JWT
    API->>DB: Query (EF Core)
    DB-->>API: Datos
    opt Chatbot
        API->>G: Request IA
        G-->>API: Respuesta IA
    end
    API-->>R: JSON Response
    R-->>A: Datos
    A->>A: Update State (ViewModel)
    A-->>U: UI Actualizada (Compose)
```

### 🏗️ Estructura Frontend (Android)

```
SLA_APP/app/src/main/java/dev/esan/sla_app/
├── data/                             # Capa de Datos
│   ├── preferences/
│   │   └── UserPreferences.kt        # DataStore para configuración
│   ├── remote/
│   │   ├── RetrofitClient.kt         # Cliente Retrofit + Interceptor
│   │   ├── ApiService.kt             # Definición de endpoints
│   │   └── dto/                      # Data Transfer Objects
│   └── repository/                   # Repositorios (Repository Pattern)
│       ├── AuthRepository.kt
│       ├── SlaRepository.kt
│       ├── SolicitudesRepository.kt
│       ├── AlertasRepository.kt
│       ├── AssistantRepository.kt
│       ├── EmailRepository.kt
│       ├── ReportesRepository.kt
│       └── ProfileRepository.kt
│
├── di/                               # Inyección de Dependencias
│   ├── AppContainer.kt               # Contenedor principal
│   └── DefaultAppContainer.kt        # Implementación
│
├── ui/                               # Capa de Presentación
│   ├── theme/                        # Temas Material 3 (4 variantes)
│   │   ├── Color.kt
│   │   ├── Theme.kt
│   │   └── Type.kt
│   │
│   ├── navigation/
│   │   ├── AppNavHost.kt             # Navegación principal
│   │   ├── Routes.kt                 # Definición de rutas
│   │   └── MainScreen.kt             # Scaffold + BottomBar
│   │
│   ├── login/
│   │   ├── LoginScreen.kt            # Pantalla de login
│   │   ├── LoginViewModel.kt
│   │   └── LoginViewModelFactory.kt
│   │
│   ├── dashboard/
│   │   ├── DashboardScreen.kt        # Dashboard con KPIs
│   │   ├── DashboardViewModel.kt
│   │   ├── IndicadoresScreen.kt      # Gráficos detallados
│   │   └── IndicadoresViewModel.kt
│   │
│   ├── solicitudes/
│   │   ├── SolicitudesScreen.kt      # Lista de solicitudes
│   │   ├── SolicitudesViewModel.kt
│   │   ├── CrearSolicitudScreen.kt   # Crear solicitud
│   │   ├── EditarSolicitudScreen.kt  # Editar solicitud
│   │   ├── ImportSolicitudesScreen.kt # Importar Excel
│   │   └── ImportExcelViewModel.kt
│   │
│   ├── alertas/
│   │   ├── AlertasScreen.kt          # Gestión de alertas
│   │   └── AlertasViewModel.kt
│   │
│   ├── email/
│   │   ├── EmailConfigScreen.kt      # Configurar reportes email
│   │   └── EmailConfigViewModel.kt
│   │
│   ├── assistant/
│   │   ├── AssistantScreen.kt        # Chatbot UI
│   │   ├── AssistantViewModel.kt
│   │   ├── ChatMessage.kt            # Modelo de mensaje
│   │   ├── ChatStorage.kt            # Persistencia historial
│   │   └── VoiceToTextHelper.kt      # Speech-to-Text
│   │
│   ├── profile/
│   │   ├── ProfileScreen.kt          # Perfil de usuario
│   │   ├── ProfileViewModel.kt
│   │   └── SecurityScreen.kt         # Cambio de contraseña
│   │
│   ├── regression/
│   │   └── RegressionScreen.kt       # Gráfico de regresión
│   │
│   ├── pdf/
│   │   └── PdfViewModel.kt           # Generación de PDF
│   │
│   └── excel/
│       └── ExportExcelViewModel.kt   # Exportación Excel
│
├── utils/                            # Utilidades
│   ├── Constants.kt                  # Constantes (BASE_URL)
│   ├── Resource.kt                   # Sealed class para estados
│   ├── TokenInterceptor.kt           # Interceptor JWT automático
│   └── EmailFormatter.kt             # Formato de emails
│
├── worker/
│   └── EmailWorker.kt                # Background task para emails
│
└── MainActivity.kt                   # Activity principal
```

### Estructura Backend (API)

```
sla_api_mobile/
├── Controllers/                      # Controladores REST
│   ├── AuthController.cs             # Login, cambio contraseña
│   ├── DashboardController.cs        # KPIs y métricas
│   ├── SolicitudesController.cs      # CRUD de solicitudes
│   ├── ExcelController.cs            # Import/Export Excel
│   ├── PdfController.cs              # Generación PDF
│   ├── AlertasController.cs          # Gestión de alertas
│   ├── EmailController.cs            # Configuración email
│   ├── ChatController.cs             # Endpoint chatbot IA
│   └── PrediccionController.cs       # Regresión lineal
│
├── Services/                         # Lógica de Negocio
│   ├── AuthService.cs
│   ├── JwtService.cs
│   ├── SlaService.cs
│   ├── SolicitudesService.cs
│   ├── DashboardService.cs
│   ├── DashboardPrincipalService.cs
│   ├── ExcelService.cs
│   ├── ExcelExportService.cs
│   ├── PdfService.cs
│   ├── ChatService.cs                # Integración Groq API
│   ├── PrediccionService.cs          # ML/Regresión
│   ├── AlertasService.cs
│   ├── EmailService.cs               # MailKit
│   └── LogService.cs                 # Auditoría
│
├── Models/                           # Entidades del Dominio
│   ├── Usuario.cs
│   ├── Solicitud.cs
│   ├── TipoSla.cs
│   ├── Alerta.cs
│   └── ConfiguracionEmail.cs
│
├── Dtos/                             # Data Transfer Objects
│   ├── Auth/
│   ├── Dashboard/
│   ├── Solicitudes/
│   ├── Chat/
│   └── Email/
│
├── Data/
│   └── DamslaDbContext.cs            # EF Core DbContext
│
├── Migrations/                       # Migraciones EF Core
├── Utils/
│   └── AuditActionFilter.cs          # Filtro de auditoría
│
└── Program.cs                        # Configuración de servicios
```

### 🔐 Arquitectura de Seguridad

```mermaid
graph TD
    A[Usuario] -->|Credenciales| B[LoginScreen]
    B -->|Login Request| C[AuthRepository]
    C -->|POST /api/auth/login| D[AuthController]
    D -->|Valida| E[AuthService]
    E -->|Verifica BCrypt| F[Usuario BD]
    F -->|OK| G[Genera JWT Token]
    G -->|Token| H[Android App]
    H -->|Guarda| I[DataStore]
    I -->|Lee Token| J[TokenInterceptor]
    J -->|Agrega Header| K[Todas las Requests]
    K -->|Authorization: Bearer| L[JWT Middleware]
    L -->|Valida Token| M[Autorización]
    M -->|Acceso| N[Controller Actions]
```

### 📊 Patrones de Diseño Implementados

| Patrón | Descripción | Implementación |
|--------|-------------|----------------|
| **🏛️ MVVM** | Model-View-ViewModel | Separación UI (Compose) - ViewModel - Repository |
| **🔄 Repository Pattern** | Abstracción del acceso a datos | Repositorios para cada módulo |
| **💉 Dependency Injection** | Inyección manual de dependencias | AppContainer con factories |
| **🎭 DTO Pattern** | Transferencia de datos optimizada | DTOs para API-Cliente |
| **🛡️ Interceptor Pattern** | Modificación automática de requests | TokenInterceptor para JWT |
| **📦 Service Layer** | Lógica de negocio centralizada | Services en backend |
| **🔒 Sealed Classes** | Estados type-safe | Resource<T> para estados de carga |

---

## 📸 Capturas del Sistema

### 🔐 Inicio de Sesión

Pantalla de autenticación con validación de credenciales.

<div align="center">
<img width="300" alt="login" src="https://github.com/user-attachments/assets/55ce08cd-4596-4387-89c9-fcd37741fbed" />
</div>

---

### 📊 Dashboard de Indicadores

Vista principal del sistema que muestra **Indicadores SLA** con KPIs de cumplimiento (Total, Cumplen, No cumplen, % SLA), gráficos interactivos con **Distribución Total de SLAs** y **Número de Solicitudes por Mes** (gráfico de barras). Incluye botón **Ver Regresión Lineal** para análisis predictivo.

<div align="center">
<img width="300" alt="dashboard" src="https://github.com/user-attachments/assets/7e8f200f-ac01-43a8-ac58-04211e9f273e" />
</div>

---

### 🔮 Análisis Predictivo - Regresión Lineal

Módulo de predicciones con **Regresión Lineal** que muestra pendiente, intercepto y R² (coeficiente de determinación). Presenta **Gráfico de Regresión** con datos históricos (línea azul), línea de tendencia (roja) y **Proyección futura** con valor esperado y nivel de riesgo. Incluye recomendaciones basadas en el análisis.

<div align="center">
<img width="300" alt="regresion_lineal" src="https://github.com/user-attachments/assets/a5c73438-cf72-461a-beb7-16f9eddae308" />
</div>

---

### 📋 Solicitudes y Reportes

Panel con botones de exportación **PDF** y **Excel** en la parte superior para generar reportes. Incluye filtros por **Tipo SLA** y **Estado** para visualizar y buscar solicitudes existentes. Muestra lista de solicitudes con información de rol, tipo de SLA, fechas, días transcurridos y badge de estado (**Cumple** en verde).

<div align="center">
<img width="300" alt="solicitudes_reportes" src="https://github.com/user-attachments/assets/dff715fe-3f8a-403c-bf9b-a0a1ae8bb4cb" />
</div>

---

### 📁 Gestión de Solicitudes

Módulo para administrar solicitudes con operaciones CRUD completas.

#### Visualización de Solicitudes

Lista completa de solicitudes con **ID**, **Rol**, **Tipo de SLA** (badge azul), **Fechas** (solicitud e ingreso). Cada tarjeta incluye botones de **edición** (lápiz) y **eliminación** (papelera). Asimismo existe un **botón +** para crear nueva solicitud.

<div align="center">
<img width="300" alt="gestion_solicitudes" src="https://github.com/user-attachments/assets/264152d1-d55f-41a5-87d5-5b2881412540" />
</div>

#### Crear Nueva Solicitud

Formulario con tres secciones: **Información Básica** (campo Rol), **Fechas** (selectores de Fecha de Solicitud y Fecha de Ingreso con iconos de calendario), y **Tipo de SLA** (dropdown "Seleccione un Tipo de SLA"). Botón inferior **Crear Solicitud**.

<div align="center">
<img width="300" alt="registro_solicitud" src="https://github.com/user-attachments/assets/9a977564-e8ac-46a8-9298-ecfdb2ce1d0e" />
</div>

---

### 🔔 Sistema de Alertas

Panel de **Alertas SLA** con filtros por nivel de prioridad (**High**, **Medium**, **Low**) y filtros por rol. Muestra tarjetas de alertas con nivel (badge verde "Medium"), rol, porcentaje de cumplimiento, mensaje de alerta, descripción y timestamp. Icono de email en el header para configuración.

<div align="center">
<img width="300" alt="alertas" src="https://github.com/user-attachments/assets/73ee242f-5150-42e9-a01a-f3f7a4d0a09a" />
</div>

#### Configuración de Envío de Alertas

Formulario de **Configuración del Envío** con sección **Detalles del Reporte de Alertas** que incluye campos: Destinatario, Asunto (Opcional) y Mensaje (Opcional). Sección de **Programación Automática** con toggle para "Activar envío programado". Botón principal **Enviar**.

<div align="center">
<img width="300" alt="alertas_email" src="https://github.com/user-attachments/assets/caf4a257-e9fb-475b-953c-5ac6f4c52960" />
</div>

---

### 🤖 Asistente Inteligente con IA

**Asistente SLA** con Groq API (LLaMA 3.1) - "Analista inteligente del desempeño". Incluye chips de sugerencias rápidas (Por ejemplo: Estado del SLA1, Riesgos hoy, Tendencias). Interfaz de chat con burbujas diferenciadas: mensajes del usuario (azul) y respuestas del bot (gris claro) con análisis detallado de métricas, incumplimientos y recomendaciones. Campo de entrada de texto con iconos de **micrófono** (entrada por voz) y **enviar**.

<div align="center">
<img width="300" alt="asistente" src="https://github.com/user-attachments/assets/1f07b19a-6c88-4550-9e3a-3e30f8f8b764" />
</div>

---

### 👤 Perfil de Usuario

Pantalla de perfil para poder visualizar el detalle de **Información Personal** como Nombre, Correo  y Rol . Incluye opciones de:
- **Notificaciones** (con icono de campana)
- **Configuración** (con icono de engranaje)
- **Centro de ayuda** (con icono de interrogación)
- **Seguridad** (con icono de escudo)

Botón inferior **Cerrar sesión**.

<div align="center">
<img width="300" alt="perfil" src="https://github.com/user-attachments/assets/38d03658-a22d-4140-9ecc-6306d2cfb614" />
</div>

#### Seguridad - Cambio de Contraseña

Pantalla de **Seguridad** con sección **Cambiar Contraseña** que recomienda usar contraseña segura. Formulario con campos:
- **Contraseña Actual** (con icono de ojo para mostrar/ocultar)
- **Nueva Contraseña** (con icono de ojo)
- **Confirmar Nueva Contraseña** (con icono de ojo)

Lista de requisitos con checkmarks:
- ✓ Mínimo 8 caracteres
- ✓ Al menos una mayúscula
- ✓ Al menos un número
- ✓ Al menos un carácter especial

Botón inferior **Actualizar Contraseña**.

<div align="center">
<img width="300" alt="cambio_contrasena" src="https://github.com/user-attachments/assets/ac134773-3dbe-44df-9142-18aa48bca775" />
</div>

---

## 🚀 Instalación y Configuración

### Requisitos Previos

**Frontend (Android):**
- Android Studio Hedgehog (2023.1.1) o superior
- JDK 11
- Android SDK 34+
- Dispositivo físico o emulador con API 34+

**Backend (API):**
- .NET SDK 8.0
- PostgreSQL 15+
- Visual Studio 2022 o VS Code

### Instalación del Frontend (Android)

```bash
# Clonar el repositorio
git clone https://github.com/stephanorh/SLA-Monitoring-System-Mobile.git
cd SLA-Monitoring-System-Mobile/SLA_APP

# Abrir proyecto en Android Studio:
# File > Open > Seleccionar carpeta SLA_APP
```

**Configurar URL del backend:**

Editar `app/src/main/java/dev/esan/sla_app/utils/Constants.kt`:

```kotlin
object Constants {
    // Para desarrollo local (emulador):
    // const val BASE_URL = "http://10.0.2.2:5149/"
    
    // Para producción (Render):
    const val BASE_URL = "https://sla-api.onrender.com/"
}
```

**Sincronizar dependencias:**
```
Tools > Sync Project with Gradle Files
```

**Ejecutar aplicación:**
```
Run > Run 'app'
```

### Instalación del Backend (API)

```bash
# Navegar a carpeta del backend
cd SLA-Monitoring-System-Mobile/sla_api_mobile

# Restaurar dependencias
dotnet restore

# Configurar variables de entorno en appsettings.Development.json:
```
## 📚 Documentación Adicional

El proyecto incluye documentación técnica detallada en la carpeta `sla_api_mobile/`:

- **INSTRUCCIONES_AUTH.md** - Guía de implementación JWT y autenticación
- **INSTRUCCIONES_DASHBOARD.md** - Configuración de KPIs y métricas del dashboard
- **INSTRUCCIONES_PDF.md** - Generación de reportes PDF con iText7
- **INSTRUCCIONES_ROLES.md** - Sistema de roles y permisos de usuario
- **INSTRUCCIONES_AUDITORIA.md** - Logging y auditoría de acciones del sistema
- **DEPLOY_RENDER.md** - Guía completa de despliegue en Render
  "ConnectionStrings": {
    "CONN_STR": "Host=localhost;Database=damsla;Username=postgres;Password=tu_password"
  },
  "Jwt": {
    "Key": "tu_clave_secreta_jwt_minimo_32_caracteres",
    "Issuer": "SlaApiMobile",
    "Audience": "SlaAppAndroid"
  },
  "GROQ_API_KEY": "tu_groq_api_key",
  "GROQ_MODEL": "llama-3.1-405b",
  "Email": {
    "SmtpServer": "smtp.gmail.com",
    "SmtpPort": 587,
    "Username": "tu_email@gmail.com",
    "Password": "tu_app_password"
  }
}
```

**Aplicar migraciones:**
```bash
dotnet ef database update
```

**Ejecutar API:**
```bash
dotnet run
```

La API estará disponible en: `http://localhost:5149/`

### Construcción para Producción

**Android APK:**
```bash
# En Android Studio:
Build > Generate Signed Bundle / APK > APK
```

**Android App Bundle (Google Play):**
```bash
# En Android Studio:
Build > Generate Signed Bundle / APK > Android App Bundle
```

**Backend:**
```bash
dotnet publish -c Release -o ./publish
```

**Deployment en Render:**

1. Crear Web Service en [Render](https://render.com)
2. Build Command: `dotnet publish -c Release -o out`
3. Start Command: `dotnet out/DamslaApi.dll`
4. Configurar variables de entorno (CONN_STR, JWT_KEY, GROQ_API_KEY, etc.)

---

## 👥 Equipo de Desarrollo

<div align="center">

### 🎓 Universidad ESAN - Alianza TCS

**Proyecto Final:** Desarrollo de Aplicaciones Móvil  
**Ciclo:** 7 - 2025  
**Alianza:** Tata Consultancy Services & Universidad ESAN

#### Entregas del Proyecto
✅ **Versión Web** - [Ver repositorio](https://github.com/stephanorh/SLA-Monitoring-System-Web)  
✅ **Versión Móvil** (Este repositorio) - Completado

</div>

---

## 🤝 Contribuciones

Este proyecto fue desarrollado como parte de un proyecto académico. Para reportes de bugs o sugerencias:

- **Issues:** [SLA-Monitoring-System-Mobile/issues](https://github.com/stephanorh/SLA-Monitoring-System-Mobile/issues)

---

## 📄 Licencia

Este proyecto fue desarrollado como parte del programa académico de la **Universidad ESAN** en colaboración con **Tata Consultancy Services (TCS)** para el curso de Desarrollo de Aplicaciones Móvil - 2025.

---

<div align="center">

**SLA Monitoring System - Mobile Platform**  
*Control y Seguimiento de Indicadores de Nivel de Servicio*

[⬆ Volver arriba](#-sla-monitoring-system---mobile)

</div>
