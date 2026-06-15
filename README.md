# 🏥 OneClickTest - Compensar Medicina Prepagada

Repositorio de **Aseguramiento de Calidad (QA)** para el portal **Compensar Medicina Prepagada**, gestionado por el agente `✨OneClickTest` de **SoftwareOne**.

---

## 📖 Descripción

Este repositorio contiene todos los artefactos de QA para el portal web y la zona transaccional de **Medicina Prepagada Compensar**, incluyendo casos de prueba, datos de prueba, scripts de automatización, reportes de ejecución y evidencias.

---

## 🛠️ Tecnologías del Aplicativo

| Componente | Tecnología |
|---|---|
| Portal Web | Drupal |
| Zona Transaccional | Angular |

---

## 🔗 Entornos

| Entorno | URL |
|---|---|
| Testing | https://medicinaprepagada.tstaz.compensar.co/ |

---

## 📁 Estructura del Repositorio

```
OneClickTestCompensar/
├── .github/
│   ├── copilot-instructions.md     # Instrucciones del agente Copilot
│   └── azure-devops-config.md      # Configuración Azure DevOps
├── Portal_Web/                     # Artefactos QA del Portal Web (Drupal)
├── Zona_Transaccional/             # Artefactos QA de la Zona Transaccional (Angular)
├── casos_de_prueba/                # Casos de prueba organizados por HU
├── informes/                       # Reportes de ejecución de pruebas
├── reportes/                       # Reportes de calidad y seguridad
├── scripts/                        # Scripts de automatización y utilidades
└── ✨OneClickTest.ps1              # Script principal del agente QA
```

---

## 🗺️ Cobertura de Pruebas - Portal Web (28 páginas)

| # | Módulo | Ruta |
|---|---|---|
| 1 | Home | `/` |
| 2 | Plan Individual | `/plan-individual` |
| 3 | Plan Familiar | `/plan-familiar` |
| 4 | Plan Empresarial | `/plan-empresarial` |
| 5 | Autorización de Medicamentos | `/autorizacion-medicamentos` |
| 6 | Reembolso de Medicamentos | `/reembolso-medicamentos` |
| 7 | Laboratorio Clínico | `/laboratorio-clinico` |
| 8 | Odontología | `/odontologia` |
| 9 | Tips de Salud Oral | `/odontologia/tips-de-salud-oral` |
| 10 | Red de Atención | `/red-de-atencion-medica` |
| 11 | Canales de Atención | `/canales-de-atencion` |
| 12 | Turno Virtual | `/turno-virtual` |
| 13 | Centros Médicos | `/centros-medicos` |
| 14 | Directorio Médico | `/directorio-medico` |
| 15 | Canales de Pago | `/pagos` |
| 16 | Cotiza tu Plan | `/cotiza-tu-plan` |
| 17 | Seguros | `/seguros` |
| 18 | Plan de Referidos | `/referidos` |
| 19 | Nosotros | `/nosotros` |
| 20 | Derechos y Deberes | `/derechos-y-deberes` |
| 21 | Notificaciones Judiciales | `/notificaciones-judiciales` |
| 22 | Proveedores | `/proveedores` |
| 23 | Contacto | `/contacto` |
| 24 | Déjanos tus Datos | `/dejanos-tus-datos` |
| 25 | Agradecimiento | `/agradecimiento` |
| 26 | Resultados de Búsqueda | `/buscar?keys=NNN` |
| 27 | Radicar PQRS | `/pqrs` |
| 28 | Consultar PQRS | `/pqrs?controls=tab&active=1` |

---

## ⚙️ Gestión del Proyecto

- **Organización Azure DevOps:** CompensarSaludALM
- **Proyecto Azure DevOps:** Medicina_Prepagada

---

## 🤖 Agente QA

Este repositorio es gestionado por el agente **✨OneClickTest** de SoftwareOne, especializado en:

- ✅ Diseño y ejecución de casos de prueba
- ✅ Pruebas funcionales y no funcionales
- ✅ Pruebas de seguridad y rendimiento
- ✅ Automatización de pruebas web
- ✅ Generación de reportes de calidad
- ✅ Integración con Azure DevOps

---

*Generado por ✨OneClickTest | SoftwareOne QA Engineering*
