# SmartSoft WhatsApp Sender — Descargas

Acá se publican los instaladores de **SmartSoft WhatsApp Sender** para Windows y Linux.
La aplicación instalada busca actualizaciones en este repositorio y se actualiza sola.

## Descargar

**Versión actual: 0.1.0 (beta)** — descarga directa:

| Sistema | Descarga | Tamaño |
|---|---|---|
| Windows 10/11 (64 bits) | [smartsoft-whatsapp-sender-setup-0.1.0.exe](https://github.com/javiermatias/smartsoft-whatsapp-sender-releases/releases/download/v0.1.0/smartsoft-whatsapp-sender-setup-0.1.0.exe) | 131 MB |
| Linux (cualquier distribución) | [smartsoft-whatsapp-sender-0.1.0-x86_64.AppImage](https://github.com/javiermatias/smartsoft-whatsapp-sender-releases/releases/download/v0.1.0/smartsoft-whatsapp-sender-0.1.0-x86_64.AppImage) | 142 MB |
| Linux Debian/Ubuntu | [smartsoft-whatsapp-sender_0.1.0_amd64.deb](https://github.com/javiermatias/smartsoft-whatsapp-sender-releases/releases/download/v0.1.0/smartsoft-whatsapp-sender_0.1.0_amd64.deb) | 112 MB |

Link que siempre muestra la última versión (para compartir):
**https://github.com/javiermatias/smartsoft-whatsapp-sender-releases/releases/latest**

Qué archivo elegir:

| Sistema | Archivo | Se actualiza sola |
|---|---|---|
| Windows 10/11 (64 bits) | `smartsoft-whatsapp-sender-setup-X.Y.Z.exe` | Sí |
| Linux (cualquier distribución) | `smartsoft-whatsapp-sender-X.Y.Z-x86_64.AppImage` | Sí |
| Linux Debian/Ubuntu | `smartsoft-whatsapp-sender_X.Y.Z_amd64.deb` | No: instalá el nuevo `.deb` en cada versión |

### Windows

1. Ejecutá el instalador. Durante la beta el instalador no está firmado: si aparece
   «Windows protegió su PC», tocá **Más información → Ejecutar de todas formas**.
2. No hace falta ser administrador: se instala solo para tu usuario.

### Linux (AppImage)

```bash
chmod +x smartsoft-whatsapp-sender-*.AppImage
./smartsoft-whatsapp-sender-*.AppImage
```

### Linux (.deb)

```bash
sudo apt install ./smartsoft-whatsapp-sender_*_amd64.deb
```

## Actualizaciones

La app busca una versión nueva al abrirse y cada 6 horas, la descarga en segundo plano y la
instala al cerrarse (o al tocar **Reiniciar y actualizar**). Antes de actualizar termina los
envíos en curso, y tus sesiones de WhatsApp y campañas se conservan.

---

Este repositorio solo contiene instaladores. El código fuente es privado.
