# 2.1 Proceso de Troubleshooting

Enfoque **lógico y sistemático** para identificar y resolver problemas en computadoras y componentes. Los problemas surgen en el mantenimiento preventivo o por reportes del cliente. Se resuelven preguntando bien, probando el hardware relevante y analizando datos clave.

- **Antes de empezar, proteger los datos.** Cambiar un disco o reinstalar el SO puede causar pérdida de datos, y eso puede generar responsabilidad legal para vos o tu empresa.
- Es una **guía flexible**: con la experiencia se adaptan o agilizan los pasos.
- Basado en el objetivo 1.3 del examen **CCST IT Support (100-140)**, que lo llama *problem solving*.

## Escenario de ejemplo
Sos soporte IT en una escuela. La notebook de una profesora no se conecta al Wi-Fi, pero su celular y la PC del aula funcionan bien.

## Los 8 pasos

| # | Paso | Qué hacer | En el ejemplo |
|---|------|-----------|---------------|
| 1 | **Definir el problema** | Aclarar síntomas (qué pasa, hay error, detecta la red) y alcance (uno o varios equipos, un lugar específico) | Solo la notebook no conecta; otros equipos sí |
| 2 | **Recopilar información** | Cuándo empezó y si antes funcionaba; qué cambió (updates, programas, configuración); qué pasa al conectar y qué error muestra | Ayer andaba, hoy instaló un navegador, error *"Cannot connect to this network"* |
| 3 | **Identificar la causa probable** | Listar causas de la más simple/obvia a la más compleja; investigar si hace falta (logs, journal, internet); probar teorías de a una, empezando por la más rápida y fácil; descartar | No es el router. Posible conflicto de driver o mala configuración de red |
| 4 | **Planificar la solución** | Definir acciones exactas y un plan B | Revisar y actualizar el driver Wi-Fi; si persiste, resetear la red |
| 5 | **Implementar** | Seguir el plan, verificar cada paso y hacer **un cambio a la vez** | Actualizar driver, probar; si falla, resetear la red |
| 6 | **Observar resultados** | Verificar que se resolvió y que quedó estable | Tras actualizar el driver, conecta y navega sin problemas |
| 7 | **Si no se resolvió, repetir** | Volver al paso 1, redefinir y buscar detalles pasados por alto o causas menos obvias | Revisar firewall o probar hardware |
| 8 | **Documentar** | Problema original, pasos realizados y solución final | Ver abajo |

**Ejemplo de documentación**
- **Problema:** la notebook de la profesora no conectaba al Wi-Fi.
- **Acciones:** actualización del driver Wi-Fi y reseteo de la configuración de red.
- **Solución:** reconectó correctamente tras actualizar el driver.

## Trato con el cliente
- Hacer preguntas directas.
- No usar jerga técnica.
- No subestimarlo, insultarlo ni culparlo del problema.

## Preguntas de repaso

| Pregunta | Respuesta |
|----------|-----------|
| ¿Por qué definir el problema antes de resolver? | Para no perder tiempo atacando el problema equivocado |
| ¿Por qué hacer preguntas detalladas? | Acotan las causas y evitan suposiciones erróneas |
| ¿Por qué enfocarse en la causa más probable? | Ahorra tiempo y reduce el riesgo de crear problemas nuevos |
| ¿Por qué planificar antes de cambiar algo? | Da orden y asegura un abordaje metódico |
| ¿Por qué cambiar de a una cosa? | Permite saber qué lo solucionó y entender la causa raíz |
| ¿Por qué probar a fondo después? | Confirma la solución y que no haya problemas nuevos |
| ¿Por qué es importante la persistencia? | Hay problemas complejos; evita rendirse antes de resolverlos |
| ¿Cómo ahorra tiempo documentar? | Sirve de referencia para casos similares y para otros técnicos |