# Análisis Técnico-Operativo · RFP Aplazo (Customer Support Operations Outsourcing)

- **Cliente:** Aplazo (BNPL · México, 15,000+ comercios, +4M clientes)
- **Documentos fuente:**
  - `Aplazo_RFP_Customer_Support_Operations_Outsourcing.pdf` (25-nov-2026)
  - `Telat_Group_Questions_Aplazo.pdf` (27-nov-2026 · 28 preguntas preparadas por Alejandro Valente Ortega, **pendientes de envío** para el 04-dic)
- **Puntos de contacto Aplazo:** Mariano Piña (`pina@aplazo.mx`), Maria Autrique (`maria.autrique@aplazo.mx`), Rossana Escalante (`ross@aplazo.mx`)
- **Equipo Telat:** Ricardo García, Mauricio Cruz, Luis Cortina, Alejandro Valente Ortega

---

## 1. Cronograma y Ventana Crítica (Diciembre 2026 – Enero 2027)

| Hito | Fecha en RFP | Nota / Acción |
|---|---|---|
| NDA firmado + liberación de RFP | 03-dic-2026 | RFP ya liberado tras NDA; único anexo de volumen actual es la tabla % de pág. 3. Pedir intervalos 30 min, AHT y scorecards en Q&A (A2, C1, C2) |
| **Intent to Bid + Preguntas escritas** | **04-dic-2026** | **28 preguntas preparadas (aún sin enviar)** por Alejandro Valente (`Telat_Group_Questions_Aplazo.pdf`) |
| **Formal Brief Session** | **07-dic-2026** | Sesión de aclaraciones con Aplazo |
| **Entrega de Propuesta Final** | **15-dic-2026** | **PDF máximo 10 páginas** (narrativa central + apéndices si A1 es aceptada) |
| Shortlist (2 proveedores) | 22-dic-2026 | — |
| Demos, Site Visit CDMX y Referencias | 07-ene-2027 | Visita en CDMX (Insurgentes Sur 263 / Calle Monterrey 149, Col. Roma) |
| BAFO | 14-ene-2027 | — |
| Adjudicación y contrato | 21-ene-2027 | — |
| **Pilot Kickoff** | **28-ene-2027** | Propuesta Telat: 35% inicial (~14,000 conv/mes · ~17 agentes dedicados) |

---

## 2. Alcance Operativo y Volúmenes

- **Operación actual:** 95% BPO actual / 5% in-house. Buscan **segundo BPO en CDMX** para elevar calidad y diversificar riesgo.
- **Volumen:** ~40,000 conversaciones humanas/mes (480,000 proyectadas para 2027; ~10,000 semanales).
- **Horario:** 365 días, **08:00 a 22:00** (distribución: L-V ~14.5%–15.8%/día; Sáb 13.7%; Dom 11.3%; picos en 12:00–17:00 con 37.0%).
- **Canales actuales:** 85% WhatsApp · 5% In-app chat · 10% Web Forms · 0% Email · 0% Voz (RFP menciona omnicanalidad futura con Voz/Email).
- **Procesos en alcance (Tier 1 Consumidor + Comercio):**
  1. Reembolsos y cancelaciones — **34%**
  2. Pagos (cuotas/OXXO/SPEI) — **25%**
  3. Educación de usuario — **13%**
  4. Checkout — **9%**
  5. Registro / Alta (Signup) — **8%**
  6. Cuenta — **7%**
  7. Crédito (consultas de línea/estado) — **4%**
- **Fuera de alcance (salvo opción):** Decisiones/excepciones de crédito, cobranza formal/recuperación, investigación de fraude más allá de triaje N1, gestión escalable de comercios y Tier 2.

---

## 3. Pain Points del BPO Actual (Oportunidad de Diferenciación Telat)

1. Cumplimiento de horas productivas (*Productive hours fulfillment*)
2. Adherencia a procesos (*Process adherence*)
3. Escalaciones incompletas (*Incomplete escalations*)
4. Baja cobertura de QA (*Low QA coverage*)
5. Bajo FCR (*Low first contact resolution*)

**Palanca Telat:** Telat AI Quality Engine (auditoría 100% de interacciones digitales), checklist obligatorio pre-escalación en Kustomer, y disciplina WFM (El Panóptico / Smart Time Blocks).

---

## 4. Stack Tecnológico, Seguridad y Brechas

| Eje | Requerimiento Aplazo | Postura / Riesgo Telat |
|---|---|---|
| **CRM y Conocimiento** | **Kustomer** (CRM + time tracking + AI), **Confluence**, Backoffice interno | Confirmar en Q&A (D1) que Aplazo provee y fondea licencias y acceso SSO/VPN |
| **QA y Text Analytics** | Auditoría 100% de interacciones | Proponer ingestión de transcripciones de Kustomer a TELAT AI Quality Engine o uso de Kustomer AI QA (D2) |
| **Sede CDMX (Mandatorio)** | Operación en CDMX, cuarto limpio, sin celulares, puerta abierta para site visit | Cubierto con **2 sedes en CDMX** (Insurgentes Sur 263 y Calle Monterrey 149, Col. Roma Norte) certificadas ISO 27001 / ISO 22301 |
| **Certificaciones** | ISO 27001, SOC 2, PCI DSS, COPC o equivalente | Telat aporta **ISO 27001, ISO 22301, ISO 18295-1 y ISO 9001**. Aclarar política **Zero-Payment-Data** para quedar fuera de alcance PCI DSS (D6, D11) |
| **Regulatorio México** | IMSS, REPSE, PTU, LFPDPPP, CONDUSEF (quejas), REDECO (si aplica) | Cumplimiento laboral y LFPDPPP cubierto; validar flujos obligatorios de CONDUSEF (D5) |
| **Modelo Comercial (MXN sin IVA)** | Hora agente productiva, por contacto resuelto, tiers de volumen, overtime/picos, comp. variable por KPI | Telat propone iniciar piloto por **Hora Agente Productiva** (con tiers) y migrar a *per-solved-contact* post-estabilización, con esquema simétrico ±3%–5% (E1–E3) |
