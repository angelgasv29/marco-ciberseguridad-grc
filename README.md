# 🛡️ Marco de Ciberseguridad y GRC

**Base Documental y Guía Técnica de Cumplimiento TIC en Venezuela Integrada con Estándares Internacionales de Seguridad**

![Enfoque](https://img.shields.io/badge/Enfoque-Ciberseguridad_%26_GRC-0F172A?style=flat-square)
![Venezuela](https://img.shields.io/badge/Marco_Nacional-Legislación_TIC_%7C_SUSCERTE-1D4ED8?style=flat-square)
![ISO/IEC](https://img.shields.io/badge/ISO%2FIEC-27001_%7C_27701_%7C_42001_%7C_19011-0369A1?style=flat-square)
![NIST](https://img.shields.io/badge/NIST-CSF_2.0_%7C_800--53_%7C_Zero_Trust_%7C_AI_RMF-047857?style=flat-square)
![CIS](https://img.shields.io/badge/CIS-Controls_v8.1_%7C_Hardening-B45309?style=flat-square)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK_Mapping_%26_CTI-B91C1C?style=flat-square)

---

## 🎯 Propósito y Enfoque Documental

La seguridad de la información en entornos corporativos va más allá del soporte reactivo o la protección perimetral básica: exige trazabilidad clara entre **obligación legal**, **gobierno del riesgo** y **control técnico verificable**. Este repositorio consolida en una sola referencia ordenada el marco regulatorio venezolano y los principales estándares internacionales, orientado a:

- **Cumplimiento regulatorio y respaldo probatorio:** Alinear la operación tecnológica con la legislación TIC de Venezuela, las normas técnicas de **SUSCERTE** y los criterios de validez de evidencia y auditoría digital.
- **Gobernanza, continuidad y gestión de riesgos:** Estructurar políticas, continuidad operativa, privacidad y gobierno de IA mediante sistemas de gestión **ISO/IEC** y marcos **NIST**.
- **Endurecimiento operativo y validación defensiva:** Traducir los requisitos normativos en configuraciones verificables (**CIS Controls v8.1** y líneas base de *hardening*) y validarlas frente a técnicas reales de ataque (**MITRE ATT&CK**).

---

## Cómo está Organizado este Marco (De la Ley al Control Técnico)

En lugar de agrupar documentos de forma aislada, el repositorio sigue el **orden lógico con el que se construye y audita un programa real de ciberseguridad**, avanzando desde el mandato legal hasta la validación técnica:

1. **Nivel 1 · Marco Legal y Regulación Técnica (`01-marco-legal-venezuela` y `02-suscerte-venezuela`):** Establece el sustento jurídico aplicable en Venezuela: delitos informáticos, validez de firmas y mensajes de datos, telecomunicaciones, clasificación de información y auditoría TIC.
2. **Nivel 2 · Gobernanza, Riesgo y Arquitectura (`03-estandares-iso-iec` y `04-marcos-nist`):** Traduce las obligaciones en políticas corporativas, análisis de riesgos, continuidad del negocio, privacidad, arquitectura *Zero Trust* y respuesta a incidentes.
3. **Nivel 3 · Controles Operativos y Endurecimiento (`05-controles-cis`):** Convierte los lineamientos de gobierno en configuraciones técnicas concretas sobre identidad, servidores, redes y almacenamiento en la nube.
4. **Nivel 4 · Validación frente a Amenazas Reales (`06-mitre-attck`):** Contextualiza como evaluar si los controles implementados cubren efectivamente las tácticas y técnicas empleadas en incidentes reales.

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

## Resumen Técnico por Módulo (Desplegables para cada módulo):

<details>
<summary><strong>⚖️ 01 · Marco Legal de Venezuela</strong> (<code>01-marco-legal-venezuela</code>) — Legislación TIC, telecomunicaciones y protección de datos</summary>
<br>

- **Alcance:** Reúne la base legal tecnológica venezolana: Ley Especial contra los Delitos Informáticos (**LECDI**), Ley sobre Mensajes de Datos y Firmas Electrónicas (**LMDFE**), Ley de Infogobierno (Gaceta Oficial N.° 40.274), Ley sobre Acceso e Intercambio Electrónico (Interoperabilidad), Ley Orgánica de Telecomunicaciones (**LOTEL**) y Ley Orgánica de Ciencia, Tecnología e Innovación (**LOCTI 2022**). Incorpora además [`normativa-sectorial/`](./01-marco-legal-venezuela/normativa-sectorial/) (Plan Nacional de Telecomunicaciones 2025–2031 y glosario técnico) e [`info/`](./01-marco-legal-venezuela/info/) (análisis regulatorio de protección de datos personales en Venezuela).
- **Aplicación práctica:** Delimita responsabilidades legales frente a accesos indebidos, sabotaje o fraude informático, y fundamenta la validez jurídica de registros, correos, documentos electrónicos y comunicaciones dentro de una organización.
- **Casos de consulta:** Definición de políticas internas de uso aceptable y resguardo de evidencia digital, evaluación de riesgos legales en tratamiento de datos personales o atención a incidentes con posible alcance penal o regulatorio.

</details>

<details>
<summary><strong>🔐 02 · SUSCERTE Venezuela</strong> (<code>02-suscerte-venezuela</code>) — Certificación electrónica, clasificación y auditoría TIC</summary>
<br>

- **Alcance:** Agrupa el marco técnico de la Superintendencia de Servicios de Certificación Electrónica en cinco subdirectorios: [`01-providencia-y-clasificacion/`](./02-suscerte-venezuela/01-providencia-y-clasificacion/) (Providencia 09 sobre clasificación y tratamiento de la información y Providencia 016), [`02-normas-tecnicas-pki/`](./02-suscerte-venezuela/02-normas-tecnicas-pki/) (normas para PSC, políticas de certificados, certificación cruzada, gestión de cambios e inspecciones), [`03-auditoria-tic/`](./02-suscerte-venezuela/03-auditoria-tic/) (procedimientos, modelo de informe, registro y código de ética de auditores y auditoría PKI), [`04-planificacion-y-formatos/`](./02-suscerte-venezuela/04-planificacion-y-formatos/) (PEI SUSCERTE 2026–2031 y planillas oficiales) y [`05-guias-y-concienciacion/`](./02-suscerte-venezuela/05-guias-y-concienciacion/) (identidad electrónica, control de acceso, contraseñas y prevención de robo de identidad).
- **Aplicación práctica:** Proporciona criterios oficiales locales para clasificar activos de información, estructurar informes de auditoría TIC, gestionar certificados digitales y fortalecer la higiene de seguridad de los usuarios.
- **Casos de consulta:** Clasificación de información sensible, planificación de auditorías técnicas con estructura formal, implementación de firmas electrónicas o programas internos de concienciación.

</details>

<details>
<summary><strong>📐 03 · Estándares ISO/IEC</strong> (<code>03-estandares-iso-iec</code>) — Gobierno, riesgo, privacidad, continuidad, IA y auditoría</summary>
<br>

- **Alcance:** Referencia técnica de una biblioteca privada de 10 normas internacionales —sin redistribución de textos protegidos por derechos de autor— documentada en [`03-estandares-iso-iec/README.md`](./03-estandares-iso-iec/README.md): **Seguridad y Riesgos** (ISO/IEC 27001:2022, 27002:2022, 27003:2017, 27004:2016 y 27005:2022), **Privacidad e IA** (ISO/IEC 27701:2025 y 42001:2023) y **Resiliencia, Servicios y Auditoría** (ISO 22301:2019, ISO/IEC 20000-1:2018 e ISO 19011:2026).
- **Aplicación práctica:** Aporta la metodología corporativa para pasar de controles aislados a un sistema de gestión medible, cubriendo evaluación formal de riesgos, control de cambios en TI, continuidad operativa ante interrupciones y gobierno de datos personales e IA.
- **Casos de consulta:** Diseño o auditoría de un SGSI, elaboración de Declaración de Aplicabilidad (SoA), planes de continuidad frente a *ransomware* o fallos críticos, y adopción ordenada de herramientas de IA.

</details>

<details>
<summary><strong>🧭 04 · Marcos NIST</strong> (<code>04-marcos-nist</code>) — Arquitectura de referencia y estándares federales</summary>
<br>

- **Alcance:** Seis publicaciones oficiales de dominio público que cubren el ciclo completo de seguridad: **NIST CSF 2.0** (*Govern, Identify, Protect, Detect, Respond, Recover*), **NIST SP 800-53** (Rev. 5, Release 5.2.0), **NIST SP 800-61 Rev. 3** (respuesta a incidentes, abril 2025), **NIST SP 800-63-4** (identidad digital y autenticación, julio 2025), **NIST SP 800-207** (arquitectura *Zero Trust*) y **NIST AI RMF 1.0** (gestión de riesgos en IA).
- **Aplicación práctica:** Funciona como puente técnico entre las políticas de alto nivel y la ingeniería de infraestructura, definiendo cómo autenticar usuarios, segmentar confianza en red y responder paso a paso ante un incidente de seguridad.
- **Casos de consulta:** Diagnóstico de madurez en ciberseguridad, diseño de arquitecturas *Zero Trust*, redacción de *playbooks* de respuesta a incidentes y definición de políticas modernas de autenticación.

</details>

<details>
<summary><strong>🛠️ 05 · Controles CIS</strong> (<code>05-controles-cis</code>) — Higiene cibernética priorizada y líneas base de endurecimiento</summary>
<br>

- **Alcance:** Incluye el catálogo **CIS Controls v8.1** en español (18 controles priorizados en Grupos de Implementación **IG1**, **IG2** e **IG3**) y la referencia documentada en [`05-controles-cis/README.md`](./05-controles-cis/README.md) sobre las líneas base privadas de endurecimiento (**CIS Microsoft Windows Server 2025 Benchmark v2.1.1** y **CIS Microsoft Azure Storage Services Benchmark v2.0.1**), respetando los términos de uso de CIS.
- **Aplicación práctica:** Elimina las vulnerabilidades más comunes causadas por configuraciones por defecto, privilegios excesivos o falta de registros de auditoría, priorizando primero controles de alto impacto y bajo costo operativo (**IG1**).
- **Casos de consulta:** Endurecimiento de Controladores de Dominio y Servidores Miembros mediante GPO, aseguramiento de cuentas de almacenamiento en Azure, definición de línea base de *logs* y revisión de cuentas privilegiadas.

</details>

<details>
<summary><strong>🎯 06 · MITRE ATT&CK</strong> (<code>06-mitre-attck</code>) — Metodología de mapeo y defensa informada por amenazas</summary>
<br>

- **Alcance:** Guías metodológicas orientadas al uso riguroso del marco: criterios de asignación precisa sin sesgos (*Best Practices for MITRE ATT&CK Mapping*), conversión de inteligencia de amenazas en acciones defensivas (*Turning Intelligence into Action*) y cruce aplicado entre técnicas adversarias y controles (*Framework Mapping*).
- **Aplicación práctica:** Permite evaluar si los controles y alertas configurados en la infraestructura detectan realmente comportamientos de ataque (robo de credenciales, movimiento lateral, evasión o exfiltración), evitando falsas sensaciones de seguridad.
- **Casos de consulta:** Priorización de reglas de detección y monitoreo, análisis *post-mortem* de incidentes, justificación técnica de controles ante gerencia y validación de brechas defensivas.

</details>

---

## 🔗 Matriz de Trazabilidad y Referencia Rápida (Nacional ↔ Internacional)

En la práctica operativa, las leyes establecen **qué debe protegerse**, los estándares fijan **cómo gobernarlo** y las guías técnicas detallan **cómo configurarlo**. Esta matriz sintetiza los dominios críticos que toda organización debe considerar y conecta de forma directa cada escenario con su respaldo local, internacional y defensivo:

| Escenario / Dominio Crítico | Marco Local (Venezuela) | Gobierno (ISO/IEC) | Arquitectura (NIST) | Control Técnico (CIS / Hardening) | Amenaza Atendida (MITRE ATT&CK) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Clasificación e intercambio de información** | Providencia 09 · Ley de Interoperabilidad | ISO 27002 (`A.5.12`) | CSF 2.0 (`ID.AM` · `PR.DS`) | CIS Control 3 (Data Protection) | Collection · Exfiltration |
| **Identidad, accesos y *Zero Trust*** | LMDFE · Normas PKI SUSCERTE | ISO 27002 (`A.5.15`–`A.5.18`) | SP 800-63-4 · SP 800-207 | CIS Controles 5 y 6 · Win Server 2025 | Credential Access · Privilege Escalation |
| **Privacidad y almacenamiento en nube** | Análisis Protección de Datos VE | ISO/IEC 27701:2025 | SP 800-53 (Controles PT) | CIS Control 3 · Azure Storage v2.0.1 | Discovery · Exfiltration |
| **Gobernanza y riesgo en uso de IA** | LOCTI · Ley de Infogobierno | ISO/IEC 42001:2023 · 27005:2022 | NIST AI RMF 1.0 · CSF (`GV.RM`) | CIS Controles 1, 2 y 4 | Exposición de datos y abuso de superficie |
| **Auditoría, continuidad e incidentes** | Normas 043, 045, 075 · LECDI | ISO 19011:2026 · ISO 22301:2019 | SP 800-61 Rev. 3 (`DE.CM` · `RS.MA`) | CIS Controles 8 y 17 | Mapeo CTI · Defense Evasion · Impact |

> **Ejemplo práctico de lectura:** Al endurecer las cuentas, permisos y registros de auditoría en **Windows Server 2025** siguiendo los **CIS Controles 5, 6 y 8**, una organización reduce el riesgo de robo de credenciales y escalada de privilegios (**MITRE ATT&CK**), cumple con la arquitectura de identidad y *Zero Trust* (**NIST SP 800-63-4 / 800-207**), satisface los controles `A.5.15`–`A.5.18` de **ISO/IEC 27002:2022** y genera trazabilidad verificable alineada con la **LMDFE** y las normas de auditoría de **SUSCERTE**.

---

## ⚖️ Cumplimiento Legal y Propiedad Intelectual

- **Documentación pública y abierta:** Las leyes venezolanas, providencias oficiales de SUSCERTE y publicaciones técnicas de NIST se alojan en calidad de documentos públicos o de distribución abierta oficial. **CIS Controls v8.1** se mantiene con atribución expresa al Center for Internet Security para fines educativos y no comerciales.
- **Respeto a estándares con derechos reservados:** Los textos íntegros sujetos a licencias restrictivas como las normas **ISO/IEC**, no se redistribuyen en este repositorio público; su aplicación en el área se documenta mediante índices técnicos de referencia en sus directorios correspondientes.
- **Alcance:** Este repositorio tiene fines estrictamente informativos, documentales y de referencia técnica en ciberseguridad y GRC. No sustituye asesoría jurídica formal ni auditorías oficiales de certificación.

---

*Arquitectura documental de Ciberseguridad y GRC · Actualizado diciembre 2026*
