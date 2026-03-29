Durante la fase de validación en Cisco Packet Tracer, se realizó la configuración de una red IoT compuesta por sensores ambientales, un router inalámbrico, un servidor IoT y un Home Gateway. Los dispositivos fueron correctamente configurados a nivel de red, incluyendo conectividad WiFi, asignación de direcciones IP mediante DHCP y activación de servicios en el servidor.

Sin embargo, se presentaron dificultades al momento de establecer la conexión entre los sensores IoT y el servidor. Específicamente, al configurar los sensores para conectarse al IoT Server (Remote Server), estos permanecían en estado “connecting” sin completar el registro exitosamente.

Se verificaron múltiples aspectos técnicos:
	•	Configuración correcta de SSID y credenciales WiFi
	•	Asignación de direcciones IP válidas
	•	Activación del servicio IoT en el servidor
	•	Creación de usuarios para autenticación
	•	Conectividad entre dispositivos dentro de la red

A pesar de estas verificaciones, la conexión no se logró establecer correctamente. Este comportamiento es consistente con limitaciones conocidas del entorno de simulación de Packet Tracer, especialmente en escenarios que involucran integración completa con servidores IoT remotos.

Como alternativa, se intentó el uso de un Home Gateway como intermediario para la gestión de dispositivos IoT. No obstante, también se presentaron restricciones en la asociación de los sensores, lo que impidió completar la validación funcional esperada.