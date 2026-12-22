<div align="center">

# apunte-htb-academy

**Portal de estudio y apuntes técnicos en español de los módulos de HTB Academy.**

Cada pregunta del quiz aparece en **inglés**, con su **traducción**, la **respuesta**
y la **explicación técnica detallada de por qué** esa respuesta es la correcta.

[Ver la página](https://runer0101.github.io/apunte-htb-academy/) · [Ver el código](.)

</div>

---

## Qué es esto

Un cuaderno y portal de estudio interactivo construido para acompañar los módulos de **HTB Academy**. La filosofía central que organiza el aprendizaje es:

> Para detectar algo anómalo o vulnerable, primero necesitas entender a fondo cómo funciona el estándar y qué es lo normal.

Cada tema cuenta con desgloses teóricos de protocolos, comandos de terminal reproducibles (`tshark`, `tcpdump`, `openssl`, `ip`, `macchanger`), diagramas y un bloque de preguntas de autoevaluación enfocado en el razonamiento técnico.

### Estado actual de los módulos

| Módulo | Secciones | Preguntas | Estado |
|---|---|---|---|
| **Intro to Network Traffic Analysis (NTA)** | **15 de 15** | **58** | **Completado (100 %)** |
| **Introduction to Cyber Security (ICS)** | **15 de 15** | **45** | **Completado (100 %)** |
| **Introduction to Networking (NET)** | **15 de 15** | **45** | **Completado (100 %)** |
| **Penetration Testing Process (PT)** | **15 de 15** | **45** | **Completado (100 %)** |
| **Totales globales** | **60 de 60** | **193** | **100 % global** |

---

### Temario detallado por módulo

#### 1. Intro to Network Traffic Analysis (NTA)
| Sec | Tema | Enfoque | Preguntas |
|---|---|---|---|
| 1 | Fundamentos de NTA | Concepto, línea base e impacto | — |
| 2 | Manual básico: Capas 1-4 | Encapsulación, PDU, direccionamiento L2/L3 | 9 |
| 3 | Manual básico: Capas 5-7 | Protocolos de aplicación: HTTP, HTTPS, FTP | 8 |
| 4 | El proceso de análisis | Flujo de trabajo, visibilidad y permisos | — |
| 5 | Analysis in Practice | Ciclo de análisis y formulación de preguntas | — |
| 6 | Tcpdump Fundamentals | Switches esenciales, CLI y buffers | 7 |
| 7 | Fundamentals Lab | Práctica de captura en interfaces locales | 9 |
| 8 | Packet Filtering | Sintaxis BPF (primitivas y operadores) | 3 |
| 9 | Capture y display filters | Metodología de interrogación de tráfico | 2 |
| 10 | Analysis with Wireshark | Interfaz gráfica, paneles y sincronización | 6 |
| 11 | Familiarity With Wireshark | Extracción de streams y objetos web | 3 |
| 12 | Wireshark Advanced Usage | Estadísticas, Protocol Hierarchy y Expert Info | 5 |
| 13 | Packet Inception | Disección profunda de payloads y credenciales | 2 |
| 14 | Traffic Analysis Workflow | Laboratorio guiado de incidente y triage | 3 |
| 15 | Decrypting RDP Connections | Descifrado TLS con clave privada RSA | 1 |

#### 2. Introduction to Networking (NET)
| Sec | Tema | Enfoque | Preguntas |
|---|---|---|---|
| 1 | Redes y Topologías | LAN/WAN/MAN, topologías estrella, malla y bus | 3 |
| 2 | Modelo OSI (Capas 1-4) | Física, Enlace, Red y Transporte (PDUs) | 3 |
| 3 | Modelo OSI (Capas 5-7) | Sesión, Presentación y Aplicación | 3 |
| 4 | Modelo TCP/IP y Encapsulación | Arquitectura de 4 capas y flujo de datos | 3 |
| 5 | Direccionamiento IPv4 y Clases | Estructura de 32 bits y rangos privados RFC 1918 | 3 |
| 6 | Máscaras de Subred y Subnetting | CIDR, saltos de bloque y cálculo de hosts | 3 |
| 7 | Direccionamiento IPv6 | 128 bits, reglas de compresión :: y link-local | 3 |
| 8 | Direccionamiento MAC | 48 bits, OUI del fabricante y suplantación | 3 |
| 9 | Protocolo ARP | Mapeo IP a MAC, broadcast y ARP spoofing | 3 |
| 10 | Protocolo TCP | Handshake 3 vías (SYN/ACK), flags y confiabilidad | 3 |
| 11 | Protocolo UDP | Datagramas ligeros de 8 bytes y baja latencia | 3 |
| 12 | Puertos y Sockets | Rangos Well-Known (0-1023), efímeros y sockets | 3 |
| 13 | Servicios DNS y DHCP | Registros A/AAAA/CNAME y proceso DORA | 3 |
| 14 | Enrutamiento y Conmutación | Switches L2 vs Routers L3 y Default Gateway | 3 |
| 15 | Seguridad en Redes y Evaluación | Firewalls stateful, NAT/PAT y VPNs | 3 |

#### 3. Introduction to Cyber Security (ICS)
| Sec | Tema | Enfoque | Preguntas |
|---|---|---|---|
| 1 | Tríada CIA y Principios | Confidencialidad, Integridad, Disponibilidad | 3 |
| 2 | Modelo AAA | Autenticación, Autorización y Auditoría (MFA) | 3 |
| 3 | Amenazas y Gestión de Riesgo | Riesgo = Probabilidad × Impacto, mitigación | 3 |
| 4 | Actores de Amenaza | Script Kiddies, cibercrimen, hacktivistas y APTs | 3 |
| 5 | Vectores y Malware | Virus, gusanos, troyanos, ransomware, rootkits | 3 |
| 6 | Ingeniería Social | Phishing, spear phishing, whaling y vishing | 3 |
| 7 | Defensa en Profundidad | DMZ, firewalls, IDS pasivo frente a IPS activo | 3 |
| 8 | Seguridad Web (OWASP) | Inyecciones SQL, XSS y Prepared Statements | 3 |
| 9 | Criptografía | Cifrado simétrico AES vs asimétrico RSA/ECC | 3 |
| 10 | PKI y TLS | Certificados X.509, CAs y Perfect Forward Secrecy | 3 |
| 11 | Seguridad en Endpoints | Principio de Menor Privilegio, hardening y EDR | 3 |
| 12 | Seguridad Cloud | IaaS/PaaS/SaaS y Responsabilidad Compartida | 3 |
| 13 | Respuesta a Incidentes (IR) | Ciclo de vida NIST SP 800-61 e IoCs | 3 |
| 14 | Continuidad y Resiliencia | BCP/DRP, métricas RTO/RPO y regla 3-2-1 | 3 |
| 15 | Roles en Seguridad | Blue Team, Red Team, Purple Team y analista SOC | 3 |

---

## Cómo usar la página

| Acción | Cómo |
|---|---|
| **Repaso activo** | Pulsa **Ocultar respuestas**. Las soluciones quedan ocultas y se revelan al hacer clic en cada tarjeta (estilo flashcard). |
| **Copiar** | El botón `copiar` de cada tarjeta coloca la respuesta en el portapapeles en el formato exacto aceptado por HTB. |
| **Progreso local** | El botón `dominada` guarda el progreso de estudio en `localStorage` del navegador. |
| **Tema claro / oscuro** | Botón de alternancia en la barra superior. Sigue la preferencia del sistema operativo de forma automática. |
| **Impresión / PDF** | `Ctrl+P` — hoja de estilos de impresión que despliega todas las respuestas y limpia la interfaz para exportar apuntes limpios. |

---

## Estructura del proyecto

```text
apunte-htb-academy/
├── index.html                                 # Portal principal y métricas globales
├── assets/
│   ├── css/style.css                          # Tokens de diseño, modo oscuro, responsive y animación
│   ├── js/app.js                              # Lógica de repaso, copiado, steppers y persistencia
│   └── favicon.svg, fonts/
├── modulos/                                   # Páginas modulares de cada sección
│   ├── intro-to-network-traffic-analysis-seccion-[1..15].html
│   ├── intro-to-networking-seccion-[1..15].html
│   └── intro-to-cyber-security-seccion-[1..15].html
├── .github/workflows/
│   └── pages.yml                              # Despliegue continuo en GitHub Pages
├── README.md
└── LICENSE
```

**Sin dependencias, sin bundlers, sin frameworks.** Es HTML5, CSS3 y JavaScript ES6+ planos. Se abre localmente en cualquier navegador o se despliega en segundos en GitHub Pages.

---

## Licencia

Distribuido bajo licencia MIT. Ver [LICENSE](LICENSE) para más detalles.
