<p align="center"><img src="https://raw.githubusercontent.com/Astro1Deep/mpc-sample-database/main/docs/assets/branding/creator/astro1deep-banner.png" alt="Ojo y lágrima de Astro1Deep — BeatOS" width="100%"></p>

# BeatOS

**The MakerLicious**

[universal beatmaker station]

BeatOS se ejecuta en el ordenador para explorar samples propios, preparar kits en un rack de 16 pads y exportarlos a Akai MPC, Native Instruments Maschine, Roland SP-404MK2, SP-404A/SX, PO-33/PO-133 y EP-133 K.O. II. Puedes trabajar desde muestras sueltas; la importación e inspección de XPJ/XPM es una vía adicional del ecosistema Akai.

El recorrido es biblioteca → rack → destino → archivos exportados → carga en el equipo o software. [Sigue el primer kit paso a paso](https://github.com/Astro1Deep/mpc-sample-database/blob/main/README.md#de-la-biblioteca-al-aparato-primer-kit) y consulta los formatos y límites antes de transferirlo. La aplicación no instala firmware en los samplers.

[Descargar instalador estable](https://github.com/Astro1Deep/mpc-sample-database/releases/latest) · [Instalación paso a paso](https://github.com/Astro1Deep/mpc-sample-database/blob/main/GUIA_INSTALACION.md) · [Compatibilidad y destinos](https://github.com/Astro1Deep/mpc-sample-database/blob/main/README.md#rack-y-destinos)

| Capítulo | Contenido |
| --- | --- |
| [1. Instalación](https://github.com/Astro1Deep/mpc-sample-database/wiki/01-Instalacion-y-Puesta-en-Marcha) | ZIP organizado, código fuente, requisitos y arranque. |
| [2. Organización de la biblioteca](https://github.com/Astro1Deep/mpc-sample-database/wiki/02-Organizacion-MicroSD-para-MPC) | Código y estado bajo BeatOS/, rutas musicales conservadas. |
| [3. Identificación de audio](https://github.com/Astro1Deep/mpc-sample-database/wiki/03-Taxonomia-y-Deteccion-de-Audio) | Tipo por etiquetas, tonalidad declarada y nivel RMS aproximado. |
| [4. Proyectos MPC](https://github.com/Astro1Deep/mpc-sample-database/wiki/04-Auditoria-de-Proyectos-MPC-%28xpj%29) | Referencias, pistas de batería, bancos y edición de copias. |
| [5. Expansiones](https://github.com/Astro1Deep/mpc-sample-database/wiki/05-Expansiones-Oficiales-Akai) | Programas XPM, proyectos XPJ, demos, samples y carátulas. |
| [6. Catálogo y preescucha](https://github.com/Astro1Deep/mpc-sample-database/wiki/06-Catalogo-Web-y-Audio-Player) | Vista por HTTP, recarga y errores de conexión. |
| [7. SQLite](https://github.com/Astro1Deep/mpc-sample-database/wiki/07-Consultas-Avanzadas-SQLite) | Esquema y consultas sobre la base de tu biblioteca. |
| [8. Rack y exportación](https://github.com/Astro1Deep/mpc-sample-database/wiki/08-Universal-Hardware-Beatmaker-Rack-%28MPC-Maschine-SP404-PO33%29) | Ajustes y alcance real de cada destino. |
| [9. PO-33, PO-133 y EP-133](https://github.com/Astro1Deep/mpc-sample-database/wiki/09-Pocket-Operator-PO-33-KO-Studio-y-FSK-Modem) | Reels, WAV de intercambio e inspección limitada de respaldos. |
| [10. Idiomas](https://github.com/Astro1Deep/mpc-sample-database/wiki/10-Manual-Bilingue-y-Selector-de-Idioma-%28ES-EN%29) | Traducción parcial de la interfaz y preferencias del navegador. |
| [11. Discos e integraciones](https://github.com/Astro1Deep/mpc-sample-database/wiki/11-Auto-Reconocimiento-y-Onboarding-de-Discos) | Biblioteca elegida e integración opcional con Cerebro. |

## Comprobar una instalación

La entrega comienza vacía. Indexa tus archivos, abre la interfaz conectada y comprueba la ruta activa. En Expansiones, «Ver proyectos» abre los XPJ de ese paquete; «Editar copia en rack» carga su pista de batería y muestra el banco visible. Los originales permanecen en su ubicación.

Las pruebas automatizadas cubren los formatos generados, navegación y fixtures de audio. No equivalen a una certificación de todos los modelos, navegadores o versiones de firmware. Consulta los límites antes de exportar.

## English

BeatOS is a desktop-hosted sample library and 16-pad kit workstation with export paths for Akai MPC, Native Instruments Maschine, Roland SP-404MK2, SP-404A/SX, PO-33/PO-133 and EP-133 K.O. II. Start from loose samples or import a copy of an MPC drum kit, then export the required format and load it into the destination device or software. Some exports require manual sample assignment; they are not native project backups. Download the release attachment for the organized installer and run `python3 BeatOS/installer.py` (`py BeatOS/installer.py` on Windows). Source checkouts keep the scripts at repository root. Index your own library, then serve that same location. Some labels and the terminal remain in Spanish. Native project playback, effects and multilayer editing require the manufacturer's software or hardware.

Creado por [Astro1Deep](https://github.com/Astro1Deep). Licencia [CC BY-NC-ND 4.0](https://github.com/Astro1Deep/mpc-sample-database/blob/main/LICENSE). [Apoyar el desarrollo](https://github.com/Astro1Deep/mpc-sample-database/blob/main/README.md#apoyo).
