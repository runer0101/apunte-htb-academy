<div align="center">

# apunte-htb-academy

**Portal de estudio y apuntes técnicos en español de los módulos de HTB Academy.**

Cada sección termina con un resumen de **ideas clave** redactado con palabras propias:
no se reproducen las preguntas ni las respuestas literales del examen de HTB Academy.

[Ver la página](https://runer0101.github.io/apunte-htb-academy/) · [Ver el código](.)

</div>

---

## Qué es esto

Un cuaderno y portal de estudio interactivo construido para acompañar los módulos de **HTB Academy**. La filosofía central que organiza el aprendizaje es:

> Para detectar algo anómalo o vulnerable, primero necesitas entender a fondo cómo funciona el estándar y qué es lo normal.

Cada tema cuenta con desgloses teóricos de protocolos, comandos de terminal reproducibles (`tshark`, `tcpdump`, `openssl`, `ip`, `macchanger`), diagramas y un bloque de preguntas de autoevaluación enfocado en el razonamiento técnico.

### Estado actual de los módulos

| Módulo | Secciones | Estado |
|---|---|---|
| **Intro to Network Traffic Analysis (NTA)** | **15 de 15** | **Completado (100 %)** |
| **Introduction to Cyber Security (ICS)** | **15 de 15** | **Completado (100 %)** |
| **Introduction to Networking (NET)** | **15 de 15** | **Completado (100 %)** |
| **Penetration Testing Process (PT)** | **15 de 15** | **Completado (100 %)** |
| **Totales globales** | **60 de 60** | **100 % global** |

---

### Temario detallado por módulo

#### 1. Intro to Network Traffic Analysis (NTA)
| Sec | Tema | Enfoque |
|---|---|---|
| 1 | Fundamentos de NTA | Concepto, línea base e impacto |
| 2 | Manual básico: Capas 1-4 | Encapsulación, PDU, direccionamiento L2/L3 |
| 3 | Manual básico: Capas 5-7 | Protocolos de aplicación: HTTP, HTTPS, FTP |
| 4 | El proceso de análisis | Flujo de trabajo, visibilidad y permisos |
| 5 | Analysis in Practice | Ciclo de análisis y formulación de preguntas |
| 6 | Tcpdump Fundamentals | Switches esenciales, CLI y buffers |
| 7 | Fundamentals Lab | Práctica de captura en interfaces locales |
| 8 | Packet Filtering | Sintaxis BPF (primitivas y operadores) |
| 9 | Capture y display filters | Metodología de interrogación de tráfico |
| 10 | Analysis with Wireshark | Interfaz gráfica, paneles y sincronización |
| 11 | Familiarity With Wireshark | Extracción de streams y objetos web |
| 12 | Wireshark Advanced Usage | Estadísticas, Protocol Hierarchy y Expert Info |
| 13 | Packet Inception | Disección profunda de payloads y credenciales |
| 14 | Traffic Analysis Workflow | Laboratorio guiado de incidente y triage |
| 15 | Decrypting RDP Connections | Descifrado TLS con clave privada RSA |

#### 2. Introduction to Networking (NET)
| Sec | Tema | Enfoque |
|---|---|---|
| 1 | Redes y Topologías | LAN/WAN/MAN, topologías estrella, malla y bus |
| 2 | Modelo OSI (Capas 1-4) | Física, Enlace, Red y Transporte (PDUs) |
| 3 | Modelo OSI (Capas 5-7) | Sesión, Presentación y Aplicación |
| 4 | Modelo TCP/IP y Encapsulación | Arquitectura de 4 capas y flujo de datos |
| 5 | Direccionamiento IPv4 y Clases | Estructura de 32 bits y rangos privados RFC 1918 |
| 6 | Máscaras de Subred y Subnetting | CIDR, saltos de bloque y cálculo de hosts |
| 7 | Direccionamiento IPv6 | 128 bits, reglas de compresión :: y link-local |
| 8 | Direccionamiento MAC | 48 bits, OUI del fabricante y suplantación |
| 9 | Protocolo ARP | Mapeo IP a MAC, broadcast y ARP spoofing |
| 10 | Protocolo TCP | Handshake 3 vías (SYN/ACK), flags y confiabilidad |
| 11 | Protocolo UDP | Datagramas ligeros de 8 bytes y baja latencia |
| 12 | Puertos y Sockets | Rangos Well-Known (0-1023), efímeros y sockets |
| 13 | Servicios DNS y DHCP | Registros A/AAAA/CNAME y proceso DORA |
| 14 | Enrutamiento y Conmutación | Switches L2 vs Routers L3 y Default Gateway |
| 15 | Seguridad en Redes y Evaluación | Firewalls stateful, NAT/PAT y VPNs |

#### 3. Introduction to Cyber Security (ICS)
| Sec | Tema | Enfoque |
|---|---|---|
| 1 | Tríada CIA y Principios | Confidencialidad, Integridad, Disponibilidad |
| 2 | Modelo AAA | Autenticación, Autorización y Auditoría (MFA) |
| 3 | Amenazas y Gestión de Riesgo | Riesgo = Probabilidad × Impacto, mitigación |
| 4 | Actores de Amenaza | Script Kiddies, cibercrimen, hacktivistas y APTs |
| 5 | Vectores y Malware | Virus, gusanos, troyanos, ransomware, rootkits |
| 6 | Ingeniería Social | Phishing, spear phishing, whaling y vishing |
| 7 | Defensa en Profundidad | DMZ, firewalls, IDS pasivo frente a IPS activo |
| 8 | Seguridad Web (OWASP) | Inyecciones SQL, XSS y Prepared Statements |
| 9 | Criptografía | Cifrado simétrico AES vs asimétrico RSA/ECC |
| 10 | PKI y TLS | Certificados X.509, CAs y Perfect Forward Secrecy |
| 11 | Seguridad en Endpoints | Principio de Menor Privilegio, hardening y EDR |
| 12 | Seguridad Cloud | IaaS/PaaS/SaaS y Responsabilidad Compartida |
| 13 | Respuesta a Incidentes (IR) | Ciclo de vida NIST SP 800-61 e IoCs |
| 14 | Continuidad y Resiliencia | BCP/DRP, métricas RTO/RPO y regla 3-2-1 |
| 15 | Roles en Seguridad | Blue Team, Red Team, Purple Team y analista SOC |

---

## Cómo usar la página

| Acción | Cómo |
|---|---|
| **Lectura** | Cada sección termina con un bloque de **Ideas clave** con la explicación propia del tema. |
| **Tema claro / oscuro** | Botón de alternancia en la barra superior. Sigue la preferencia del sistema operativo de forma automática. |
| **Impresión / PDF** | `Ctrl+P` — hoja de estilos de impresión que limpia la interfaz para exportar apuntes limpios. |
| **Progreso local** | El navegador guarda preferencias básicas (tema) en `localStorage`. |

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