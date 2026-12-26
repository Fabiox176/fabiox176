<h1 align="center">Fabio Renee Romero</h1>
<p align="center"><strong>IT Infrastructure Analyst · System Administration · IT Automation</strong></p>
<p align="center">
  <img alt="Windows Server" src="https://img.shields.io/badge/Windows%20Server-0078D4?style=flat-square&amp;logo=windows11&amp;logoColor=white" />
  <img alt="Active Directory" src="https://img.shields.io/badge/Active%20Directory-0078D4?style=flat-square&amp;logo=microsoft&amp;logoColor=white" />
  <img alt="PowerShell" src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&amp;logo=powershell&amp;logoColor=white" />
  <img alt="SQL Server" src="https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&amp;logo=microsoftsqlserver&amp;logoColor=white" />
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" />
</p>

---

Trabajo en **Karatex · Colortex** como **System Administrator Jr / IT Support**. Administro servidores Windows y redes en una planta textil y uso **SQL Server** para investigar incidentes del ERP.

Desarrollé **Windows Print Audit** en **PowerShell** para analizar los registros de impresión de Windows. La [demo interactiva](https://fabiox176.github.io/windows-print-audit/informe-demo.html) permite filtrar los trabajos sin conteo de páginas y comparar la actividad de distintas colas con datos ficticios.

Soy **Analista Universitario en Sistemas** y estudiante avanzado de la **Licenciatura en Sistemas de Información** en la Universidad Nacional de La Rioja (UNLaR), Argentina.

## 🖥️ Experiencia actual

- Administro **Windows Server y Active Directory**. Gestiono cuentas, permisos y políticas de grupo (GPO).
- Brindo **soporte L2/L3** en equipos, redes e impresión. Analizo eventos de Windows y verifico el estado de los servicios para aislar la causa de cada incidente.
- Escribo consultas en **SQL Server** para investigar inconsistencias de datos y elaborar reportes.
- Automatizo tareas con **PowerShell y Python** para procesar registros y generar informes reproducibles.
- Desarrollo **aplicaciones de uso interno** para facilitar la carga y consulta de información.

## 🚀 Proyecto destacado · [Windows Print Audit](https://github.com/Fabiox176/windows-print-audit)

¿Cuántos trabajos de impresión registró Windows y en cuántos se conoce el número de páginas? Para responderlo, desarrollé una herramienta en **PowerShell 7** que analiza el evento 307 de Windows PrintService, descarta duplicados y distingue los trabajos sin conteo.

[**Abrir demo interactiva**](https://fabiox176.github.io/windows-print-audit/informe-demo.html) · [Código fuente](https://github.com/Fabiox176/windows-print-audit) · [Pruebas en GitHub Actions](https://github.com/Fabiox176/windows-print-audit/actions/workflows/test.yml) · [Versión 1.0.0](https://github.com/Fabiox176/windows-print-audit/releases/tag/v1.0.0) · [Licencia MIT](https://github.com/Fabiox176/windows-print-audit/blob/main/LICENSE)

[![Demo de Windows Print Audit con datos ficticios. El panel muestra 44 trabajos válidos, 5 sin conteo y la actividad de 4 colas.](https://raw.githubusercontent.com/Fabiox176/windows-print-audit/main/docs/assets/informe-demo.png)](https://fabiox176.github.io/windows-print-audit/informe-demo.html)

En la demo, el filtro **«Sin dato»** permite aislar los **5 trabajos sin conteo de páginas** entre los 44 registros válidos. La muestra usa datos ficticios y se puede explorar sin instalar PowerShell.

- Los informes en **HTML, CSV y JSON** omiten los nombres de usuarios, equipos y documentos.
- Las pruebas automatizadas en **Windows y Ubuntu** verifican el procesamiento de eventos y la generación de informes.

## 📷 Proyecto destacado · [NexoVision Desktop](https://github.com/Fabiox176/nexovision-desktop)

Quería ver dos cámaras IP desde una PC sin depender del celular. Desarrollé un visor para **Windows x64** con **Python, PySide6 y LibVLC** que permite ver hasta cuatro cámaras o canales de un grabador en la red local.

[**Descargar para Windows x64 · v1.1.0**](https://github.com/Fabiox176/nexovision-desktop/releases/tag/v1.1.0) · [Código fuente](https://github.com/Fabiox176/nexovision-desktop) · [Guía por fabricante](https://github.com/Fabiox176/nexovision-desktop/blob/main/docs/camaras.md) · [Licencia MIT](https://github.com/Fabiox176/nexovision-desktop/blob/main/LICENSE)

[![NexoVision Desktop muestra dos señales de video sintéticas en paneles independientes.](https://raw.githubusercontent.com/Fabiox176/nexovision-desktop/main/docs/visor-demo.png)](https://github.com/Fabiox176/nexovision-desktop)

- Cada transmisión **RTSP** se reproduce en un hilo independiente. Se puede pausar o reconectar una cámara mientras las demás siguen en vivo.
- El visor busca dispositivos mediante **ONVIF** y permite guardar el acceso en el Administrador de credenciales de Windows.
- La versión 1.1.0 incorpora consulta, reproducción con audio y exportación a MP4 de grabaciones microSD de cámaras Tapo compatibles. Se probó el acceso a las grabaciones con dos Tapo C310.
- Se superaron **88 pruebas automatizadas** en el laboratorio Linux. En [GitHub Actions](https://github.com/Fabiox176/nexovision-desktop/actions/runs/51888952607) se validaron los dos paquetes de Windows, la reproducción sintética y las descargas públicas. [Alcance de las pruebas](https://github.com/Fabiox176/nexovision-desktop/blob/v1.1.0/docs/validation.md).

## 🎓 Proyectos académicos

**[Taller Mecánico](https://github.com/Fabiox176/Taller-mecanico-titulacion) · Python y SQLite**  
Como proyecto de titulación, desarrollé una aplicación de escritorio para gestionar clientes, servicios, stock y ventas. El repositorio incluye manuales, un ejecutable para Windows y una base de ejemplo. El código fuente original no está publicado.

**[Sistema GAL](https://github.com/melb96/SistemaGAL) · Java, Swing, JDBC y PostgreSQL**  
Integré el equipo que desarrolló un sistema para registrar accidentes laborales y clasificar las lesiones por zona del cuerpo. El repositorio de un compañero reúne el código fuente, el modelo de datos y la guía de instalación.

---

## 🛠️ Tecnologías y herramientas

| Área | Tecnologías y herramientas |
| --- | --- |
| Administración de sistemas | Windows Server, Active Directory, GPO, Windows Event Log |
| Redes y almacenamiento | TCP/IP, DNS, DHCP, pfSense, TrueNAS |
| Automatización | PowerShell, Python |
| Datos y reportes | SQL Server, PostgreSQL, SQLite, Excel, Power Query, Power BI |
| Desarrollo de aplicaciones | Java, Spring Boot, Thymeleaf |
| Control de versiones | Git, GitHub |
| Integración continua y publicación | GitHub Actions, GitHub Pages |

## 🎓 Formación y orientación

- **Analista Universitario en Sistemas** — UNLaR.
- **Licenciatura en Sistemas de Información** — UNLaR, estudiante avanzado.
- Interés en profundizar en **administración de sistemas, automatización y tecnologías Cloud/DevOps**.

---

## 📫 Contacto

[LinkedIn](https://www.linkedin.com/in/fabiox176) · [Correo electrónico](mailto:romerofabio176@gmail.com)
