# Respuestas — Laboratorio de Observabilidad

## 1. ¿Por qué necesitamos Loki además de Prometheus si ya tenemos `/metrics`?
Prometheus y Loki resuelven problemas distintos. Prometheus está diseñado para recolectar y almacenar métricas numéricas en el tiempo (como porcentaje de CPU, memoria usada, número de requests). El endpoint /metrics expone exactamente eso: números.
Loki, en cambio, almacena logs: líneas de texto que describen eventos específicos como errores, advertencias o transacciones. Los logs no son números, son mensajes como "ERROR: conexión rechazada" o "Pedido #1042 procesado". Prometheus no puede almacenar ni consultar este tipo de información.

## 2. ¿Qué ventaja aporta que las fuentes de datos estén aprovisionadas como código?
Cuando las fuentes de datos se configuran a mano en la interfaz de Grafana, esa configuración se pierde si el contenedor se destruye o si otro compañero levanta el proyecto en su máquina. Tendría que repetirse el proceso manual cada vez.
Al definirlas como código en archivos dentro de grafana/provisioning/, la configuración es reproducible, versionable y automática: cualquier persona que clone el repositorio y ejecute docker compose up obtiene exactamente el mismo entorno configurado, sin intervención manual. Esto es el principio fundamental de Infraestructura como Código (IaC).
## 3. ¿Por qué CPU contenedor y CPU host pueden mostrar valores distintos? ¿Cuál usarías para alertar?
El panel "CPU del host" muestra el uso total de CPU de toda la máquina, sumando todos los procesos: el sistema operativo, Docker, todos los contenedores juntos, y cualquier otro programa corriendo. Si el host tiene 8 núcleos y otros procesos consumen recursos, ese porcentaje puede ser alto o bajo independientemente de lo que haga tu aplicación.
El panel "CPU del contenedor backend" muestra únicamente el consumo del proceso específico lab-backend, aislado del resto.
Para alertar sobre una aplicación concreta se usaría el panel del contenedor, porque refleja directamente el comportamiento de esa app. El panel del host es útil para detectar problemas generales de infraestructura, no de una aplicación en particular.

## 4. ¿Diferencia entre evaluation interval y pending period?
El evaluation interval (intervalo de evaluación) define cada cuánto tiempo Grafana ejecuta la consulta y comprueba si la condición se cumple. Con un intervalo de 10s, Grafana revisa la métrica cada 10 segundos.
El pending period (período de espera) define cuánto tiempo consecutivo debe cumplirse la condición antes de que la alarma pase a estado Firing. Con 30s, si la CPU supera el 50% durante apenas 5 segundos y luego baja, la alarma no se dispara; recién se dispara si se mantiene por encima del umbral durante 30 segundos seguidos.
La combinación de ambos evita falsas alarmas por picos momentáneos que no representan un problema real.
## Instrucciones para validar el trabajo

1. Clonar el repositorio: `git clone <URL>`
2. Ejecutar: `docker compose up -d --build`
3. Verificar servicios: `docker compose ps`
4. Abrir Grafana en http://localhost:3000 (admin/admin)
5. Ir a Dashboards 
6. Ir a Alerting → Alert rules → verificar regla "CPU backend > 50%"
7. Generar carga en http://localhost:8080 y confirmar alarma Firing