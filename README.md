# SkullDoS

Herramienta de **stress testing y análisis de resistencia de red**, con 5 modos de ataque diferentes orientados a evaluar infraestructuras web y de red.

## ⚠️ ADVERTENCIA IMPORTANTE

Esta herramienta está diseñada **EXCLUSIVAMENTE** para pruebas en infraestructura propia o con **autorización explícita por escrito**. El uso contra sistemas de terceros sin permiso es **ILEGAL** y punible por ley (en España: art. 264 bis del Código Penal).

---

## 🚀 Instalación

```bash
git clone https://github.com/maarccorresa/SkullDoS.git
cd SkullDoS
pip install -r requirements.txt
python3 skullDoS.py
```

**Windows:**
```bash
git clone https://github.com/maarccorresa/SkullDoS.git
cd SkullDoS
setup.bat
```

---

## 🎯 Modos de ataque

### 1 — UDP Flood

**¿Qué hace?**  
Envía una avalancha de paquetes UDP a la IP/puerto objetivo usando múltiples hilos en paralelo. No requiere que el servidor responda (fire-and-forget), por lo que es extremadamente rápido.

**¿Cómo afecta al objetivo?**  
Satura el ancho de banda de red del destino. El sistema operativo del objetivo gasta recursos procesando (y descartando) cada paquete.

**¿Cuándo usarlo?**  
Para evaluar la capacidad de red y los sistemas anti-DDoS de tu infraestructura. Menos útil contra servidores web (el puerto 80/443 es TCP).

**Parámetros:**
| Parámetro | Por defecto | Descripción |
|---|---|---|
| IP/dominio | — | Destino del ataque |
| Puerto | Aleatorio (1–65535) | Puerto objetivo |
| Bytes/paquete | 1250 | Tamaño del payload |
| Hilos | 100 | Conexiones paralelas |

---

### 2 — HTTP GET Flood

**¿Qué hace?**  
Envía peticiones HTTP GET continuas al servidor web añadiendo un parámetro aleatorio (`?_=XXXXX`) para evitar cachés. Acepta dominios y URLs completas con HTTPS.

**¿Cómo afecta al objetivo?**  
Cada petición consume CPU, memoria RAM y una conexión simultánea en el servidor. Cuando se superan los workers disponibles (Apache, nginx, etc.), el servidor empieza a colar peticiones o a devolver errores 503.

**¿Cuándo usarlo?**  
Es el modo más realista para estresar un servidor web. Ideal para verificar cuántas peticiones por segundo aguanta tu servidor antes de degradarse.

**Parámetros:**
| Parámetro | Por defecto | Descripción |
|---|---|---|
| URL/dominio | — | Destino (ej: `https://midominio.com`) |
| Hilos | 100 | Peticiones paralelas en curso |

---

### 3 — HTTP POST Flood

**¿Qué hace?**  
Igual que el GET Flood pero enviando peticiones POST con un cuerpo (body) de tamaño configurable. El servidor debe leer y procesar el body completo antes de responder.

**¿Cómo afecta al objetivo?**  
Más costoso que GET para el servidor: además de CPU y conexiones, consume ancho de banda de entrada y obliga al servidor a leer el payload completo. Especialmente efectivo contra endpoints de formularios, APIs REST o rutas de upload.

**¿Cuándo usarlo?**  
Para estresar APIs o endpoints concretos que procesen datos de entrada. Aumenta el body size para mayor impacto en el ancho de banda del servidor.

**Parámetros:**
| Parámetro | Por defecto | Descripción |
|---|---|---|
| URL/dominio | — | Destino |
| Tamaño body | 4096 B | Bytes del payload POST |
| Hilos | 80 | Peticiones paralelas en curso |

---

### 4 — Slowloris

**¿Qué hace?**  
Abre muchas conexiones TCP contra el servidor y las mantiene vivas enviando cabeceras HTTP **incompletas** cada N segundos. El servidor espera que se complete la petición indefinidamente, bloqueando la conexión.

**¿Cómo afecta al objetivo?**  
Agota el límite de conexiones simultáneas del servidor sin apenas consumir ancho de banda. Cuando el servidor alcanza su `MaxClients` / `worker_connections`, deja de aceptar nuevas conexiones: el sitio queda inaccesible para usuarios reales.

**¿Cuándo usarlo?**  
Para comprobar si tu servidor tiene protecciones contra Slowloris (`RequestReadTimeout` en Apache, `client_header_timeout` en nginx, o un WAF). Es especialmente efectivo contra Apache con configuración por defecto; nginx lo gestiona mejor por su arquitectura asíncrona.

**Parámetros:**
| Parámetro | Por defecto | Descripción |
|---|---|---|
| URL/dominio | — | Destino |
| Conexiones | 200 | Conexiones simultáneas abiertas |
| Intervalo keepalive | 10 s | Cada cuánto se envía una cabecera extra |

---

### 5 — TCP Connect Flood

**¿Qué hace?**  
Abre y cierra conexiones TCP tan rápido como sea posible, completando el three-way handshake (SYN → SYN-ACK → ACK) en cada intento. No requiere privilegios de root.

**¿Cómo afecta al objetivo?**  
Agota la tabla de conexiones del sistema operativo, el límite de file descriptors del proceso servidor y el backlog de conexiones del socket. A diferencia del SYN flood (que forja paquetes), este modo usa conexiones reales, lo que lo hace más difícil de filtrar por firewall.

**¿Cuándo usarlo?**  
Para evaluar cuántas conexiones por segundo aguanta el stack TCP de tu servidor y si el firewall tiene rate-limiting de nuevas conexiones (iptables `--connlimit`, fail2ban, etc.).

**Parámetros:**
| Parámetro | Por defecto | Descripción |
|---|---|---|
| IP/dominio | — | Destino |
| Puerto | 80 | Puerto TCP objetivo |
| Hilos | 150 | Conexiones paralelas en curso |

---

## 📊 Cómo interpretar los resultados

| Señal observada | Qué significa |
|---|---|
| `200 OK` → `503/504` bajo carga | El servidor se satura con esa cantidad de req/s |
| Latencia sube progresivamente | La cola de peticiones crece (workers ocupados) |
| `req/s` cae bruscamente | El servidor limita activamente (rate limiting, WAF) |
| `conn/s` cae a 0 | El SO del servidor agotó conexiones o el firewall bloqueó |
| Conexiones Slowloris bajan sin recuperarse | El servidor tiene protección activa (timeout, WAF) |

**Monitorización en paralelo** (en otra terminal):
```bash
watch -n1 curl -o /dev/null -s -w "%{http_code}  %{time_total}s\n" https://tudominio.com
```

---

## 🛡️ Contramedidas (cómo protegerse)

| Ataque | Protección recomendada |
|---|---|
| UDP Flood | Firewall upstream, rate limiting UDP por IP |
| HTTP GET/POST Flood | Rate limiting (nginx: `limit_req`), WAF, CDN (Cloudflare) |
| Slowloris | `RequestReadTimeout` (Apache), `client_header_timeout` (nginx), WAF |
| TCP Connect Flood | `iptables --connlimit`, fail2ban, SYN cookies |

---

## 👤 Autor

**maarccorresa** — [@maarccorresa](https://github.com/maarccorresa)

---

> Con un gran poder viene una gran responsabilidad. Úsalo de forma ética y legal.
