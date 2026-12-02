# Práctica: segmentos de clase A, B y C en un mismo router

  
  
  

## Objetivo

  

Reconocer la clase de una dirección IPv4 por su primer octeto, aplicar la máscara por defecto de cada clase y comprobar qué tan grande es una red de clase A, B y C.

  

## Material

  

- 1 router 2911

- 3 switches 2960

- 6 PCs

- Cables de cobre directos (Copper Straight-Through)

  
  
  

## Parte 1. Armar la red

  

Arma esta topología. Cada interfaz del router va a un switch distinto, y cada switch lleva 2 PCs.

  

| Segmento | Red | Máscara | Interfaz del router | PCs |

|---|---|---|---|---|

| LAN 1 (clase A) | 10.0.0.0 | 255.0.0.0 | GigabitEthernet0/0 (10.0.0.1) | 10.0.0.10 y 10.200.50.20 |

| LAN 2 (clase B) | 172.16.0.0 | 255.255.0.0 | GigabitEthernet0/1 (172.16.0.1) | 172.16.0.10 y 172.16.200.5 |

| LAN 3 (clase C) | 192.168.1.0 | 255.255.255.0 | GigabitEthernet0/2 (192.168.1.1) | 192.168.1.10 y 192.168.1.20 |

  

1. Conecta cada interfaz del router al puerto FastEthernet0/1 de su switch.

2. Conecta las PCs de cada LAN a los puertos FastEthernet0/2 y 0/3 de su switch.

  

### 1.1 Configura las PCs

  

En cada PC ve a **Desktop > IP Configuration** y escribe la IP, la máscara de su LAN y como **Default Gateway** la dirección del router en esa LAN (10.0.0.1, 172.16.0.1 o 192.168.1.1).

  

### 1.2 Configura el router

  

Haz clic en el router, abre la pestaña **CLI** y escribe:

  

```

enable

configure terminal

interface gigabitEthernet0/0

ip address 10.0.0.1 255.0.0.0

no shutdown

exit

interface gigabitEthernet0/1

ip address 172.16.0.1 255.255.0.0

no shutdown

exit

interface gigabitEthernet0/2

ip address 192.168.1.1 255.255.255.0

no shutdown

end

```

  

Espera a que los enlaces se pongan en verde.

  

## Parte 2. Prueba la comunicación

  

En la PC 10.0.0.10, abre **Desktop > Command Prompt** y haz ping a:

  

| Destino | ¿Responde? |

|---|---|

| 10.200.50.20 | |

| 172.16.0.10 | |

| 192.168.1.10 | |

  

Desde las otras LANs haz un ping a una PC de otra red. Anota el resultado: __________________

  

> El primer ping puede fallar mientras se resuelve ARP. Si pasa, repite el ping.

  

## Parte 3. Tamaño de la red

  

1. En la LAN 1 cambia la máscara de **las dos PCs** (10.0.0.10 y 10.200.50.20) a `255.255.255.0`.

2. Haz ping de 10.0.0.10 a 10.200.50.20. Anota el resultado: __________________

3. Devuelve la máscara de las dos PCs a `255.0.0.0` y repite el ping. Anota el resultado: __________________

  

## Parte 4. Tabla de rutas

  

En el CLI del router escribe:

  

```

show ip route

```

  

Anota las líneas que empiezan con la letra **C** (redes conectadas directamente): __________________

  

Compara cada red y máscara con las máscaras por defecto de la Parte 1 y con la configuración de cada LAN.

  

## Parte 5. Reto

  

1. En la PC 172.16.200.5 cambia **solo su máscara** a `255.255.255.0`.

2. Antes de probar, usa la operación AND para calcular a qué red cree pertenecer esta PC y a cuál pertenece 172.16.0.10 (que sigue con /16): __________________

3. Predice si el ping entre ellas funcionará: __________________

4. Haz ping en ambos sentidos y anota el resultado: __________________

5. Devuelve la máscara a `255.255.0.0`.

  

## Preguntas

  

1. En la LAN 1, ¿por qué las PCs 10.0.0.10 y 10.200.50.20 se comunican con /8 y no con /24?

2. ¿Cuántos hosts caben en una red de clase A, B y C? ¿Cuál es la ventaja y la desventaja de las redes tan grandes?

3. ¿Por qué la clase A tiene 126 redes y no 128?

4. En la LAN 3 (192.168.1.0/24), ¿qué dos direcciones no se pueden asignar a un equipo, y por qué?

5. Una oficina tiene 300 equipos. ¿Qué pasa si se le asigna una red de clase C? ¿Y una de clase B? ¿Por qué hoy se usa CIDR en lugar de clases?

  

## Entregable

  

- Tabla de la Parte 1 completa.

- Captura de los pings de la Parte 3.

- Capturas de los pings de la Parte 4 con /24 y con /8.

- Captura del `show ip route`.

- Respuestas a las 5 preguntas y a la predicción del reto.