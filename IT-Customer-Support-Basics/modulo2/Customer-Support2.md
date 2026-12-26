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

# 2.2 Soporte por Acceso Remoto

## Qué es y para qué sirve
El software de acceso remoto permite al soporte IT **conectarse por internet** al equipo del usuario (computadora, tablet), controlarlo, diagnosticar y hacer tareas como si estuviera presente. Resuelve problemas rápido y sin viajar (ej.: un usuario a cientos de km que no puede abrir un archivo crítico).

## Funciones principales
| Función | Para qué |
|---------|----------|
| Compartir pantalla | Ver la pantalla del usuario en tiempo real |
| Transferencia de archivos | Mover archivos entre equipos |
| Chat | Comunicarse mientras se resuelve |
| Seguridad | Cifrado y permisos de usuario para conexiones seguras |

## Etapas de una sesión
El objetivo es que sea segura, eficiente y con comunicación clara.
1. Instalación y configuración
2. Establecer la conexión
3. Realizar la tarea
4. Cerrar la sesión

## Preparación previa
**1. Entender el problema** (definirlo y juntar detalles):
- "¿Qué problema tiene?"
- "¿Cuándo empezó?"
- "¿Instaló hardware o software recientemente?"
- "¿Qué pasos ya probó?"

**2. Verificar compatibilidad** del software con tu equipo y el del usuario.

**3. Explicar qué va a pasar:**
- "Va a ver que muevo el mouse y escribo."
- "Quizás reinicie la computadora, pero le aviso antes."
- "Voy a ir contando lo que hago."
- "Pregunte cuando quiera."

## Herramientas
- Microsoft Remote Desktop
- Windows Remote Assistance
- Cisco Webex: pantalla y archivos compartidos, chat y cifrado de todo el tráfico
- Remote Desktop (macOS)
- TeamViewer
- VNC
- pcAnywhere: figura en los temas del examen CCST, pero Symantec anunció su fin de vida en 2014

### VNC (Virtual Network Computing)
- Era de código abierto. Sus desarrolladores originales formaron **RealVNC** y reclamaron el nombre VNC y su protocolo, **RFB (Remote Frame Buffer)**.
- Comparte escritorio y controla la pantalla de otro equipo.
- Multiplataforma, con versiones gratuitas. RealVNC Viewer tiene una prueba de 14 días con acceso a 3 equipos.
- Útil para usuarios que saben configurar redes.
- Para aprender: buscar "How to use VNC Viewer". Código original en GitHub (`vnc-4_1_3-winsrc` o `vnc-4_1_3-unixsrc`), ya sin mantenimiento.

## Práctica propuesta
Elegir una herramienta, investigar instalación, funciones, usos y requisitos, y opcionalmente probar una sesión con otro equipo.

| Reflexión | Respuesta modelo |
|-----------|------------------|
| ¿Qué dificultades tuviste y cómo las resolviste? | El firewall bloqueaba la conexión; consulté la guía de la herramienta y ajusté los permisos |
| ¿Para qué caso la recomendarías y por qué? | Webex para soporte colaborativo o capacitación: videollamada y pantalla compartida para guiar en tiempo real |
| ¿Qué consideraciones de seguridad tiene? | VNC requiere contraseñas fuertes y cifrado, que hubo que activar manualmente |
| ¿Qué le aconsejarías a un principiante? | Empezar con TeamViewer (fácil, con muchos tutoriales) y probar en un entorno controlado antes de usarlo en tareas críticas |