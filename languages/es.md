# Telegram Bot de contabilidad · Guía de uso

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · **Español** · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Registre los ingresos y gastos del grupo por nombre. Vea los libros y administre los permisos y la configuración de bots en un panel dedicado.

[Página del producto](https://krgbot.com/intl/es/bots/bookkeeping?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=bookkeeping_es) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Todos los bots](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/es.md)

## Funciones

- Registre ingresos, gastos, nombres y notas. Calcula cantidades antes de grabar si es necesario.
- Ver todas las entradas, los últimos 1 a 7 días o registros de un nombre específico.
- Deshacer la última entrada o borrar un libro mayor de grupo seleccionado. Obtenga una vista previa y confirme las acciones web primero.
- Asigna operadores y controla el acceso y los permisos del libro mayor por grupo.
- Edite el nombre y los comandos del bot. El bot y el sitio web comparten un libro mayor.

## Guía de uso

### 1. Operaciones diarias

Añade el bot con permiso de enviar. El propietario inicia con 开始记账; otros operadores necesitan autorización. +100#货款 registra ingreso, -50#运费 gasto, +1000 张三 por nombre. +89\*6.3#货款 calcula y registra; 2+5\*3 solo calcula. Revisa importe, nota y total devueltos.

### 2. Mensajes y ajustes

查账 muestra todo, 查账3 los últimos tres días y 查账/张三 busca nombres o notas; admite 1–7 días. Si cambias comandos, usa los guardados. /start y /help aparecen en el menú si tienen formato válido; los comandos chinos se envían sin barra adicional. Rellenar un comando web lo prepara, no lo ejecuta.

### 3. Revisión y permisos

Selecciona grupo o introduce un ID verificado, completa dirección, importe, nota y multiplicador opcional, previsualiza el comando original y confirma. Los resultados web se muestran solo en el espacio y no envían mensajes extra al grupo. 撤回 borra el último apunte; 清账 vacía el grupo elegido. Operadores de grupo no pueden vaciar ni gestionar permisos. Entrega claves individuales solo a autorizados; las revocadas dejan de funcionar. Estar en cola no significa completado.

## Preguntas frecuentes

### ¿Los comandos web envían mensajes al grupo?

Los resultados solo aparecen en el panel de control. No se envían mensajes adicionales al grupo.

### ¿Por qué falta el libro mayor del grupo?

Añade el bot al grupo. El propietario o un operador autorizado debe comenzar a grabar entradas. Luego vuelva a cargar la lista de grupos.

### ¿Pueden los operadores de grupo administrar todos los grupos?

Solo pueden acceder a los grupos asignados. No pueden borrar libros, cambiar la configuración global ni administrar permisos.

### ¿Se comparten los datos con el bot todo en uno?

No. Cada bot de contabilidad tiene su propio libro mayor y permisos.
