# Análisis Técnico-Operativo · RFP Médicos Sin Fronteras (MSF México)

- **Cliente:** Médicos Sin Fronteras México (MSF México)
- **Documento fuente:** `Requerimientos_Proveedor_Call_Center_MSF_Mexico.pdf` (recibido 2026-12-01 · correo de Luis Cortina)
- **Coordinación interna:** Alejandro Valente Ortega (`aortegac@telat-group.com`) · Dirección de Operaciones (Mauricio Cruz) · Tecnología (Ricardo García) · Calidad (César Madín)
- **Hitos obligatorios:**
  - **Revisión interna:** Lunes 7 de diciembre de 2026
  - **Entrega de propuesta técnica y económica:** Martes 8 de diciembre de 2026

---

## 1. Alcance de Campañas y Servicios (10 frentes)

| Servicio | Modalidad | Objetivo operativo |
|---|---|---|
| Captación y conversión | Outbound | Convertir prospectos y donantes únicos en socios recurrentes |
| Upgrade | Outbound | Proponer incremento voluntario de aportación mensual a socios activos |
| Recuperación de pagos | Outbound | Contactar socios con aportaciones canceladas/rechazadas para actualizar medio de pago |
| Reintegros | Outbound | Contactar socios con aportaciones reintegradas para retención |
| Retención y prevención de bajas | Outbound + Inbound | Atender solicitudes de cancelación (teléfono y WhatsApp) y retener |
| Reactivación | Outbound | Contactar exsocios para reincorporación |
| Bienvenida y confirmación de datos | Outbound | Bienvenida F2F (in situ) y digital; validar datos de contacto, pago y facturación |
| Actualización de datos | Outbound | Validar datos previo a envío de correspondencia |
| Encuestas y control de calidad | Outbound + Inbound | Encuestas de satisfacción y control de calidad de gestiones |
| Atención inbound | Inbound | Atención a socios por teléfono y WhatsApp |

---

## 2. Modelo Operativo y Dimensionamiento

- **Horario de servicio:** Lunes a viernes `09:00–18:00` y sábados `09:00–13:00` (100% cobertura en descansos y vacaciones).
- **Estructura base:**
  - **3 agentes fijos de tiempo completo** (dedicación 100%, sin rotación) para campañas recurrentes + inbound teléfono/WhatsApp.
  - **2 a 3 agentes de apoyo estacional** activables según demanda (captación, upgrade, reactivación, actualización).
  - **1 supervisor de campañas**, **personal de monitoreo y calidad**, y **agentes de respaldo (backups)** capacitados.
- **Capacitación:** MSF imparte capacitación inicial 360° + refuerzos trimestrales + entrega guiones, objeciones y bases.
- **Comunicación directa:** Exigen canal directo y fluido con los agentes asignados.

---

## 3. Tecnología, Integración y Seguridad (Puntos Críticos)

| Requerimiento MSF | Detalle técnico | Evaluación / Brecha Telat |
|---|---|---|
| **CRM y WhatsApp** | Experiencia y operación en **CiviCRM** y **WhatsApp (Zenvia)** | Validar curva de capacitación en CiviCRM y confirmar si licencias/instancia Zenvia las provee MSF o Telat |
| **Telefonía y Discador** | Marcación manual, progresiva y predictiva; IVR inbound; reglas de reintento y callback | Cubierto con infraestructura actual (N2A / plataforma Telat); definir si se usa número actual de MSF y factibilidad de máscara Caller ID MSF |
| **Integración API (Bienvenida in situ)** | Integración del sistema de marcado con **CiviCRM** vía APIs | **Riesgo medio:** requiere validar documentación API de CiviCRM y alcance de desarrollo/webhook antes del 07-dic |
| **Grabación y Reportes** | Grabaciones filtrables (campaña, agente, teléfono, fecha, ID); exportación CSV/XLSX; diccionario de campos; acceso en tiempo real | Cubierto; definir retención y política de entrega/borrado al cierre |
| **Seguridad y PCI DSS** | Datos personales y financieros de donantes; **"preferiblemente contar con Certificación de PCI"** | **Brecha crítica a declarar con transparencia:** si Telat no captura/procesa PAN directamente (todo queda en CiviCRM o liga tokenizada de MSF), documentar alcance SAQ/controles sin almacenar datos de tarjeta en telefonía/grabaciones (pausa de grabación en datos sensibles) |

---

## 4. Criterios de Evaluación (Ponderación Sugerida)

1. Experiencia en fundraising y campañas similares — **15%**
2. Calidad operativa y gestión del equipo — **15%**
3. Tecnología, reportes e integración — **15%**
4. Calidad de llamadas y experiencia del socio — **15%**
5. Resultados, flexibilidad y escalabilidad — **15%**
6. Seguridad y protección de datos — **15%**
7. Costo total y transparencia comercial — **10%**

---

## 5. Preguntas / Definiciones para Revisión Interna (Previo al 07-dic)

1. **Modelo de cobro:** ¿Cotizaremos tarifa fija mensual por posición dedicada (3 fijos + tarifa por hora/posición estacional) + bolsa de minutos/telefonía, o tarifa *all-in*?
2. **Zenvia y CiviCRM:** Confirmar con MSF si las licencias de CiviCRM y Zenvia las aporta el cliente.
3. **PCI DSS:** Confirmar que no se capturan datos de tarjeta en voz/grabación (o pausa automática) y qué controles documentados entregará TI/Seguridad.
4. **Sede operativa:** Declarar cobertura en CDMX (Insurgentes Sur y calle Monterrey #149 en Col. Roma) / Cd. Juárez / El Paso según aplique.
