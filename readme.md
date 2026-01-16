# JELB | Strategic HR Analytics Console

![Version](https://img.shields.io/badge/version-3.1.0-blue.svg)
![Status](https://img.shields.io/badge/status-production--ready-success.svg)
![Tech](https://img.shields.io/badge/stack-React_SPA_NoBuild-0059FF.svg)

**Panel de Control Estratégico de Recursos Humanos (Nivel CEO)** diseñado para diagnosticar la eficiencia organizacional, identificar riesgos de fuga de talento y optimizar la masa salarial mediante análisis de datos avanzados.

---

## 📋 Descripción del Proyecto

Esta aplicación es una **Single Page Application (SPA)** de arquitectura "Zero-Config" que visualiza los resultados de la Auditoría de Capital Humano Q1 2026. Transforma datos estáticos de auditoría en un centro de comando interactivo para la toma de decisiones ejecutivas.

### Objetivos de Negocio
* **Diagnóstico Financiero:** Visualización de la ineficiencia estructural ($15.3M Masa Salarial vs 46.8% Productividad).
* **Optimización de Costos:** Identificación y gestión de "Pasivos Tóxicos" para liberar **$1.79M** en capital de trabajo.
* **Retención de Talento:** Detección temprana de empleados clave (Top Performers) con alto riesgo de fuga.
* **Reporting Automatizado:** Generación de informes PDF de grado consultor directamente desde el navegador.

---

## 🚀 Características Técnicas

* **Arquitectura Serverless/No-Build:** Funciona enteramente en el navegador del cliente sin necesidad de Node.js, Webpack o servidores backend.
* **Motor de Reportes PDF:** Integración de `html2canvas` + `jspdf` para renderizar documentos A4 multipágina de alta resolución en el cliente.
* **Visualización de Datos:** Gráficos interactivos (9-Box Grid, Waterfall Chart, KPI Cards) impulsados por `Recharts`.
* **Gestión de Estado:** React Hooks (`useState`, `useEffect`) para manejo de modales y flujo de datos.
* **Diseño Responsivo:** Interfaz construida con `Tailwind CSS` (CDN) siguiendo principios de diseño ejecutivo (Clean UI).

---

## 🛠️ Stack Tecnológico

Este proyecto utiliza un enfoque moderno de "Micro-Frontend en un solo archivo" para facilitar la portabilidad y el despliegue instantáneo:

* **Core:** React 17 (UMD) & ReactDOM.
* **Estilos:** Tailwind CSS v3.4 (Script CDN).
* **Gráficos:** Recharts v2.1.
* **Utilidades PDF:** jsPDF & html2canvas.
* **Iconografía:** Lucide React.
* **Transpilador:** Babel Standalone (in-browser).

> **Nota de Ingeniería:** Se ha optado por React 17 y carga vía CDN para garantizar estabilidad en entornos locales (`file://`) y despliegues estáticos sin pipelines de CI/CD complejos.

---

## 📦 Instalación y Despliegue

### Opción A: Ejecución Local
No se requiere instalación de dependencias (`npm install` no es necesario).

1.  Clona este repositorio o descarga el archivo.
2.  Abre el archivo `index.html` directamente en tu navegador (Chrome/Edge recomendados).

### Opción B: Despliegue en la Nube (Vercel/Netlify)
Este proyecto está optimizado para **Vercel** o **Netlify**.

1.  Sube el repositorio a tu cuenta de **GitHub**.
2.  Inicia sesión en Vercel (o Netlify).
3.  Haz clic en **"Add New Project"** e importa tu repositorio.
4.  **Importante:** En la configuración de "Build Command" o "Output Directory", **déjalos vacíos** o por defecto. El sistema detectará automáticamente que es un sitio estático.
5.  Haz clic en **Deploy**.

---

## 📊 Estructura de Datos

La aplicación carga datos pre-auditados simulando una conexión a un ERP de RRHH:

```javascript
// Ejemplo de estructura de empleado
{
  id: 5,
  name: "Patrick Manning",
  role: "Sr. HR Specialist",
  dept: "HR",
  prod: 98,       // KPI Productividad
  feed: 1.2,      // Feedback Cultural
  cat: "risk",    // Categoría: star | risk | toxic | normal
  salary: 85000
}