# 🛠️ 05 · Controles CIS y Líneas Base de Endurecimiento (*Hardening*)

![Capa](https://img.shields.io/badge/Capa_05-Controles_Operativos_%26_Hardening-B45309?style=flat-square)
![CIS Controls](https://img.shields.io/badge/CIS-Controls_v8.1_(IG1%E2%80%93IG3)-0F172A?style=flat-square)
![Benchmarks](https://img.shields.io/badge/Hardening_Privado-Windows_Server_2025_%7C_Azure_Storage-1D4ED8?style=flat-square)

[← Volver al índice principal](../README.md)

---

## 🎯 Propósito del Módulo

Este directorio marca el paso **de la gobernanza a la ejecución técnica**. Reúne los **Controles Críticos de Seguridad CIS v8.1** (documento público con atribución para uso no comercial) junto con la referencia documentada de las líneas base de endurecimiento (**CIS Benchmarks**) que utilizo en entorno privado para asegurar servidores corporativos y servicios en la nube.

---

## 📄 Contenido Disponible: CIS Controls v8.1

- **Archivo alojado:** [`Controls_v8.1Spanish_Version_March_25_2026.pdf`](./Controls_v8.1Spanish_Version_March_25_2026.pdf) *(edición en español, atribución al Center for Internet Security para fines educativos y de referencia no comercial)*.

### Cómo está Estructurado CIS Controls v8.1

El marco organiza **18 Controles Críticos de Seguridad** (desglosados en **153 salvaguardas** concretas y medibles) priorizados según el nivel de madurez y recursos de cada organización mediante tres **Grupos de Implementación (IG)**:

- **IG1 (Higiene Cibernética Esencial):** Punto de partida obligatorio para cualquier organización; agrupa las salvaguardas fundamentales contra los ataques más comunes.
- **IG2 (Entornos Operativos Complejos):** Controles adicionales para empresas con múltiples áreas, infraestructura híbrida o datos sensibles bajo exigencias regulatorias.
- **IG3 (Defensa Avanzada):** Salvaguardas orientadas a organizaciones con equipos dedicados de seguridad y exposición frente a adversarios sofisticados.

### Síntesis de los 18 Controles CIS v8.1

| Área Operativa | Controles Incluidos | Qué Protege en la Práctica |
| :--- | :--- | :--- |
| **Visibilidad y Configuración Base** | `01` Activos Empresariales · `02` Activos de Software · `04` Configuración Segura | Saber qué equipos y programas existen en la red y eliminar configuraciones inseguras por defecto. |
| **Datos, Identidad y Accesos** | `03` Protección de Datos · `05` Gestión de Cuentas · `06` Control de Acceso | Clasificación, cifrado, principio de mínimo privilegio, eliminación de cuentas inactivas y uso de MFA. |
| **Vulnerabilidades, Logs y Endpoints** | `07` Gestión Continua de Vulnerabilidades · `08` Registros de Auditoría · `09` Correo y Navegadores · `10` Defensas contra Malware | Parcheo sistemático, trazabilidad de eventos (*logs*), protección frente a *phishing* y control antimalware/EDR. |
| **Resiliencia y Seguridad de Red** | `11` Recuperación de Datos · `12` Infraestructura de Red · `13` Monitoreo y Defensa de Red | Respaldos probados y aislados frente a *ransomware*, segmentación de red y detección temprana de tráfico anómalo. |
| **Personas, Terceros, Apps y Respuesta** | `14` Concienciación · `15` Proveedores · `16` Seguridad de Aplicaciones · `17` Respuesta a Incidentes · `18` Pruebas de Penetración | Reducción de error humano, control de cadena de suministro, desarrollo seguro, atención de incidentes y validación ofensiva. |

---

## 🔒 Líneas Base de Endurecimiento (CIS Benchmarks — Biblioteca Privada)

> En estricto cumplimiento de los Términos de Uso del Center for Internet Security, **los archivos PDF de los CIS Benchmarks no se alojan en repositorios públicos de terceros**.

Las siguientes líneas base forman parte de mi biblioteca privada de laboratorio e ingeniería para configuración mediante Directiva de Grupo (GPO), auditoría técnica y remediación controlada:

| Tecnología Objetivo | Benchmark en Uso Privado | Controles Técnicos Clave Cubiertos |
| :--- | :--- | :--- |
| **Microsoft Windows Server 2025** | CIS Microsoft Windows Server 2025 Benchmark `v2.1.1` *(enfoque DC y MS)* | Políticas de contraseñas y bloqueo, asignación estricta de derechos de usuario, firma y enlace de canal LDAP, SMB 3.1.1 con cifrado, restricción/auditoría NTLM, Windows LAPS, protección de LSASS con bloqueo UEFI, VBS/Credential Guard, Firewall avanzado, auditoría granular de eventos y registro de bloques de PowerShell. |
| **Microsoft Azure Storage Services** | CIS Microsoft Azure Storage Services Benchmark `v2.0.1` | Endurecimiento de cuentas de almacenamiento en nube, restricciones de acceso público y red, cifrado en tránsito y en reposo, gestión segura de claves/SAS y registro de auditoría sobre datos almacenados. |

---

## 🔍 Aplicación Operativa

- **Alcance:** Traduce objetivos de gobierno y cumplimiento en listas priorizadas de salvaguardas (CIS Controls v8.1) y configuraciones exactas de sistema operativo, Active Directory y nube (CIS Benchmarks).
- **Aplicación práctica:** Permite ejecutar mejoras de alto impacto con orden metodológico —empezando por **IG1** y **Nivel 1** de endurecimiento— reduciendo superficie de ataque sin interrumpir la operación productiva y documentando excepciones justificadas.
- **Casos de consulta:** Diagnóstico inicial de higiene cibernética (`IG1`), creación y auditoría de GPOs en Controladores de Dominio y Servidores Miembros (`Windows Server 2025`), revisión de seguridad en almacenamiento en la nube (`Azure Storage`) y cierre de hallazgos de auditoría interna.

---

## 🔗 Integración con Otros Módulos

- **Hacia arriba ([`03-estandares-iso-iec`](../03-estandares-iso-iec/) y [`04-marcos-nist`](../04-marcos-nist/)):** Cada salvaguarda de **CIS v8.1** y cada recomendación de los Benchmarks se mapea directamente a **NIST CSF 2.0**, **NIST SP 800-53 Rev. 5** y **ISO/IEC 27002:2022**.
- **Hacia abajo ([`06-mitre-attck`](../06-mitre-attck/)):** Los controles de identidad, registros y endurecimiento aquí aplicados se validan frente a tácticas y técnicas adversarias reales (*Credential Access*, *Lateral Movement*, *Defense Evasion* y *Exfiltration*).

> Descarga oficial y gratuita para uso no comercial disponible directamente en [CIS WorkBench / CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks).