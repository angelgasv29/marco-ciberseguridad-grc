# 🎯 06 · MITRE ATT&CK — Metodología de Mapeo y CTI Accionable

![Capa](https://img.shields.io/badge/Capa_06-Defensa_Informada_por_Amenazas-B91C1C?style=flat-square)
![Enfoque](https://img.shields.io/badge/Enfoque-Uso_Adecuado_del_Marco_%7C_CTI-0F172A?style=flat-square)
![Referencia](https://img.shields.io/badge/MITRE-ATT%26CK_Mapping-B45309?style=flat-square)

[← Volver al índice principal](../README.md)

---

## 🎯 Propósito del Módulo

Conocer la matriz **MITRE ATT&CK** no consiste en memorizar códigos de técnicas, sino en **aplicar el marco con criterio metodológico** para tomar mejores decisiones defensivas. Este directorio reúne guías enfocadas en el **uso adecuado del marco**: cómo mapear evidencia real sin sesgos, cómo convertir inteligencia de amenazas (*CTI*) en detecciones y controles concretos, y cómo cruzar ATT&CK con los estándares preventivos del resto del repositorio.

---

## 📂 Documentación Incluida

| Documento | Archivo en el Directorio | Aporte Metodológico |
| :--- | :--- | :--- |
| **Best Practices for MITRE ATT&CK Mapping** *(Traducción)* | `traduccion de Best Practices for MITRE ATTCK Mapping.pdf` | Criterios rigurosos de MITRE para asignar técnicas y subtécnicas a partir de evidencia observable, evitando sobreasignaciones, supuestos infundados o sesgos analíticos. |
| **Turning Intelligence into Action (CTI + ATT&CK)** | `esquema-cti-turning-intelligence-into-action-mitre-attack-2019.pdf` | Esquema operativo para transformar reportes de amenazas y comportamientos adversarios en prioridades de monitoreo, caza de amenazas (*threat hunting*) y endurecimiento. |
| **Framework Mapping — MITRE ATT&CK** *(Contextualización)* | `contextualizacion de Framework_Mapping_MITRE_ATT&CK -varonis.pdf` | Guía aplicada para contextualizar tácticas adversarias frente a controles de seguridad, visibilidad de datos y arquitectura defensiva. |

---

## 🔍 Aplicación Operativa

- **Alcance:** Metodología de mapeo técnico, análisis estructurado de tácticas, técnicas y procedimientos (TTPs) y vinculación entre inteligencia de amenazas y controles defensivos.
- **Aplicación práctica:** Cierra el ciclo de ciberseguridad validando si las configuraciones aplicadas en Windows Server, nube y red realmente cubren los vectores usados en ataques reales (acceso inicial, robo de credenciales, movimiento lateral, evasión de defensas y exfiltración).
- **Casos de consulta:** Validación de cobertura de *logs* y reglas de alerta tras aplicar *hardening* (`CIS` / `NIST`), análisis estructurado *post-mortem* de un incidente, priorización de brechas de visibilidad y justificación técnica de inversiones defensivas ante gerencia.

---

## 🔗 Relación con las Capas Preventivas

Este módulo cierra la arquitectura del repositorio operando como **capa de verificación**:

1. **Valida a [`05-controles-cis`](../05-controles-cis/):** Confirma qué técnicas adversarias quedan mitigadas o registradas al aplicar CIS Controls v8.1 y líneas base de endurecimiento (por ejemplo, protección de LSASS y auditoría de procesos en Windows Server 2025 frente a *Credential Access* y *Execution*).
2. **Alimenta a [`04-marcos-nist`](../04-marcos-nist/) y [`03-estandares-iso-iec`](../03-estandares-iso-iec/):** Aporta evidencia real de amenazas para refinar el análisis de riesgos (**ISO/IEC 27005**), las funciones de detección y respuesta (**NIST CSF 2.0 / SP 800-61**) y las métricas de eficacia del SGSI (**ISO/IEC 27004**).

> Referencia oficial en línea y versión vigente de la matriz: [MITRE ATT&CK — attack.mitre.org](https://attack.mitre.org/).