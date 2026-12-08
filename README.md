# SmartSoft WhatsApp Sender — Descargas

Acá se publican los instaladores de **SmartSoft WhatsApp Sender** para Windows y Linux.
La aplicación instalada busca actualizaciones en este repositorio y se actualiza sola.

## Descargar

Entrá a **[Releases → la última versión](../../releases/latest)** y bajá el archivo para tu sistema:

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
