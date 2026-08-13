# Illuvia — Política de privacidad

**Última actualización: 13 de agosto de 2026 · Aplica a Illuvia 1.0.0 para Windows**

## En resumen

Illuvia no recoge nada. No tiene servidores, ni cuentas, ni herramientas de
analítica, y no abre ninguna conexión de red por su cuenta. Todo lo que escribes
permanece en archivos de tu PC, bajo tu cuenta de Windows.

## Qué guarda Illuvia, y dónde

Todo lo que introduces — tareas, listas, transacciones, cuentas, los activos que
sigues y lo que pagaste por ellos, planes de pago, deseos, vehículos, ajustes —
se escribe en archivos dentro de tu propia carpeta de usuario:

```
%APPDATA%\Gagofed\Illuvia\database\
```

Esa es la carpeta tanto si Illuvia viene de la Microsoft Store como si se
ejecuta desde una compilación normal: los datos no viven dentro del paquete
instalado.

Esos archivos están **cifrados en disco** con AES-256. La clave se genera en tu
PC la primera vez que se ejecuta Illuvia y se guarda en el Administrador de
credenciales de Windows, protegida para tu cuenta de Windows (DPAPI). Nunca
deriva de tu PIN o contraseña, y nunca sale del equipo. Quien copiara los
archivos a otro PC, o intentara leerlos desde otra cuenta de Windows, no podría
descifrarlos.

Illuvia también escribe un registro de diagnóstico en texto plano:

```
%APPDATA%\Gagofed\Illuvia\logs\illuvia.log
```

Anota lo que hizo la aplicación — qué módulo se cargó, cuántos registros leyó,
qué decía un error — para poder entender un problema a posteriori. Está limitado
a 5 MB con hasta tres archivos rotados, no se envía a ninguna parte y puedes
borrarlo cuando quieras. No está cifrado: si lo envías para pedir ayuda, léelo
antes.

## Qué no hace Illuvia

- **Ninguna recogida de datos.** Sin estadísticas de uso, sin informes de
  errores, sin analítica, sin publicidad, sin perfilado, sin identificadores de
  ningún tipo.
- **Ninguna cuenta.** No hay nada que registrar y no hace falta una dirección de
  correo para usar la aplicación.
- **Ninguna red.** El paquete de la aplicación no declara ninguna capacidad de
  conexión a Internet y la aplicación no realiza peticiones. Funciona con el
  cable de red desconectado.
- **Ningún tercero.** Nada de lo que introduces se comparte con nadie, porque no
  hay nadie con quien compartirlo.

## Cuándo sale algo de la aplicación

**Abrir un enlace.** Si guardas el enlace de una tienda en un deseo, o usas el
enlace de donación, al tocarlo la dirección pasa a tu navegador predeterminado.
A partir de ahí estás en ese sitio web, bajo su política de privacidad, no bajo
esta. Illuvia no descarga la página.

**Hacer una copia de seguridad.** Una copia es un único archivo con todo dentro,
guardado donde tú elijas. Cómo sale del ordenador lo decides tú:

- **Exportar sin contraseña** (opción predeterminada). El archivo se escribe como JSON
  legible. Es la única manera de inspeccionar una copia o de abrirla con algo que
  no sea Illuvia, y es tan privado como el sitio donde lo pongas. Contiene todo
  lo que has introducido salvo — a menos que hayas decidido otra cosa — las
  contraseñas guardadas en un plan de pago (ver más abajo).
- **Exportar con contraseña.** El archivo se sella con AES-256, con una clave
  derivada de tu contraseña (Argon2id). Puede restaurarse en cualquier máquina, y
  sin esa contraseña no se abre: nadie puede recuperarla por ti.

Las copias que Illuvia escribe para sí misma — las automáticas, y la copia de
seguridad tomada antes de una restauración o de una importación — están siempre
selladas con la clave de este PC. Se quedan en la carpeta de Illuvia, y
desinstalar la aplicación las deja ahí junto con todo lo demás.

**Llevar un archivo a una IA.** Ajustes → Asistente de IA guarda un documento que
describe el formato que Illuvia importa, para que puedas pedir a la IA que
prefieras que convierta tus notas o una hoja de cálculo en un archivo que la
aplicación sepa leer. Dentro de Illuvia no hay ninguna IA y la aplicación no
habla con ningún servicio de ese tipo: lo que pegues en ese chat, y lo que ese
servicio haga después con ello, es cosa tuya y suya. Illuvia solo lee el archivo
que traes de vuelta.

## Las contraseñas que guardas para otros servicios

Un plan de pago puede contener el usuario y la contraseña del servicio que paga
— tu cuenta de la luz, una suscripción — porque es ahí donde los buscas. Se
guardan como cualquier otro campo: en la base de datos, cifrados en reposo y solo
en este PC. Nunca se envían a ninguna parte, e Illuvia no tiene forma de usarlos.

**Las copias de seguridad las dejan fuera, y así llega la aplicación.** Ajustes →
Copia de seguridad → *Censurar contraseñas* está activado hasta que lo desactives,
y mientras lo esté cada copia que Illuvia escribe — las que exportas, selladas o
no, y las automáticas — lleva el usuario pero no la contraseña. Conviene saberlo
antes de necesitarlo y no después: **una copia censurada no puede devolver esas
contraseñas.** Al restaurarla esos campos quedan vacíos, y el diálogo de
restauración lo dice antes de sustituir nada.

Desactiva el interruptor y las contraseñas viajan dentro del archivo como
cualquier otro campo — que es lo que permite que una restauración devuelva tus
datos tal como estaban, y a la vez la razón por la que una **exportación sin
contraseña** las contiene entonces en claro. Illuvia avisa antes de escribirla.

Las dos copias de seguridad que Illuvia toma para sí misma — antes de una
restauración y antes de una importación — no se censuran nunca, diga lo que diga
el interruptor. Existen para deshacer esas operaciones, y una copia que dejara
fuera las contraseñas convertiría un deshacer en una pérdida definitiva.

## El bloqueo de la aplicación

El PIN o la contraseña que abren Illuvia son otra cosa, y nunca se almacenan. Lo que se almacena es
un hash Argon2id con una sal aleatoria, en el Administrador de credenciales de
Windows, junto a la clave de cifrado. Windows Hello, si lo activas, lo gestiona
Windows por completo: Illuvia solo recibe un sí o un no y nunca ve datos
biométricos.

## Borrar tus datos

Ajustes → Seguridad → *Vaciar todos los módulos* elimina todo lo que has
introducido. Al lado, *Borrar todos los datos* elimina además la clave de cifrado y la
credencial: es lo que hace el flujo «he olvidado mi PIN».

**Desinstalar Illuvia no borra tus datos.** Windows elimina la aplicación y deja
las carpetas indicadas arriba donde están, de modo que al reinstalar lo
encuentras todo como lo dejaste. Si quieres que desaparezcan también los datos,
usa antes uno de los dos comandos, o borra tú la carpeta `%APPDATA%\Gagofed\Illuvia\`: ahí
están la base de datos, el registro y las copias automáticas.

Las copias de seguridad que hayas exportado no se ven afectadas por ninguna de
estas operaciones: solo tú sabes dónde están.

## Menores

Illuvia es un organizador personal de uso general. No está dirigida a menores y
no recoge información de nadie, de ninguna edad.

## Cambios en esta política

Si una versión futura de Illuvia cambiara lo que hace con tus datos, esta página
se actualizará antes de publicar esa versión, y el cambio se describirá en las
notas de la versión.

## Contacto

Preguntas sobre esta política: **illuvia.dev@gmail.com**
