# Plan de Respuesta a Incidente: Ransomware (NIST) — Caso TechCo

Este repositorio contiene un **Plan de Respuesta a Incidente (IRP)** para un ataque de **ransomware**, desarrollado siguiendo el **marco de ciberseguridad NIST** y aplicado a un caso de estudio ficticio: **TechCo** (empresa de servicios en la nube con datos sensibles de clientes).

📄 **Documento principal:** `planRespuestaIncidenteRansomwareBasadoNIST.pdf`
---

## 🎯 Objetivo
Diseñar un plan formal para que TechCo pueda:
- **Prepararse** ante incidentes similares
- **Detectar** ransomware en fases tempranas
- **Responder** de forma ordenada (roles, pasos, comunicación)
- **Recuperarse** minimizando impacto y tiempo de caída
- Mejorar continuamente tras el incidente (*lessons learned*)

---

## 🔍 Caso de estudio (resumen)
TechCo sufre un ataque de ransomware originado por **phishing** (adjunto malicioso disfrazado de factura).
El malware se propaga por falta de segmentación y termina cifrando:
- Servidor de archivos
- Base de datos de clientes (PII / financiera)
- Backups internos (en la misma red comprometida)

Impacto:
- Exigencia de rescate: **50 BTC** con plazo de **72 horas**
- No existía monitorización/alerta temprana → detección tardía
- Restauración fallida porque los backups también quedaron cifrados

---

## 🧩 Alcance del plan (NIST)
El PDF desarrolla las áreas del marco NIST aplicadas al caso:

### 1) Identificación
- Activos críticos afectados y dependencias
- Superficie de ataque y vulnerabilidades que facilitaron el incidente
- Priorización de riesgos

### 2) Protección
- Controles preventivos recomendados (políticas, hardening, segmentación, backups)
- Medidas para limitar movimiento lateral y propagación

### 3) Detección
- Métodos y herramientas para detección temprana
- Propuesta de alertas, monitorización y señales de compromiso (IOCs)

### 4) Respuesta
- Plan paso a paso (contención, erradicación, análisis, preservación de evidencias)
- Roles y responsabilidades (RACI / equipo de respuesta)
- Comunicación interna/externa (dirección, legal, clientes, proveedores)

### 5) Recuperación
- Estrategia de restauración segura
- Continuidad de negocio (BCP) durante y después del incidente
- Validación y retorno a operación

### 6) Mejora continua
- Evaluación post-incidente (métricas, revisión, lecciones aprendidas)
- Mecanismo para actualizar el plan, playbooks y controles

---

## ✅ Qué demuestra este proyecto
- Mentalidad operativa de **respuesta a incidentes**
- Priorización por impacto y criticidad
- Enfoque en **contención + evidencias + comunicación**
- Aplicación práctica de un marco reconocido (NIST)
- Recomendaciones defensivas accionables (segmentación, backups, monitorización)

---

## 📌 Cómo usar este repo
1. Abre el PDF `planRespuestaIncidenteRansomwareBasadoNIST.pdf`
2. Revisa la estructura por fases (NIST)
3. Usa el documento como base para crear un **playbook** reutilizable en un entorno real

---
