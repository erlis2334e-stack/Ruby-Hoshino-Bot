# Preparar Atlas WhatsApp en Bot-Hosting

Esta rama prepara el proyecto para ejecutarse en Bot-Hosting como una aplicación Node.js. No modifica el despliegue del bot de Discord que está alojado por separado en Wispbyte.

## Requisitos del despliegue

- Tipo: Application
- Runtime: Node.js 22 (o una versión compatible igual o superior a 20)
- Archivo de entrada: `index.js`
- Comando: `npm start`
- Código: importar esta rama desde GitHub.

Bot-Hosting instala las dependencias desde `package.json`. No subas `node_modules`, archivos `.env` ni la carpeta de sesión.

## Variables de entorno

Crea estas variables en la pestaña Environment del despliegue. Marca como Secret los números si prefieres ocultarlos en el panel.

| Variable | Obligatoria | Formato | Uso |
|---|---|---|---|
| `BOT_NUMBER` | Sí, al vincular por primera vez | Código de país + número, solo dígitos. Ej.: `5959XXXXXXXX` | Número que se vinculará a WhatsApp; permite que el bot solicite el código de vinculación sin esperar entrada por teclado. |
| `OWNER_NUMBER` | Sí, para tener permisos de propietario | Código de país + número, solo dígitos | Número del creador/propietario del bot. |
| `OWNER_NAME` | No | Texto | Nombre que aparecerá como propietario. Por defecto: `Creador de Atlas`. |

No guardes estas variables ni la carpeta `RubySessions` en GitHub. La sesión contiene credenciales que permiten controlar la cuenta de WhatsApp.

## Primer inicio

1. Crea una aplicación Node.js desde GitHub y selecciona esta rama.
2. Configura las variables de entorno.
3. En Startup, deja `index.js` como archivo de entrada y `npm start` como comando.
4. Inicia el despliegue y abre Console.
5. Copia el código de vinculación que aparece en Console.
6. En WhatsApp: Dispositivos vinculados → Vincular dispositivo → Vincular con número de teléfono. Introduce el código.
7. Espera el mensaje de conexión correcta.

La sesión se guarda en el disco del despliegue en la carpeta `RubySessions`. No la borres ni la incluyas en una actualización. El archivo `.gitignore` ya excluye esa carpeta.

## Reinicios y mantenimiento

- Los reinicios normales deben reutilizar la sesión guardada; no vuelvas a vincular salvo que WhatsApp cierre la sesión.
- En el plan gratuito, renueva el despliegue manualmente cada 4 días.
- Vigila RAM, CPU, almacenamiento y consola. El plan gratuito dispone de 256 MB de RAM y 512 MB de almacenamiento; los plugins de multimedia pueden superar ese límite.
- No uses el mismo directorio de sesión en dos instancias simultáneas.

## Estado y limitaciones conocidas

Esta rama prepara el arranque sin interacción por teclado, el prefijo `!` y la configuración del propietario mediante variables de entorno. Todavía falta revisar el consumo real de memoria y las dependencias de multimedia antes de considerar el bot listo para uso continuo.
