# Práctica: el saludo de tres vías de TCP en Wireshark

  

**Materia:** Fundamentos de Redes · **Tema:** Capa de transporte, establecimiento y cierre de conexión TCP

**Herramienta:** Wireshark · **Duración sugerida:** 45 a 60 minutos

**Sistemas:** Windows (con XAMPP) y Mac (con Python)

  

## Regla de la práctica

  

Captura **solo el tráfico de tu propia computadora**. No captures en redes ajenas sin permiso.

  

## Objetivo

  

Ver en una captura real cómo TCP abre una conexión (SYN, SYN-ACK, ACK), transfiere datos y la cierra (FIN), e identificar los números de secuencia, de confirmación y las banderas.

  

## Antes de empezar

  

1. Wireshark ya debe estar instalado. Ábrelo y comprueba que ves una lista de interfaces.

2. Levanta un servidor web local:

   - **Windows:** en el panel de XAMPP, **Start** en Apache (puerto 80).

   - **Mac:** en una terminal, `python3 -m http.server 8080` (déjala abierta).

3. Puerto de tu servidor: __________________

4. En Wireshark, **Edit > Preferences > Protocols > TCP**, y comprueba que está activada la opción **Relative sequence numbers**. Así los números de secuencia empiezan en 0 y son fáciles de leer.

  

## Parte 1. Captura

  

1. Selecciona la interfaz de loopback:

   - **Windows:** *Npcap Loopback Adapter* (o *Adapter for loopback traffic capture*).

   - **Mac:** *Loopback: lo0*.

2. Da doble clic para empezar a capturar.

3. En el navegador, abre `http://127.0.0.1` (Windows) o `http://127.0.0.1:8080` (Mac). Escribe la dirección **numérica**, no `localhost`.

4. Espera 10 segundos y detén la captura (botón del cuadro rojo).

5. Aplica el filtro (según tu puerto):

  

   ```

   tcp.port == 80

   ```

   o

   ```

   tcp.port == 8080

   ```

  

## Parte 2. Las tres primeras tramas

  

Busca los primeros tres paquetes de una conexión. Clic en cada uno y revisa el panel de detalles, en **Transmission Control Protocol**. Completa:

  

| N.º de trama | Origen → destino | Banderas (Flags) | Seq | Ack |

|---|---|---|---|---|

| 1 | | | | |

| 2 | | | | |

| 3 | | | | |

  

1. ¿Qué lado manda el primer SYN, el cliente (navegador) o el servidor? __________________

2. ¿Qué puerto de origen usa el cliente? ¿Es fijo o aleatorio? __________________

3. ¿Qué puerto de destino usa? __________________

4. En la trama 2, ¿por qué el número Ack es 1 si el Seq de la trama 1 era 0? __________________

  

## Parte 3. Datos y confirmaciones

  

1. Busca el paquete que contiene `GET / HTTP/1.1` (puedes filtrar con `http`). Anota su número de trama: ______

2. Su bandera es **PSH, ACK**. ¿Qué crees que significa PSH? __________________

3. Busca la respuesta del servidor (`HTTP/1.1 200 OK` o `HTTP/1.0 200 OK`). Número de trama: ______

4. Después de la respuesta, ¿qué paquetes manda el otro lado para confirmar que la recibió? Anota la bandera y el número Ack: __________________

5. ¿Cuántos bytes de datos (Len) tiene la solicitud GET? __________________

  

## Parte 4. Cierre de la conexión

  

1. Busca los paquetes con la bandera **FIN**. Anota las banderas de los paquetes finales en orden:

  

| N.º de trama | Origen → destino | Banderas |

|---|---|---|

| | | |

| | | |

| | | |

  

2. ¿Quién cerró primero, el cliente o el servidor? __________________

3. ¿Aparece alguna trama con la bandera **RST**? ¿Qué indica? __________________

  

> Nota: el servidor de Python y Apache pueden cerrar en momentos distintos. Apache mantiene la conexión abierta unos segundos; si no ves el FIN, espera y vuelve a capturar sin cerrar la ventana del navegador demasiado pronto.

  

## Parte 5. Una conexión completa

  

1. Con una trama de la conexión seleccionada, clic derecho > **Follow > TCP Stream**.

2. ¿Qué se ve en rojo y qué en azul? __________________

3. Cierra la ventana. En el menú **Statistics > Conversations > pestaña TCP**, anota cuántas conversaciones TCP hubo y cuántos paquetes tuvo la tuya: __________________

  

## Preguntas

  

1. ¿Para qué sirve el saludo de tres vías? ¿Qué se negocia en él?

2. ¿Por qué hacen falta tres mensajes y no dos?

3. ¿Qué pasaría si el SYN-ACK se pierde en el camino?

4. ¿Qué indica la bandera ACK en casi todos los paquetes después del saludo?

5. ¿Por qué UDP no tiene saludo de tres vías? ¿Qué ventaja y qué desventaja tiene eso?

  

## Si algo falla

  

- **No aparece la interfaz de loopback en Windows:** Wireshark necesita Npcap con la opción de loopback. Si no aparece, reinstala Npcap desde el instalador de Wireshark marcando esa opción.

- **No veo paquetes:** revisa que usas `127.0.0.1` y no `localhost`, que a veces resuelve a IPv6 (`::1`).

- **En Mac no deja capturar:** Wireshark necesita permisos para capturar. Revisa que se haya instalado la utilidad *ChmodBPF* que ofrece el instalador.

- **Aparecen paquetes marcados en negro o rojo con "checksum incorrect":** en loopback es normal por cómo el sistema calcula las sumas. Ignóralos.

  

## Entregable

  

- Captura de pantalla de las tres primeras tramas con las banderas visibles (Parte 2).

- Captura del GET y de su respuesta (Parte 3).

- Captura del cierre de la conexión (Parte 4).

- Tablas completas y respuestas a las 5 preguntas.