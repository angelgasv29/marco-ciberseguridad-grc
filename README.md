# 🛡️ Marco de Ciberseguridad y GRC

**Integración de la Legislación TIC de Venezuela con Estándares Internacionales de Seguridad y Cumplimiento**

![Enfoque](https://img.shields.io/badge/Enfoque-Ciberseguridad_%26_GRC-0F172A?style=flat-square)
![Venezuela](https://img.shields.io/badge/Marco_Nacional-Legislación_TIC_%7C_SUSCERTE-1D4ED8?style=flat-square)
![ISO/IEC](https://img.shields.io/badge/ISO%2FIEC-27001_%7C_27701_%7C_42001_%7C_19011-0369A1?style=flat-square)
![NIST](https://img.shields.io/badge/NIST-CSF_2.0_%7C_800--53_%7C_Zero_Trust_%7C_AI_RMF-047857?style=flat-square)
![CIS](https://img.shields.io/badge/CIS-Controls_v8.1_%7C_Hardening-B45309?style=flat-square)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK_Mapping_%26_CTI-B91C1C?style=flat-square)

---

## 🎯 Propósito y Enfoque Profesional

La ciberseguridad efectiva exige trazabilidad completa entre **obligación legal**, **gobierno del riesgo** y **control técnico verificable**. Este repositorio consolida el marco documental que utilizo para diseñar, auditar y fortalecer infraestructuras seguras, conectando:

- **Cumplimiento regulatorio local:** Legislación TIC venezolana, telecomunicaciones, interoperabilidad, protección de datos y normativa técnica de **SUSCERTE**.
- **Gobernanza y gestión de riesgos:** Sistemas de gestión **ISO/IEC** (seguridad, privacidad, IA, continuidad, servicios TI y auditoría) y marcos **NIST** (CSF 2.0, SP 800-53, respuesta a incidentes, identidad digital, *Zero Trust* y riesgos de IA).
- **Operación y defensa informada por amenazas:** Controles críticos **CIS v8.1**, líneas base de endurecimiento (*hardening*) para **Windows Server 2025** y **Azure Storage**, y metodología de mapeo e inteligencia accionable sobre **MITRE ATT&CK**.

---

## 💡 Valor Práctico: Aspectos Críticos que Suelen Pasar Desapercibidos

En muchos entornos empresariales la seguridad informática aún se limita al mantenimiento reactivo o al antivirus, dejando expuestos puntos clave que solo salen a la luz cuando ocurre una interrupción, una pérdida de datos o una auditoría. Este compendio sirve como referencia ordenada para atender cuatro frentes habituales del negocio:

| Aspecto que suele pasar desapercibido | Impacto real en la operación | Cómo lo respalda este repositorio |
| :--- | :--- | :--- |
| **Configuraciones por defecto y accesos sin control** | Cuentas compartidas, privilegios excesivos o servidores sin endurecimiento facilitan incidentes de *ransomware*, robo de credenciales y paradas de servicio. | Controles CIS v8.1, *hardening* (Windows Server 2025 / Azure) y arquitectura *Zero Trust* (`04`, `05`). |
| **Falta de trazabilidad y evidencia digital válida** | Sin registros de auditoría (*logs*) ni resguardo adecuado, ante un fraude interno o incidente resulta difícil reconstruir lo ocurrido o sustentar acciones legales. | LECDI, LMDFE, Normas de Auditoría SUSCERTE e ISO 19011 (`01`, `02`, `03`). |
| **Continuidad operativa no documentada** | Depender de respaldos informales sin procedimientos claros de respuesta convierte un fallo técnico o ataque en días de inactividad y pérdidas financieras. | ISO 22301 (Continuidad) y NIST SP 800-61 Rev. 3 (Respuesta a incidentes) (`03`, `04`). |
| **Uso de nube, datos sensibles e IA sin lineamientos** | Manejar información corporativa, de clientes o de empleados sin criterios de clasificación expone activos críticos y genera vulnerabilidades silenciosas. | Providencia 09, análisis de protección de datos, ISO/IEC 27701, 42001 y NIST AI RMF (`01`, `02`, `03`, `04`). |

---

## 🏗️ Cómo está Organizado este Marco (De la Ley al Control Técnico)

En lugar de agrupar documentos de forma aislada, el repositorio sigue el **orden lógico con el que se construye un programa real de seguridad de la información**, avanzando desde el mandato legal hasta la validación técnica frente a ataques:

1. **Nivel 1 · Qué exige la ley (`01-marco-legal-venezuela` y `02-suscerte-venezuela`):** Define las obligaciones jurídicas, responsabilidades penales, validez de firmas electrónicas, clasificación de información y requisitos de auditoría TIC aplicables en Venezuela.
2. **Nivel 2 · Cómo se gobierna y gestiona el riesgo (`03-estandares-iso-iec` y `04-marcos-nist`):** Traduce esas obligaciones en políticas corporativas, análisis de riesgos, arquitectura *Zero Trust*, planes de continuidad y procedimientos de respuesta a incidentes reconocidos internacionalmente.
3. **Nivel 3 · Qué controles técnicos se configuran (`05-controles-cis`):** Convierte las políticas en acciones concretas sobre servidores, redes, cuentas y almacenamiento en la nube mediante controles priorizados (CIS Controls v8.1) y guías de endurecimiento (*hardening*).
4. **Nivel 4 · Cómo se valida frente a amenazas reales (`06-mitre-attck`):** Verifica si los controles implementados realmente detectan o bloquean las tácticas y técnicas usadas por atacantes reales, cerrando brechas antes de un incidente.

---

## 📂 Mapa del Repositorio

| Módulo | Directorio | Alcance Principal | Disponibilidad / Licencia |
| :--- | :--- | :--- | :--- |
| **01 · Marco Legal Nacional** | [`01-marco-legal-venezuela`](./01-marco-legal-venezuela/) | Leyes TIC de Venezuela, telecomunicaciones, interoperabilidad, plan sectorial y análisis de datos personales. | Documentos públicos oficiales |
| **02 · Normativa SUSCERTE** | [`02-suscerte-venezuela`](./02-suscerte-venezuela/) | Providencias, clasificación de información, normas PKI, auditoría TIC, PEI 2026–2031 y guías prácticas. | Material oficial de libre acceso |
| **03 · Estándares ISO/IEC** | [`03-estandares-iso-iec`](./03-estandares-iso-iec/) | Catálogo de 10 normas ISO/IEC aplicadas a SGSI, riesgos, privacidad, IA, continuidad, servicios TI y auditoría. | Referencia privada *(cumplimiento IP)* |
| **04 · Marcos NIST** | [`04-marcos-nist`](./04-marcos-nist/) | CSF 2.0, SP 800-53 Rev. 5.2.0, SP 800-61 Rev. 3, SP 800-63-4, SP 800-207 (*Zero Trust*) y AI RMF 1.0. | Dominio público oficial |
| **05 · Controles CIS** | [`05-controles-cis`](./05-controles-cis/) | CIS Controls v8.1 (IG1–IG3) y referencia de líneas base de *hardening* para Windows Server 2025 y Azure Storage. | Controles con atribución · Benchmarks privados |
| **06 · MITRE ATT&CK** | [`06-mitre-attck`](./06-mitre-attck/) | Metodología de mapeo riguroso, mejores prácticas y conversión de CTI en defensa accionable. | Guías de referencia metodológica |

---

## 🔍 Inventario Técnico por Módulo

<details>
<summary><strong>⚖️ 01 · Marco Legal de Venezuela</strong> — Legislación TIC, telecomunicaciones y protección de datos</summary>
<br>

- **Legislación base:**
  - Ley Especial contra los Delitos Informáticos (LECDI).
  - Ley sobre Mensajes de Datos y Firmas Electrónicas (LMDFE).
  - Ley de Infogobierno (Gaceta Oficial N.° 40.274).
  - Ley sobre Acceso e Intercambio Electrónico de Datos, Información y Documentos entre los Órganos y Entes del Estado (Interoperabilidad).
  - Ley Orgánica de Telecomunicaciones (LOTEL) y Ley Orgánica de Ciencia, Tecnología e Innovación (LOCTI 2022).
- **[`normativa-sectorial/`](./01-marco-legal-venezuela/normativa-sectorial/):** Plan Nacional de Telecomunicaciones 2025–2031 y glosario técnico de telecomunicaciones.
- **[`info/`](./01-marco-legal-venezuela/info/):** Análisis sobre el estado regulatorio de la protección de datos personales en Venezuela.

</details>

<details>
<summary><strong>🔐 02 · SUSCERTE Venezuela</strong> — Estándares de certificación electrónica, clasificación y auditoría TIC</summary>
<br>

- **[`01-providencia-y-clasificacion/`](./02-suscerte-venezuela/01-providencia-y-clasificacion/):** Providencia 09 (clasificación y tratamiento de la información en la APN) y Providencia 016 (normas técnicas de la infraestructura nacional de certificación electrónica).
- **[`02-normas-tecnicas-pki/`](./02-suscerte-venezuela/02-normas-tecnicas-pki/):** Normas técnicas para Proveedores de Servicios de Certificación (PSC), políticas de certificados, certificación cruzada, gestión de cambios e inspecciones.
- **[`03-auditoria-tic/`](./02-suscerte-venezuela/03-auditoria-tic/):** Procedimientos de auditoría en TIC, modelo de informe, registro y código de ética para auditores, y auditoría PKI.
- **[`04-planificacion-y-formatos/`](./02-suscerte-venezuela/04-planificacion-y-formatos/):** Plan Estratégico Institucional (PEI SUSCERTE 2026–2031) y planillas oficiales de acreditación e incorporación.
- **[`05-guias-y-concienciacion/`](./02-suscerte-venezuela/05-guias-y-concienciacion/):** Libro de identidad electrónica, control de acceso, gestión segura de contraseñas y prevención de robo de identidad.

</details>

<details>
<summary><strong>📐 03 · Estándares ISO/IEC</strong> — Biblioteca privada de gobierno, riesgo, privacidad, IA y auditoría</summary>
<br>

En cumplimiento estricto de derechos de autor, los textos íntegros de ISO/IEC se mantienen en biblioteca privada de trabajo. El detalle de aplicación de cada estándar se documenta en [`03-estandares-iso-iec/README.md`](./03-estandares-iso-iec/README.md):

- **Seguridad y Riesgos:** ISO/IEC 27001:2022, ISO/IEC 27002:2022, ISO/IEC 27003:2017, ISO/IEC 27004:2016 e ISO/IEC 27005:2022.
- **Privacidad e IA:** ISO/IEC 27701:2025 (SGPI) e ISO/IEC 42001:2023 (SGIA).
- **Resiliencia, Servicios y Auditoría:** ISO 22301:2019 (Continuidad), ISO/IEC 20000-1:2018 (Servicios TI) e ISO 19011:2026 (Auditoría).

</details>

<details>
<summary><strong>🧭 04 · Marcos NIST</strong> — Estándares federales de referencia y arquitectura moderna</summary>
<br>

- **NIST CSF 2.0:** Marco de ciberseguridad en sus seis funciones (*Govern, Identify, Protect, Detect, Respond, Recover*).
- **NIST SP 800-53 (Rev. 5, Release 5.2.0):** Catálogo integral de controles técnicos, operativos y de privacidad.
- **NIST SP 800-61 Rev. 3 (abril 2025):** Guía actualizada de gestión y respuesta a incidentes alineada con CSF 2.0.
- **NIST SP 800-63-4 (julio 2025):** Directrices modernas de identidad digital y autenticación.
- **NIST SP 800-207:** Principios y despliegue de arquitectura *Zero Trust*.
- **NIST AI RMF 1.0:** Gestión de riesgos en sistemas de Inteligencia Artificial (complemento operativo de ISO/IEC 42001).

</details>

<details>
<summary><strong>🛠️ 05 · Controles CIS</strong> — Higiene cibernética priorizada y líneas base de endurecimiento</summary>
<br>

- **CIS Controls v8.1 (versión en español):** 18 controles críticos estructurados por Grupos de Implementación (**IG1**, **IG2**, **IG3**) para priorización de defensas.
- **Líneas base de *hardening* (referencia privada conforme a términos de uso de CIS):** Endurecimiento de infraestructura híbrida y local basado en **CIS Microsoft Windows Server 2025 Benchmark (v2.1.1)** y **CIS Microsoft Azure Storage Services Benchmark (v2.0.1)** — detalle en [`05-controles-cis/README.md`](./05-controles-cis/README.md).

</details>

<details>
<summary><strong>🎯 06 · MITRE ATT&CK</strong> — Metodología para el uso adecuado del marco y CTI accionable</summary>
<br>

- **Buenas prácticas de mapeo:** Criterios técnicos para asignar evidencia, incidentes y controles a tácticas y técnicas ATT&CK sin sesgos ni falsos positivos (*Best Practices for MITRE ATT&CK Mapping*).
- **Inteligencia accionable:** Integración de inteligencia de amenazas (CTI) en decisiones defensivas y priorización de detecciones (*Turning Intelligence into Action*).
- **Contextualización de mapeo entre marcos:** Referencia aplicada para cruzar detecciones ATT&CK con controles preventivos y de monitoreo (*Framework Mapping*).

</details>

---

## 🔗 Matriz de Trazabilidad GRC: Por Qué Importa Conectar lo Legal con lo Técnico

En entornos corporativos reales, las leyes establecen **qué debe protegerse**, pero no indican cómo configurar un servidor; a la inversa, una configuración técnica segura por sí sola no basta si no puede demostrarse ante una auditoría que responde a un requisito normativo.

Esta matriz resuelve esa brecha bajo el principio de **"implementar una vez, cumplir con múltiples marcos"**: permite justificar decisiones técnicas ante gerencia, reducir duplicidad de controles y evidenciar trazabilidad directa entre la regulación venezolana, los estándares internacionales y las amenazas reales.

| Dominio | Requisito Local (Venezuela) | Gobierno (ISO/IEC) | Arquitectura (NIST) | Control Técnico (CIS / Hardening) | Amenaza Mitigada (MITRE ATT&CK) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Clasificación e Intercambio** | Providencia 09 · Ley de Interoperabilidad | ISO 27002 (`A.5.12`) | CSF 2.0 (`ID.AM` · `PR.DS`) | CIS Control 3 (Data Protection) | Collection · Exfiltration |
| **Identidad, PKI y Zero Trust** | LMDFE · Normas PKI SUSCERTE | ISO 27002 (`A.5.15`–`A.5.18`) | SP 800-63-4 · SP 800-207 | CIS Controles 5 y 6 · Win Server 2025 | Credential Access · Privilege Escalation |
| **Privacidad y Nube** | Análisis Protección de Datos VE | ISO/IEC 27701:2025 | SP 800-53 (Controles PT) | CIS Control 3 · Azure Storage v2.0.1 | Discovery · Exfiltration |
| **Gobernanza y Riesgo de IA** | LOCTI · Ley de Infogobierno | ISO/IEC 42001:2023 · 27005:2022 | NIST AI RMF 1.0 · CSF (`GV.RM`) | CIS Controles 1, 2 y 4 | Gestión de superficie y abuso |
| **Auditoría, Resiliencia e Incidentes** | Normas 043, 045, 075 · LECDI | ISO 19011:2026 · ISO 22301:2019 | SP 800-61 Rev. 3 (`DE.CM` · `RS.MA`) | CIS Controles 8 y 17 | Mapeo CTI · Defense Evasion · Impact |

> **Ejemplo práctico de lectura:** Al fortalecer la identidad en **Windows Server 2025** siguiendo los **CIS Controles 5 y 6**, una organización bloquea técnicas de *Credential Access* y *Privilege Escalation* (**MITRE ATT&CK**), satisface la arquitectura de identidad y *Zero Trust* (**NIST SP 800-63-4 / 800-207**), demuestra cumplimiento de los controles `A.5.15`–`A.5.18` de **ISO/IEC 27002:2022** y respalda la integridad de credenciales y firmas exigida por la **LMDFE y SUSCERTE**.

---

## ⚖️ Cumplimiento Legal y Propiedad Intelectual

> **La ética y el cumplimiento normativo son la base de cualquier práctica profesional en ciberseguridad.**

- **Documentación pública y abierta:** Las leyes venezolanas, providencias oficiales de SUSCERTE y publicaciones técnicas de NIST se alojan en calidad de documentos públicos o de distribución abierta oficial. **CIS Controls v8.1** se mantiene con atribución expresa al Center for Internet Security para fines educativos y no comerciales.
- **Respeto a estándares con derechos reservados:** Los documentos íntegros sujetos a licencias restrictivas —como las normas **ISO/IEC** y los **CIS Benchmarks**— no se redistribuyen en este repositorio público; su presencia se documenta mediante índices técnicos de referencia que acreditan su aplicación práctica en el área.
- **Alcance:** Este repositorio tiene fines de documentación técnica, arquitectura de cumplimiento y estudio en ciberseguridad y GRC; no sustituye asesoría jurídica ni auditorías formales de certificación.

---

*Arquitectura documental de Ciberseguridad y GRC · Actualizado diciembre 2026*
