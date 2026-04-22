---
type: goal
title: "SaaS WMS"
status: validating
area: projects
priority: 1
created: 2026-04-22
updated: 2026-04-22
tags: [proyecto, saas, wms, logistica, crossborder, 3pl]
related: [SaaS Brokerage, GHL Setups]
---

# SaaS WMS — Cross-Border Freight Brokerage

WMS especializado para empresas de brokerage con operaciones 3PL en la frontera México-EE.UU.

---

## Nicho específico

Empresas tipo **RL Jones** o **Logiade**: manejan 3PL, manufactura, agentes aduanales en ambos lados de la frontera, transportistas y documentación de cruce. No es un WMS genérico — es para este tipo de operación binacional con sus procesos específicos de aduana.

> [!key-insight] Convergencia de ideas
> Este producto absorbe [[SaaS Brokerage]]. Una empresa de este tipo necesita WMS + Brokerage en el mismo sistema. No son dos productos — son uno.

---

## Ventaja competitiva personal

- Experiencia directa trabajando con este tipo de empresa
- Conocimiento profundo de los procesos reales, no teóricos
- **Nota:** Contrato de confidencialidad con Xristy — el código y los datos son de ellos. Lo que es tuyo: el criterio, el dominio, el conocimiento del proceso.

---

## El dolor que resuelve — MVP

**El proceso más manual, lento y propenso a error hoy:**

Recepción de mercancía en 3PL (receiving):
1. El usuario recibe una factura en PDF
2. Abre físicamente la caja
3. Inspecciona manualmente que la mercancía concuerde con la factura
4. Todo a ojo, sin sistema, sin validación automática

Consecuencias: error humano, lentitud, sin trazabilidad, y en contexto aduanal — discrepancias que pueden costar caro en cruces.

**El MVP resuelve esto:**
- Leer el PDF de la factura automáticamente (OCR / parsing)
- Guiar al usuario en la inspección ítem por ítem desde el sistema
- Marcar discrepancias en tiempo real
- Generar registro digital de cada recepción con foto y firma

---

## Próximos pasos para validar

- [ ] Hablar con 1-2 personas en operaciones de una empresa similar (no Xristy) — confirmar que el problema de receiving es universal en el nicho
- [ ] Identificar competidores que ya atienden este nicho: ¿alguno maneja bien aduana MX-USA?
- [ ] Definir el stack tecnológico para el OCR de facturas
- [ ] Armar un mockup del flujo de receiving para mostrarlo y obtener feedback
- [ ] Establecer precio de referencia: ¿cuánto paga hoy una empresa así por software?

---

## Riesgos

- Confidencialidad: no usar nada de Xristy — ni código, ni datos, ni documentos internos
- Nicho pequeño en número de empresas (aunque disposición a pagar puede ser alta)
- Requiere integración eventual con sistemas aduanales (VUCEM, AES, etc.) — complejidad real

---

## Conexiones

- [[Proyectos]] — vista general
- [[North Star]] — el proyecto que da independencia económica
- [[Carrera]] — la experiencia actual es el activo
- [[SaaS Brokerage]] — absorbido en este producto
