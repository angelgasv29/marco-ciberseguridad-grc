# 📐 03 · Estándares Internacionales ISO/IEC — Gobernanza, Riesgo y Cumplimiento

![Capa](https://img.shields.io/badge/Capa_03-Gobernanza_%26_Sistemas_de_Gestión-0369A1?style=flat-square)
![Principio](https://img.shields.io/badge/Cumplimiento-Respeto_a_Propiedad_Intelectual-0F172A?style=flat-square)
![ISO/IEC](https://img.shields.io/badge/Familia-27001_%7C_27002_%7C_27005_%7C_27701_%7C_42001_%7C_22301_%7C_20000--1_%7C_19011-047857?style=flat-square)

[← Volver al índice principal](../README.md)

---

## 🛡️ Declaración de Cumplimiento y Disponibilidad Documental

> **En ciberseguridad, el rigor técnico no existe sin integridad profesional: el cumplimiento normativo comienza por respetar los derechos de autor y las licencias de uso.**

Las normas **ISO/IEC** son estándares internacionales sujetos a derechos de propiedad intelectual restringida. Por esta razón, **sus textos íntegros no se alojan ni redistribuyen en este repositorio público**.

Todas las normas y referencias técnicas listadas a continuación forman parte de mi **biblioteca privada de trabajo y consulta activa**, reservada para su aplicación directa en el ejercicio del área: diseño de controles, análisis de riesgos, auditorías técnicas, endurecimiento de infraestructura y alineación con los marcos legales y operativos de este repositorio.

---

## 📚 Inventario de Estándares en Biblioteca Privada

### Núcleo de Seguridad de la Información y Riesgos (Familia ISO/IEC 27000)

| Estándar | Edición | Rol en Ciberseguridad y GRC |
| :--- | :---: | :--- |
| **ISO/IEC 27001** | `2022` | Norma certificable que define los requisitos del Sistema de Gestión de Seguridad de la Información (SGSI): contexto, liderazgo, planificación, operación, evaluación del desempeño y mejora continua (cláusulas 4–10 y Anexo A). |
| **ISO/IEC 27002** | `2022` | Guía técnica de referencia para implementar los **93 controles de seguridad** agrupados en cuatro temas (organizacionales, de personas, físicos y tecnológicos) que fundamentan la Declaración de Aplicabilidad (SoA). |
| **ISO/IEC 27003** | `2017` | Guía práctica de implementación del SGSI: explica cómo aterrizar cada cláusula de ISO/IEC 27001 en políticas, roles, alcance y evidencia verificable dentro de una organización. |
| **ISO/IEC 27004** | `2016` | Marco de medición y métricas (KPIs/KRIs) para demostrar con datos objetivos si los controles implantados realmente reducen riesgo y cumplen sus metas operativas. |
| **ISO/IEC 27005** | `2022` | Metodología formal de gestión de riesgos de seguridad de la información: identificación de activos, amenazas y vulnerabilidades, evaluación de impacto y criterios de tratamiento del riesgo. |

### Privacidad, Inteligencia Artificial, Resiliencia, Servicios TI y Auditoría

| Estándar | Edición | Rol en Ciberseguridad y GRC |
| :--- | :---: | :--- |
| **ISO/IEC 27701** | `2025` | Sistema de Gestión de Información de Privacidad (SGPI) para proteger Datos de Identificación Personal (PII), cubriendo las brechas donde la legislación local aún no cuenta con una ley orgánica específica de protección de datos. |
| **ISO/IEC 42001** | `2023` | Sistema de Gestión de Inteligencia Artificial (SGIA) para gobernar el ciclo de vida, riesgos, sesgos, exposición de datos y uso responsable de soluciones de IA en entornos corporativos. |
| **ISO 22301** | `2019` | Sistema de Gestión de Continuidad del Negocio (SGCN): Análisis de Impacto al Negocio (BIA), definición de RTO/RPO y planes de recuperación operativa frente a *ransomware* o caídas críticas. |
| **ISO/IEC 20000-1** | `2018` | Sistema de Gestión de Servicios TI (SGSTI): gobierno formal de gestión de cambios, incidentes, problemas y configuración para evitar brechas introducidas por cambios no controlados en producción. |
| **ISO 19011** | `2026` | Directrices internacionales para planificar, ejecutar y documentar auditorías de sistemas de gestión basadas en evidencia objetiva, muestreo e independencia técnica. |

### Material Técnico Complementario (Consulta Privada)

- **ISO 27001 Foundation:** Material formativo de fundamentos estructurales del SGSI y preparación de base para auditoría e implantación.
- **Guía técnica de referencia ISO/IEC 27005:2022 (SGS):** Apoyo metodológico complementario para interpretación y aplicación práctica de la gestión de riesgos.

---

## 🔍 Aplicación Operativa

- **Alcance:** Cubre el ciclo completo de gobierno de ciberseguridad corporativa: seguridad de la información, riesgos, métricas, privacidad, gobernanza de IA, continuidad operativa, gestión de servicios TI y auditoría.
- **Aplicación práctica:** Permite pasar de acciones técnicas aisladas a un programa estructurado, auditable y defendible ante dirección general, clientes o entes reguladores, justificando cada control en función del riesgo real del negocio.
- **Casos de consulta:** Diseño o evaluación de brechas de un SGSI (`27001`/`27003`), selección de controles y SoA (`27002`), matrices de riesgo (`27005`), indicadores de seguridad (`27004`), protección de datos personales (`27701`), políticas de uso de IA (`42001`), planes de continuidad (`22301`), control de cambios en servidores (`20000-1`) y preparación de auditorías internas (`19011`).

---

## 🔗 Conexión con el Resto del Repositorio

- **Con [`01-marco-legal-venezuela`](../01-marco-legal-venezuela/) y [`02-suscerte-venezuela`](../02-suscerte-venezuela/):** Traduce las exigencias locales (LECDI, LMDFE, Providencia 09 y Normas de Auditoría TIC) en procesos gestionables y auditables.
- **Con [`04-marcos-nist`](../04-marcos-nist/) y [`05-controles-cis`](../05-controles-cis/):** Mientras ISO/IEC define **qué debe gobernarse y demostrarse**, NIST y CIS aportan la **arquitectura técnica y la configuración exacta** para cumplir esos controles en infraestructura real.

> Adquisición oficial disponible directamente en el catálogo de la Organización Internacional de Normalización: [ISO Store — iso.org](https://www.iso.org/standards.html).