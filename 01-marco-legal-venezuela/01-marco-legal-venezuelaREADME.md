# ⚖️ 01 · Marco Legal de Venezuela (Legislación TIC y Telecomunicaciones)

![Capa](https://img.shields.io/badge/Capa_01-Marco_Legal_Nacional-1D4ED8?style=flat-square)
![Jurisdicción](https://img.shields.io/badge/Jurisdicción-Venezuela-0F172A?style=flat-square)
![Licencia](https://img.shields.io/badge/Documentos-Públicos_Oficiales-047857?style=flat-square)

[← Volver al índice principal](../README.md)

---

## 🎯 Propósito del Módulo

Este directorio concentra la base jurídica nacional que regula la seguridad informática, la validez legal de la información electrónica, la operación de redes de telecomunicaciones y el tratamiento de datos en Venezuela. Constituye el **punto de partida normativo** para justificar políticas internas de seguridad, resguardo de evidencia digital y cumplimiento organizacional.

---

## 📂 Contenido del Directorio

### Legislación Base (Raíz del módulo)

| Instrumento Legal | Sigla | Enfoque en Ciberseguridad y Cumplimiento |
| :--- | :---: | :--- |
| **Ley Especial contra los Delitos Informáticos** | `LECDI` | Tipifica conductas ilícitas contra sistemas, datos, privacidad, propiedad intelectual y orden económico; sirve de sustento para prevención y respuesta ante incidentes con alcance penal. |
| **Ley sobre Mensajes de Datos y Firmas Electrónicas** | `LMDFE` | Reconoce eficacia probatoria a mensajes de datos y firmas electrónicas; constituye la ley habilitante de la infraestructura nacional de certificación y de **SUSCERTE**. |
| **Ley de Infogobierno** *(Gaceta Oficial N.° 40.274)* | `LI` | Establece principios de seguridad, integridad, disponibilidad, interoperabilidad y estándares en la gestión pública y su interacción con terceros. |
| **Ley sobre Acceso e Intercambio Electrónico de Datos, Información y Documentos entre los Órganos y Entes del Estado** | `Interoperabilidad` | Regula criterios de seguridad, trazabilidad y confiabilidad en el intercambio electrónico de información y documentos. |
| **Ley Orgánica de Telecomunicaciones** | `LOTEL` | Marco regulatorio de redes, servicios de telecomunicaciones, inviolabilidad de las comunicaciones y competencias de **CONATEL**. |
| **Ley Orgánica de Ciencia, Tecnología e Innovación (2022)** | `LOCTI` | Marco institucional del ecosistema científico-tecnológico nacional, gobernanza y aportes vinculados a tecnología e innovación. |

### Subdirectorios Complementarios

| Subdirectorio | Contenido | Utilidad Práctica |
| :--- | :--- | :--- |
| **[`normativa-sectorial/`](./normativa-sectorial/)** | Plan Nacional de Telecomunicaciones 2025–2031 y glosario técnico oficial de telecomunicaciones. | Referencia estratégica sobre infraestructura de conectividad y terminología regulatoria unificada. |
| **[`info/`](./info/)** | Documento de análisis sobre el estado regulatorio de la protección de datos personales en Venezuela. | Diagnóstico de la brecha local en privacidad para justificar la adopción complementaria de **ISO/IEC 27701:2025**. |

---

## 🔍 Aplicación Operativa

- **Alcance:** Cubre las obligaciones jurídicas transversales en materia TIC, telecomunicaciones, validez probatoria digital y delitos informáticos aplicables en el país.
- **Aplicación práctica:** Permite sustentar políticas de uso aceptable de activos TI, cláusulas de confidencialidad, preservación de registros (*logs*) como prueba y evaluación de exposición legal ante incidentes.
- **Casos de consulta:** Incidentes de acceso no autorizado o fraude interno (`LECDI`), validación jurídica de documentos y correos corporativos (`LMDFE`), proyectos con intercambio de datos o sector telecomunicaciones (`LOTEL` / Interoperabilidad) y evaluación de privacidad (`info/`).

---

## 🔗 Conexión con el Resto del Repositorio

- **Hacia [`02-suscerte-venezuela`](../02-suscerte-venezuela/):** Las providencias, normas PKI y procedimientos de auditoría TIC de SUSCERTE desarrollan técnicamente lo dispuesto en la **LMDFE** y la **LOCTI**.
- **Hacia [`03-estandares-iso-iec`](../03-estandares-iso-iec/) y [`04-marcos-nist`](../04-marcos-nist/):** Las obligaciones legales locales se traducen en controles auditables dentro de **ISO/IEC 27001/27002**, **ISO/IEC 27701** y **NIST CSF 2.0**.