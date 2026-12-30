# 🧭 04 · Marcos y Publicaciones Especiales NIST

![Capa](https://img.shields.io/badge/Capa_04-Arquitectura_%26_Controles_NIST-047857?style=flat-square)
![Publicaciones](https://img.shields.io/badge/NIST-CSF_2.0_%7C_800--53_%7C_800--61_%7C_800--63_%7C_800--207_%7C_AI_RMF-0F172A?style=flat-square)
![Licencia](https://img.shields.io/badge/Licencia-Dominio_Público_Oficial-0369A1?style=flat-square)

[← Volver al índice principal](../README.md)

---

## 🎯 Propósito del Módulo

Este directorio aloja seis publicaciones fundamentales del **National Institute of Standards and Technology (NIST)**, de dominio público oficial. Dentro del repositorio, NIST cumple el rol de **puente técnico y arquitectónico** entre la gobernanza de los sistemas de gestión **ISO/IEC** y la ejecución operativa sobre servidores y nube definida en **CIS**.

---

## 📂 Publicaciones Incluidas

| Publicación | Edición / Versión | Dominio Principal | Rol dentro de la Arquitectura GRC |
| :--- | :---: | :--- | :--- |
| **NIST Cybersecurity Framework (CSF)** | `2.0` | Gobernanza y Gestión Integral | Estructura todo el programa de ciberseguridad en seis funciones: *Govern (GV), Identify (ID), Protect (PR), Detect (DE), Respond (RS) y Recover (RC)*. |
| **NIST SP 800-53** | `Rev. 5 (Release 5.2.0)` | Catálogo de Controles | Catálogo maestro de controles técnicos, operativos y de privacidad (20 familias) para diseñar líneas base y cruzar requisitos con **ISO/IEC 27002**. |
| **NIST SP 800-61** | `Rev. 3` *(abril 2025)* | Respuesta a Incidentes | Guía actualizada para preparación, detección, contención, erradicación y recuperación ante incidentes, alineada directamente con **CSF 2.0**. |
| **NIST SP 800-63-4** | `Rev. 4` *(julio 2025)* | Identidad Digital | Directrices técnicas modernas para verificación de identidad, autenticación resistente a *phishing*, federación y gestión del ciclo de vida de credenciales. |
| **NIST SP 800-207** | `Vigente` | Arquitectura *Zero Trust* | Principios y modelos de despliegue para eliminar la confianza implícita por ubicación de red y exigir verificación continua por identidad, dispositivo y contexto. |
| **NIST AI RMF** | `1.0` | Riesgos en Inteligencia Artificial | Marco operativo (*Govern, Map, Measure, Manage*) para identificar y mitigar riesgos en sistemas de IA, complementando a **ISO/IEC 42001:2023**. |

---

## 🔍 Aplicación Operativa

- **Alcance:** Cubre gobierno de ciberseguridad, selección granular de controles, gestión moderna de incidentes, identidad digital, segmentación *Zero Trust* y gestión de riesgos en IA.
- **Aplicación práctica:** Permite diagnosticar el nivel de madurez real de una organización, definir controles técnicos auditables con criterios claros y estructurar protocolos de respuesta antes de que ocurra una brecha o un evento de *ransomware*.
- **Casos de consulta:** Evaluación inicial de postura de seguridad (`CSF 2.0`), diseño de políticas de contraseñas y MFA (`SP 800-63-4`), redacción de planes de respuesta a incidentes (`SP 800-61 Rev. 3`), segmentación de redes híbridas (`SP 800-207`), selección de controles de privacidad/seguridad (`SP 800-53`) y evaluación de adopciones de IA (`AI RMF 1.0`).

---

## 🔗 Integración con Otros Módulos

- **Con [`03-estandares-iso-iec`](../03-estandares-iso-iec/):** `SP 800-53` detalla técnicamente el Anexo A de **ISO/IEC 27001/27002**; `AI RMF 1.0` operacionaliza **ISO/IEC 42001:2023**; `SP 800-61 Rev. 3` se articula con la continuidad de **ISO 22301**.
- **Con [`05-controles-cis`](../05-controles-cis/):** Cada control de **CIS v8.1** y cada regla de los **CIS Benchmarks** (Windows Server 2025 / Azure) mapea directamente a subcategorías de **CSF 2.0** y controles de **SP 800-53**.
- **Nota de derechos:** Las publicaciones de NIST constituyen obra del Gobierno Federal de los Estados Unidos y se encuentran en dominio público, permitiendo su resguardo íntegro con fines de consulta y referencia técnica.