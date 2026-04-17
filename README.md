# Fundamentos de Seguridad y Auditoría

1. # Syslog:el sistema de mensajería vital de Linux

   Es un protocolo que sirve para el envío de mensajes en una red IP y tiene el objetivo de separar el contenido del mensaje del transporte\[1\].

	  
	La estructura de los mensajes es de tres campos: 

* Cabecera  
* Texto  
* Prioridad

	La prioridad es un número de 8 bits que indica el tipo de aparato que ha generado el mensaje así como la importancia de este. Se compone de ‘Facility’ y ‘Severity’. \[2\]

‘Facility’ es un código numérico del 0 al 23 e indica la categoría o el origen del programa que está enviando el log . Ej: Código 0=Mensajes del kernel.

 ‘Severity’ es es un código numérico del 0 al 7 e indica la urgencia del mensaje siendo 0 el más urgente

La fórmula de la prioridad es *Prioridad \= Facility \* 8 \+ Severity* 

Respecto al archivo */var/log/auth.log* y que los permisos de lectura estén disponibles para usuarios no privilegiados, esto puede permitir que se acceda a información crítica que sirva para conseguir privilegios y tome el control del sistema como nombres de usuario, contraseñas y topología de la red.

Con la información que nos da Syslog como Facility y registra en /var/log/auth.log podemos sacar que si es un intento local o remoto.

La información que diferencia uno de otro el identificador del proceso (PID), la dirección IP, la terminal de acceso y el tipo de puerto y el protocolo

2. # Log Management: Gestión centralizada de registros

   El **Log Management** (Gestión de Registros) es el proceso sistemático alrededor de los mensajes de registro (logs) de:  
     
1. Recolección  
2. Normalización  
3. Almacenamiento y retención  
4. Análisis y corrección  
5. Virtualización y reporte

	  
Por lo tanto, trasladar la custodia de los registros a un servidor de logs centralizado y externo es una buena práctica técnica, un blindaje legal y operativo. 

Algunos casos en los que es de utilidad son:

* En caso de un ataque y el acceso a /var/log/auth.log  el log del ataque queda guardado en el servidor para ser investigado después.  
*  Permite que sea más fácil controlar el acceso al estar centralizado en un solo servidor y sea más fácil de detectar ataques coordinados.  
* Permite separar al administrador del sistema del auditor de seguridad creando más barreras de seguridad.  
  \[1\] Wikipedia, “Syslog,” *Wikipedia, La enciclopedia libre*, 10 de febrero de 2024\. \[En línea\]. Disponible en: [https://es.wikipedia.org/wiki/Syslog](https://es.wikipedia.org/wiki/Syslog). \[Accedido: 17-abr-2024\].   
  \[2\] R. Gerhards, “The Syslog Protocol,” RFC Editor, RFC 5424, mar. 2009\. \[En línea\]. Disponible en: [https://www.rfc-editor.org/rfc/rfc5424](https://www.rfc-editor.org/rfc/rfc5424). \[Accedido: 17-abr-2024\]. 

