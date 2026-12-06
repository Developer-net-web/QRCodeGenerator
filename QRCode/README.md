
# ☕ QR Core - Generador de Códigos QR

Aplicación web desarrollada con **Blazor y ASP.NET Core Minimal API** que permite generar códigos QR dinámicamente a partir de diferentes tipos de información, facilitando su visualización, configuración y descarga.

Este proyecto forma parte de las sesiones prácticas de programación de **Café Virtual**, donde exploramos tecnologías del ecosistema .NET mediante proyectos funcionales.

## 🚀 Tecnologías utilizadas

- **C#** - Lenguaje de programación.
- **.NET** - Plataforma de desarrollo.
- **Blazor** - Construcción de interfaces web interactivas.
- **ASP.NET Core Minimal API** - Exposición de servicios HTTP.
- **HTML5 / CSS3** - Estructura y estilos de la aplicación.
- **JavaScript** - Funcionalidades complementarias del navegador.
- **Librería QR** - Generación de códigos QR.

## ✨ Características principales

- Generación dinámica de códigos QR.
- Soporte para diferentes tipos de contenido.
- Generación de códigos QR a partir de texto y URLs.
- Visualización del código QR generado.
- Descarga de códigos QR.
- Integración entre Blazor y Minimal API.
- Interfaz web intuitiva y adaptable.

## 📱 Tipos de códigos QR

La aplicación contempla diferentes formatos de información:

| Tipo | Formato |
|---|---|
| Texto | Mensajes y contenido personalizado |
| URL | Enlaces a sitios web |
| Ubicación | Coordenadas geográficas |
| Teléfono | Números telefónicos |
| Correo | Direcciones de email |
| WhatsApp | Enlaces directos a conversaciones |
| SMS | Números para envío de mensajes |

## 🏗️ Arquitectura del proyecto

La solución utiliza una separación entre la interfaz web y los servicios de generación de códigos QR.

```text
QR-Core/
│
├── QR.Core.Blazor/
│   ├── Components/
│   ├── Pages/
│   ├── Services/
│   └── wwwroot/
│
├── QR.Core.API/
│   ├── Endpoints/
│   ├── Services/
│   └── Program.cs
│
└── README.md
```

> La estructura anterior es una referencia de organización; puede ajustarse a la estructura real de la solución.

## ⚙️ Funcionamiento

1. El usuario selecciona el tipo de contenido.
2. Ingresa la información que desea convertir en código QR.
3. Blazor envía la solicitud a la Minimal API.
4. La API procesa la información y genera el código QR.
5. El resultado se devuelve a la interfaz.
6. El usuario puede visualizar y descargar el código generado.

## 🔧 Requisitos previos

- Visual Studio 2022 o Visual Studio Code.
- .NET SDK compatible con la solución.
- Conocimientos básicos de C# y desarrollo web.

## ▶️ Ejecución del proyecto

### 1. Clonar el repositorio

```bash
git clone <URL_DEL_REPOSITORIO>
```

### 2. Acceder al proyecto

```bash
cd QR-Core
```

### 3. Ejecutar la API

```bash
dotnet run --project QR.Core.API
```

### 4. Ejecutar Blazor

```bash
dotnet run --project QR.Core.Blazor
```

### 5. Abrir la aplicación

Accede desde tu navegador a la URL indicada por el servidor de Blazor.

## 🎯 Objetivo de aprendizaje

Este proyecto permite practicar conceptos importantes del desarrollo con .NET:

- Desarrollo de aplicaciones con Blazor.
- Creación de servicios HTTP utilizando Minimal API.
- Comunicación entre frontend y backend.
- Consumo de endpoints desde C#.
- Generación dinámica de contenido.
- Organización y separación de responsabilidades.

## ☕ Café Virtual

Proyecto desarrollado como parte de las sesiones prácticas de **Café Virtual**, una comunidad enfocada en compartir conocimientos, aprender nuevas tecnologías y construir proyectos reales.

**Aprende, programa y comparte.**

💻 ¡El conocimiento crece cuando se comparte!
