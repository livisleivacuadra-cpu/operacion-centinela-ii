# Operación Centinela II — Auditoría de Seguridad Web, APIs REST y Gestión de Riesgos

## Descripción del proyecto

Proyecto académico colaborativo desarrollado en el módulo de Administración y Manejo del Riesgo del Técnico en Ciberseguridad de la Universidad Latina de Costa Rica.

El laboratorio consistió en una auditoría de seguridad sobre la infraestructura de NovaRetail, una empresa ficticia representada mediante la aplicación OWASP Juice Shop.

La evaluación se realizó en un entorno virtual autorizado, utilizando una metodología de caja gris y tomando como referencia OWASP Top 10 (2021).

**Fecha de finalización:** diciembre de 2026.

## Objetivos

- Identificar servicios y tecnologías expuestas.
- Evaluar la seguridad de aplicaciones web y APIs REST.
- Analizar mecanismos de autenticación y autorización.
- Identificar vulnerabilidades y configuraciones inseguras.
- Capturar y analizar tráfico de red.
- Clasificar riesgos según su probabilidad e impacto.
- Proponer medidas de remediación y pruebas de verificación.

## Herramientas y tecnologías

| Herramienta | Función |
|---|---|
| VirtualBox | Virtualización del laboratorio |
| Parrot Security OS | Sistema de auditoría |
| Ubuntu Server 24.04.3 | Servidor NovaRetail |
| Docker | Despliegue de OWASP Juice Shop |
| Nmap | Reconocimiento de puertos y servicios |
| WhatWeb | Identificación de tecnologías web |
| Nikto | Evaluación de configuraciones web |
| Burp Suite Community | Análisis de peticiones HTTP y APIs REST |
| OWASP ZAP | Escaneo pasivo de seguridad |
| Wireshark | Captura y análisis de tráfico |
| cURL | Consultas HTTP y revisión de cabeceras |

## Arquitectura del laboratorio

| Componente | Dirección IP | Función |
|---|---|---|
| Parrot Security OS | 192.168.77.10 | Equipo auditor |
| NovaRetail | 192.168.77.20 | Servidor objetivo |
| OWASP Juice Shop | TCP/3000 | Aplicación web y API REST |
| CYBERLAB | 192.168.77.0/24 | Red interna de laboratorio |

## Metodología

### Fase 1 — Reconocimiento y enumeración

- Verificación de conectividad entre máquinas virtuales.
- Identificación de puertos y servicios mediante Nmap.
- Reconocimiento de tecnologías con WhatWeb.
- Evaluación de configuraciones mediante Nikto.
- Almacenamiento de resultados para su documentación.

### Fase 2 — Análisis de aplicaciones web y APIs REST

- Interceptación y análisis de solicitudes HTTP.
- Identificación de endpoints de la API REST.
- Análisis de mecanismos de autenticación mediante JWT.
- Evaluación de controles de autorización.
- Escaneo pasivo mediante OWASP ZAP.

### Fase 3 — Captura y análisis de tráfico

- Captura de paquetes mediante Wireshark.
- Análisis de solicitudes HTTP.
- Identificación de comunicaciones sin cifrado TLS.
- Correlación de evidencias entre herramientas.

### Fase 4 — Gestión de riesgos

- Elaboración de una matriz de activos.
- Registro de 12 hallazgos y observaciones de seguridad.
- Clasificación de hallazgos tomando como referencia OWASP Top 10.
- Evaluación de probabilidad e impacto.
- Elaboración de propuestas de remediación.

## Principales resultados

| Hallazgo | Riesgo asignado en el informe |
|---|---|
| Control de acceso a nivel de objeto insuficiente (BOLA/IDOR) | Crítico |
| Transmisión de información mediante HTTP sin cifrado | Crítico |
| Configuración permisiva de CORS | Alto |
| Ausencia de Content-Security-Policy (CSP) | Alto |
| Almacenamiento de JWT en LocalStorage | Medio |
| Divulgación de información técnica en errores | Medio |

Las pruebas con cuentas de laboratorio permitieron comprobar deficiencias de autorización a nivel de objeto. También se observó tráfico HTTP sin cifrado y se identificaron configuraciones que requieren revisión.

No todas las alertas registradas representan vulnerabilidades explotadas o completamente validadas.

## Plan de remediación propuesto

- Implementar controles de autorización a nivel de objeto.
- Proteger las comunicaciones mediante HTTPS y TLS.
- Restringir las políticas CORS.
- Fortalecer las cabeceras de seguridad.
- Mejorar el manejo de errores.
- Implementar mecanismos de monitoreo y registro de eventos.
- Repetir las pruebas después de aplicar las correcciones.

Las medidas anteriores corresponden a recomendaciones de seguridad y no a correcciones cuya implementación haya sido confirmada.

## Competencias desarrolladas

- Seguridad de aplicaciones web.
- Fundamentos de seguridad de APIs REST.
- Autenticación y autorización.
- Reconocimiento de servicios y tecnologías.
- Análisis de protocolos HTTP y TCP/IP.
- Identificación y evaluación de vulnerabilidades.
- Gestión y priorización de riesgos.
- Documentación técnica.
- Elaboración de informes ejecutivos.
- Trabajo en equipo y resolución de problemas.

## Evidencias del laboratorio

### 1. Direccionamiento IP
![Direccionamiento IP](evidencias/01-direccionamiento.png)

### 2. Verificación de conectividad HTTP
![Conectividad HTTP](evidencias/02-conectividad-http.png)

### 3. Reconocimiento de servicios con Nmap
![Escaneo Nmap](evidencias/03-nmap.png)

### 4. Identificación de tecnologías con WhatWeb
![WhatWeb](evidencias/04-whatweb.png)

### 5. Evaluación de seguridad con Nikto
![Nikto parte 1](evidencias/05-nikto-parte-1.png)

### 6. Resultados del análisis de Nikto
![Nikto parte 2](evidencias/06-nikto-parte-2.png)

### 7. Almacenamiento de reportes técnicos
![Reportes técnicos](evidencias/07-reportes.png)

### 8. Análisis de métodos HTTP y CORS
![Métodos HTTP](evidencias/08-metodos-http.png)

## Conclusión

Este proyecto permitió fortalecer los conocimientos prácticos en auditoría de seguridad, análisis de aplicaciones web, control de acceso y gestión de riesgos.

La experiencia permitió comprender la importancia de validar los hallazgos, documentar evidencias y priorizar las medidas correctivas según el impacto y la exposición de los activos.

## Proyecto anterior

[Operación Centinela I — Auditoría de seguridad web](https://github.com/livisleivacuadra-cpu/operacion-centinela)

## Aviso ético

Proyecto académico colaborativo, realizado exclusivamente en un entorno virtual autorizado y controlado con fines educativos.

Universidad Latina de Costa Rica — Técnico en Ciberseguridad, 2026.
