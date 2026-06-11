
== Xchanger ==

1.	En el directorio donde se encuentren los archivos aquí descargados, con Docker en marcha, ejecutar en la  terminal de nuestra elección:
docker compose up -d
3.	En el navegador de nuestra elección, abrir:
http://localhost:32880
4.  Ejecutar el nodo inject dentro del "Flow 01"
5.	Accedemos en el navegador de nuestra elección al index.html que acompaña éste repositorio.
   Aquí podemos acceder a la herramienta en si de cambio de divisas.

   Podemos elegir varias variables:

   1.La primera casilla nos permite elegir la cantidad a convertir, es decir, cuánto vale en "Moneda Destino" la cantidad en "Moneda Origen".
   2.La segunda casilla nos permite elegir la "Moneda de Origen".
   3.La tercera casilla nos permite elegir la "Mmoneda de Destino".
   4.La cuarta casilla nos permite elegir la fecha de la que queremos hacer la consulta. Permite elegir de las fechas en las que se guardó la información recibida de las API's externas los valores guardados. Los valores se guardan de forma local, y se guardan de forma manual al pulsar sobre el nodo "Inject" en el "Flow 01". Por lo tanto si consultamos una fecha y no recibimos valores, en ésa fecha no se hizo consulta a las API's.
   5.El quinto punto, el botón "Convertir". Ejecuta la consulta a la db y  hace los cálculos con los valores que hemos consultado.

   <img width="573" height="696" alt="ksnip_20260611-082230" src="https://github.com/user-attachments/assets/1649a59c-e888-438f-ac56-15c02992e5a9" />

============================================================================
============================================================================

Autores, estudiantes del IES Jaume II el Just :

- DAW --> Adam Essadaoui

- DAM --> Carlos Collado

============================================================================
============================================================================
