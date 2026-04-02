# Bitácora Técnica 2 — Forense de Redes y Auditoría IP

**Módulo:** Sistemas Informáticos (0483)  
**Alumno:** Álvaro López de San Román  
**Centro:** FP Superior Cámara de Comercio de Sevilla  
**Fecha de entrega:** 9 de abril de 2026

---

## Misión 1 — Descubriendo la Identidad Local (IP Privada)

### Comando ejecutado

```
ipconfig /all
```

![Captura 1 — Salida completa de ipconfig /all y tracert github.com](captura1.png)

---

### ¿Cuál es tu dirección IPv4 privada?

Mi dirección IPv4 privada es **192.168.1.135**, asignada de forma dinámica por DHCP. El servidor DHCP que la concedió es el propio router (`192.168.1.1`). Fue obtenida el lunes 30 de marzo de 2026 a las 11:26 h y expira ese mismo día a las 23:27 h, lo que indica que el router renueva las asignaciones cada 12 horas aproximadamente, supongo que lo hara por temeas de seguridad.

Cabe señalar que en la salida del comando aparece también una segunda IP privada (`192.168.56.1`) correspondiente al **adaptador VirtualBox Host-Only Ethernet Adapter**, que es la interfaz virtual que VirtualBox crea en el equipo anfitrión para comunicarse con las máquinas virtuales. Esta IP no da acceso a internet y no es relevante para la auditoría; la interfaz activa y conectada a internet es el **adaptador Wi-Fi Intel Wireless-AC 9462**.

---

### ¿A qué clase de red privada pertenece y por qué?

Mi dirección pertenece a una **red privada de Clase C**. El estándar RFC 1918 reserva para uso privado el rango `192.168.0.0 – 192.168.255.255`, y mi IP `192.168.1.135` cae dentro de él. Las redes de Clase C se caracterizan por tener los tres primeros octetos como identificador de red y solo el cuarto como identificador de host, lo que limita el número de dispositivos a 254 por subred (de `.1` a `.254`). Es el rango más habitual en routers domésticos precisamente porque ese número de hosts es más que suficiente para un hogar o una pequeña oficina. La máscara de subred `255.255.255.0` confirma este esquema: los tres primeros octetos están completamente enmascarados (255 = `11111111`) y el cuarto queda libre para identificar hosts.

---

### Dirección IPv4 en formato binario (32 bits)

Convierto cada octeto de `192.168.1.135` a su representación binaria de 8 bits:

| Octeto | Decimal | Binario      |
|--------|---------|--------------|
| 1º     | 192     | `11000000`   |
| 2º     | 168     | `10101000`   |
| 3º     | 1       | `00000001`   |
| 4º     | 135     | `10000111`   |

**IP completa en binario:** `11000000.10101000.00000001.10000111`

Verificación del cuarto octeto: 128 + 4 + 2 + 1 = **135** ✓  
Verificación del primer octeto: 128 + 64 = **192** ✓

---

## Misión 2 — El Guardián de la Puerta (Puerta de Enlace)

### Datos obtenidos

La puerta de enlace predeterminada extraída del comando `ipconfig /all` es **192.168.1.1**.

---

### ¿Qué dispositivo tiene esa dirección y qué función cumple?

El dispositivo con la dirección `192.168.1.1` es el **router doméstico** proporcionado por Movistar. En mi caso el mismo equipo actúa también como servidor DHCP y WINS, tal y como refleja la salida del comando (`Servidor DHCP: 192.168.1.1`, `Servidor WINS principal: 192.168.1.1`). Físicamente es la caja con antenas que conecta mi red local con la línea de fibra óptica.

Su función me la imagino así: si mi red local fuera un edificio de apartamentos, el router sería el **portero automático**. Cuando quiero enviar un mensaje al exterior —por ejemplo, una petición a un servidor en Alemania—, mi paquete sale de mi PC (el "piso 135" del edificio) y lo primero que encuentra es la puerta de salida, que es el router en `192.168.1.1`. Sin él, no podría comunicarme con nadie fuera de mi subred.

A nivel técnico, el router trabaja en la **capa de red (capa 3 del modelo OSI)**: inspecciona la dirección IP de destino de cada paquete y decide hacia dónde mandarlo consultando su tabla de enrutamiento. Todo el tráfico con destino fuera de `192.168.1.0/24` sale obligatoriamente por él. Además, es el encargado de ejecutar el NAT que se explica en la Misión 3.

---

## Misión 3 — La Cara Pública y la Magia del NAT

### IP Pública

![Captura 2 — IP pública obtenida desde cualesmiip.com](captura2.png)

Mi dirección IP pública, asignada dinámicamente por Movistar a mi línea de fibra, es **80.30.107.28**.

---

### ¿Aparece alguna dirección IPv6?

En la salida de `ipconfig /all` aparece una **dirección IPv6 de enlace local** (`fe80::f49c:2632:2619:4921`), pero **no aparece ninguna dirección IPv6 global** (que comenzaría por `2` o `3`). Esto significa que mi equipo puede usar IPv6 dentro de la red local, pero no tiene conectividad IPv6 real hacia internet.

La razón más probable es que **Movistar no está asignando un prefijo IPv6 global** en esta línea. A pesar de que Telefónica lleva años desplegando IPv6 en su red troncal (como se puede comprobar en los propios nombres de los routers del tracert: `rima-tde.net`, `telefonicaglobalsolutions.com`), la asignación a clientes residenciales no está garantizada en todos los contratos ni zonas. También influye la configuración del router del operador: si no solicita un prefijo delegado mediante DHCPv6, el cliente final nunca recibirá IPv6 global aunque la red troncal sí lo soporte.

---

### Cómo funciona el NAT: explicación con analogía

Imagina que vivimos en una urbanización (mi red local `192.168.1.0/24`) que comparte una única dirección postal oficial de la ciudad: la IP pública `80.30.107.28`. Los vecinos tenemos números de casa internos que solo conocemos nosotros (las IPs privadas `192.168.1.x`), pero desde fuera nadie sabe cuántas casas hay ni quién vive en cuál.

Cuando yo, casa número 135 (`192.168.1.135`), quiero pedir información a un servidor en Frankfurt, por ejemplo (GitHub en `140.82.121.3`), hago el pedido. Antes de que salga de la urbanización, el portero —el router— intercepta mi sobre, tacha mi dirección interna y escribe la dirección oficial (`80.30.107.28`), anotando en un cuaderno privado: "la petición del puerto 54321 es de la casa 135". Este cuaderno es la tabla NAT.
El servidor de GitHub recibe la petición creyendo que viene de la urbanización entera, no de una casa concreta. Cuando responde, manda el paquete a `80.30.107.28`. El portero consulta su cuaderno, ve que ese paquete es para la casa 135, y me lo entrega directamente.

La clave técnica es que el router no solo sustituye la IP de origen, sino que también para distinguir simultáneamente las peticiones de decenas de dispositivos que comparten la misma IP pública. Así, con una sola dirección pública, toda la red puede navegar a la vez sin que los paquetes de un dispositivo lleguen al otro por error.

---

## Misión 4 — El Viaje del Paquete (Rastreo de Rutas)

### Comando ejecutado

```
tracert github.com
```

---

### ¿Cuántos saltos ha dado el paquete hasta llegar al destino?

El paquete ha necesitado **19 saltos** para llegar desde mi equipo hasta los servidores de GitHub (`140.82.121.3`). Los saltos 4, 17 y 18 muestran `* * *` (tiempo de espera agotado), lo que significa que esos routers están configurados para no responder a las sondas ICMP del tracert —algo habitual por razones de seguridad—, pero el paquete real sí los atraviesa, ya que el salto 5 responde con normalidad.

---

### ¿El primer salto coincide con la Misión 2?

**Sí, coincide exactamente.** El salto 1 del tracert muestra la dirección `192.168.1.1`, que es la misma que obtuve como puerta de enlace predeterminada en la Misión 2. Esto tiene toda la lógica: cuando mi equipo quiere alcanzar una dirección fuera de su subred local (GitHub está en `140.82.121.3`, fuera de `192.168.1.0/24`), el sistema operativo consulta su tabla de rutas y, al no tener una ruta específica para ese destino, usa la ruta por defecto que apunta al router. El router es siempre el primer paso obligatorio de cualquier viaje hacia internet.

---

### ¿En qué salto aproximado abandona el paquete la red de Movistar?

Analizando los nombres de host de los routers intermedios:

- **Saltos 1–2** (`192.168.1.1` y `192.168.144.1`): red local y primer nodo de acceso del operador en la zona.
- **Saltos 3–9**: claramente infraestructura de Movistar/Telefónica España. Los dominios lo confirman: `rima-tde.net` (Red Inteligente Movistar, antigua Telefónica de España), `customer.static.ccgg.telefonica.net` y `telefonicaglobalsolutions.com`. **El salto 9** (`amazon-be27-grtmadte2.net.telefonicaglobalsolutions.com`) indica un punto de interconexión (peering) entre Telefónica y redes externas desde Madrid.
- **Saltos 10 en adelante** (IPs `94.103.180.x` con nombres `r1-mil1-it`, `r1-zrh1-ch`, `r3-fra1-de`): las siglas identifican nodos en Milán, Zúrich y Frankfurt . El dominio `as5405.net` corresponde a un sistema autónomo de global. Es aquí donde el paquete abandona definitivamente la red de Movistar España para entrar en la red troncal europea.
- **Salto 19**: `lb-140-82-121-3-fra.github.com` — el balanceador de carga de GitHub en Frankfurt. Destino alcanzado con 42–44 ms de latencia.

La frontera entre Movistar y la internet global se sitúa aproximadamente en el salto 9–10: cuando el paquete abandona los nodos de Telefónica Global Solutions y entra en el backbone europeo a través de Milán.

---

## Conclusión

Esta auditoría me ha permitido ver algo que normalmente es completamente invisible: el camino real que recorre un dato desde que sale de mi teclado hasta que llega a un servidor en otro país. Lo que más me ha llamado la atención es comprobar que una petición a GitHub, que parece instantánea desde el navegador, atraviesa en realidad 19 dispositivos físicos distintos repartidos entre mi casa en Montequinto, varios nodos de Movistar en España, y routers de backbone en tres países europeos (España, Suiza y Alemania), todo ello en menos de 50 ms.

Muchas veces, como desarrolladores, escribimos código que hace llamadas a APIs de hecho yo ultimamante me najeo con muchas APIs y la verdad es un mundo muy diferente pero que cumplen con muchas etsrategias que nos ayudana complemnetar algunas acciones o consultas a bases de datos remotas dando por hecho que "la red simplemente funciona". Sin embargo, entender que detrás de cada petición hay una traducción NAT —mi IP privada `192.168.1.135` convertida en la pública `80.30.107.28`—, un router tomando decisiones en milisegundos y una cadena de saltos atravesando infraestructuras de distintas empresas y países, me hace valorar mucho más la importancia de gestionar correctamente los errores de red, los timeouts y los reintentos en las aplicaciones que desarrollemos. Yo ahora mismo estoy muy metido en el tema porque estoy construtendo sistemas los cuales venederia ya que hace tareas automaticas y las APIs me vienen muy bien ya que a traves de una WebHook SE PUEDE HACER DE TODO.