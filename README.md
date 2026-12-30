# MSA · Metodología Simplificada de Auditoría

Mi playbook de pentesting y auditoría técnica. Lo uso como referencia en cada trabajo, desde montar el entorno hasta la plantilla del informe final. Es la metodología que cito como MSA-Recon y MSA-Interno en las dos auditorías reales del [portfolio](https://github.com/margalefxr/CyberOps-Portfolio) (`audit-axezone-external-recon` y `audit-moldtek-internal-network`).

Los módulos van en el orden en que trabajo: reconocimiento, enumeración, explotación, post-explotación, pivoting e informe. Cuando un hallazgo tiene un control normativo detrás (ISO 27001, ENS, OWASP), el módulo lo dice.

## Índice

| Fase | Módulo | Contenido |
|---|---|---|
| 00 · Operativa | [Setup, Git y Automatización](./00-Operativa-y-Entorno/00-Setup-y-Git-Automation.md) | Estructura de carpetas, captura de evidencia, autosave |
| 00 · Operativa | [Punto Zero: Setup de Auditoría](./00-Operativa-y-Entorno/01-Punto-Zero-Setup-de-Auditoria.md) | Scope, Rules of Engagement, reconocimiento pasivo |
| 01 · Reconocimiento | [Subnetting y Nmap](./01-Reconocimiento-y-Redes/01-Subnetting-y-Nmap.md) | Cálculo de red, descubrimiento de hosts, escaneo por fases |
| 02 · Enumeración | [Enumeración Web](./02-Enumeracion-de-Servicios/01-Enumeracion-Web.md) | Fingerprinting, CMS, APIs, checklist OWASP Top 10 |
| 02 · Enumeración | [SMB y Servicios de Infraestructura](./02-Enumeracion-de-Servicios/02-SMB-y-Servicios-Infraestructura.md) | SMB, Active Directory, Kerberoasting, SNMP/FTP |
| 03 · Explotación | [Gestión de Shells y Payloads](./03-Explotacion-y-Shells/01-Gestión-de-Shells-y-Payloads.md) | Estabilización de TTY, listeners, one-liners, transferencia de ficheros |
| 03 · Explotación | [Manual vs. Metasploit](./03-Explotacion-y-Shells/02-Explotacion-Manual-vs-Metasploit.md) | Criterio de elección, flujo de cada enfoque |
| 04 · Post-Explotación | [Linux PrivEsc](./04-Post-Explotacion-y-Privilegios/01-Linux-PrivEsc.md) | SUID, sudo, cron, capabilities, kernel |
| 04 · Post-Explotación | [Windows PrivEsc](./04-Post-Explotacion-y-Privilegios/02-Windows-PrivEsc.md) | Servicios, tokens, Potato, Active Directory |
| 05 · Pivoting | [Ligolo-ng y Enrutamiento](./05-Pivoting-y-Redes-Internas/01-Ligolo-ng-y-Enrutamiento.md) | Pivoting con TUN, doble salto, port forwarding |
| 06 · Reporte | [Plantilla PoC de Vulnerabilidad](./06-Plantillas-y-Reportes/01-Plantilla-PoC-Vulnerabilidad.md) | Formato de hallazgo, CVSS, resumen ejecutivo |

## Reglas que sigo

1. Todo comando contra un objetivo queda registrado (`script`, `-oA` en Nmap, logs de sesión). Si no está registrado, no cuenta como evidencia.
2. No se ejecuta nada de explotación sin tener confirmadas las Rules of Engagement del punto 00.
3. Primero manual. Metasploit, LinPEAS y WinPEAS ahorran tiempo, pero qué perseguir lo decido yo. La comparativa está en el módulo 03.2.
4. Cada hallazgo técnico lleva su impacto de negocio y su control normativo, para que dirección pueda usar el informe para decidir presupuesto.

## Herramientas

Nmap · Gobuster/WhatWeb/WPScan · Burp Suite/OWASP ZAP · Enum4linux/rpcclient/Impacket · Metasploit · LinPEAS/WinPEAS/PowerUp · Ligolo-ng · GTFOBins/LOLBAS como referencia de vectores.

## Relacionado

- [CyberOps-Portfolio](https://github.com/margalefxr/CyberOps-Portfolio): las auditorías y laboratorios donde aplico esta metodología.
- [OpsMatrix Lab](https://github.com/margalefxr/opsmatrix-lab): la parte defensiva. Monta controles contra varios de los vectores de aquí (segmentación, TLS, Suricata).

## Automatización

`.autosave.sh` sincroniza las notas con el repositorio remoto tras cada hito de la auditoría (ver `00-Setup-y-Git-Automation.md`).
