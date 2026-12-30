# BANBAS Automation · n8n

**Customer inquiry triage and human review** | Proyecto personal de aprendizaje

## Qué hace
Este flujo de n8n recibe cuatro consultas ficticias, las clasifica mediante reglas JavaScript y prepara un borrador de respuesta. Todas quedan pendientes de revisión humana. No envía mensajes, no usa datos reales y no requiere credenciales ni APIs de pago.

## Flujo
1. **Iniciar prueba**: disparador manual.
2. **Consultas ficticias**: genera cuatro ejemplos (reserva, horario, cancelación y factura).
3. **Clasificar y preparar borrador**: aplica reglas de texto y crea respuestas prudentes, sin confirmar reservas.
4. **Resumen para revisión**: cuenta las consultas, pendientes y envíos.

## Cómo probarlo
Importa [workflow.json](workflow.json) en n8n e inicia una ejecución manual. El resultado comprobado el 29/12/2026 fue: 4 consultas procesadas, 4 pendientes de revisión y 0 enviadas.

## Tecnologías y aprendizaje
n8n, JavaScript, JSON, diseño de workflows, pruebas y control humano. Prototipo de aprendizaje realizado con asistencia de IA; la clasificación actual es por reglas, no por un modelo de IA. Próximo paso: manejo de entradas reales y validación de errores antes de cualquier envío.

## English summary
A working n8n learning project that classifies four synthetic customer inquiries using JavaScript rules, drafts responses and produces a human-review summary. Tested successfully: 4 processed, 4 awaiting review and 0 sent. Import the JSON in n8n and run manually. No credentials, real customer data or external APIs are required.

**Mohamed Baslam** · Formación en Python, IA y automatización.
