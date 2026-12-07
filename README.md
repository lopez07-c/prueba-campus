# Campus Virtual Docente V2.1 — CTP de Abangares

**Estado:** paquete de instalación de una versión piloto, no desplegada ni conectada todavía. No use datos reales hasta superar las pruebas de autorización y contar con la aprobación del centro educativo. El rol docente no se obtiene mediante el registro público.

## 1. Vista local

Extraiga todo el ZIP. Abra `demo-local.html` para explorar la V2.0 original sin Internet (solo datos ficticios). `index.html` muestra la pantalla de configuración y las portadas hasta que se conecta Supabase. La versión en línea debe servirse mediante HTTPS, o localhost para pruebas. No funciona compartiendo solo el HTML.

## 2. Crear la base de datos

1. Entre a https://supabase.com/dashboard y cree un proyecto NUEVO en el plan Free. Guarde la contraseña de la base de datos de forma privada; nunca la coloque en archivos web.
2. En SQL Editor, cree una consulta, pegue todo `schema.sql` y ejecútelo **una sola vez**. Si falla, revise el mensaje; no desactive RLS. Se crean las tablas, las funciones, las políticas de acceso y el depósito privado `campus-private` (20 MiB por archivo). Se recomienda un proyecto limpio, sin otras políticas de Storage que amplíen el acceso.
3. En la sección Connect / API Keys, copie la URL HTTPS del proyecto (`https://...supabase.co`) y la clave publicable `sb_publishable_...`. Edite `config.js` con un editor de texto:

```js
window.CAMPUS_CONFIG = {
  url: 'https://TU-PROYECTO.supabase.co',
  key: 'sb_publishable_TU_CLAVE'
};
```

No use claves secretas, `service_role`, contraseña de base de datos ni datos estudiantiles en el repositorio. La clave publicable está destinada al navegador. RLS controla las operaciones.

## 3. Publicar la interfaz

Opción: GitHub Pages (https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site). Cree un repositorio dedicado sin datos personales. Si utiliza GitHub Free con repositorio público, el código será visible a cualquiera. Publique únicamente `index.html`, `style.css`, `app.js`, `config.js`, `assets/` y, opcionalmente, `demo-local.html`. No publique copias de seguridad ni credenciales secretas. Active Pages desde Settings → Pages → Deploy from a branch → main / root. Use la dirección HTTPS asignada. Alternativamente, un alojamiento estático autorizado por la institución.

En Supabase, vaya a Authentication → URL Configuration, establezca Site URL con la dirección HTTPS exacta del campus y agregue esa misma dirección a Redirect URLs. Pruebe los enlaces de confirmación y recuperación de contraseña. Mantenga confirmación de correo. Consulte los límites del servicio de correo predeterminado (normalmente no es apto para enviar invitaciones a muchos usuarios externos); configure SMTP propio autorizado si es necesario: https://supabase.com/docs/guides/auth/auth-smtp. Ajuste límites de autenticación y protección antispam antes de abrir el registro.

## 4. Autorizar a la primera docente

1. Abra el campus publicado y cree una cuenta de prueba. Confirme el correo si se exige.
2. En Supabase → Authentication → Users, copie el UUID de esa cuenta; verifique que corresponde a la docente autorizada.
3. En SQL Editor ejecute, sustituyendo el UUID de ejemplo:

```sql
update public.profiles set role='teacher'
where id='00000000-0000-0000-0000-000000000000'::uuid;
```

4. La docente cierra sesión y vuelve a entrar. Debe ver Cursos, Matrículas, Biblioteca, Actividades e Indicadores. Repita exclusivamente para docentes autorizados. Los estudiantes no pueden cambiar su rol por la API.

## 5. Uso cotidiano

- Docente: crea un curso (asignatura, nivel, sección, año); copia el código privado de matrícula. Puede regenerarlo, sin modificar matrículas existentes.
- Estudiante: crea cuenta, confirma correo, entra en Mis cursos y solicita matrícula con el código. Queda Pendiente.
- Docente: en Matrículas cambia el estado a Activo. Puede suspender, retirar, bloquear o reactivar; se registra el cambio. No borra el historial.
- Biblioteca: selecciona curso, carpeta (admite etiquetas de ruta como Guías/Unidad 1), título, descripción y visibilidad. Adjunta uno o varios archivos, o un enlace HTTPS. Puede programar la publicación según hora local del dispositivo. PDF e imágenes permiten vista previa; documentos Office se descargan. Puede editar metadatos y eliminar. La cuota se comparte entre todos los docentes del proyecto. Si falla una carga múltiple, pueden quedar archivos anteriores ya guardados; actualice antes de reintentar.
- Estudiante activo: consulta recursos publicados cuya fecha ya llegó y actividades publicadas. Si cambia su estado, al navegar o actualizar se recargan los datos; el servidor aplica políticas RLS al consultar. Un archivo ya descargado no se recupera; las respuestas o URLs previamente almacenadas pueden seguir disponibles temporalmente por caché. No utilice esta plataforma para material que requiera revocación inmediata de copias. Los enlaces externos pueden seguir siendo accesibles directamente.
- Actividades: se pueden publicar anuncios, tareas y descripciones de evaluaciones. No incluye entrega de tareas, exámenes interactivos ni notas.
- Indicadores: catálogo privado editable por curso. Configuración: exporta registros visibles a JSON, no incluye archivos; no hay importación automática a la nube. Respalde archivos por separado. No exporte datos a equipos no autorizados.

## 6. Pruebas imprescindibles ANTES de utilizar con estudiantes reales

Use dos docentes ficticios (A y B), dos estudiantes ficticios (X e Y) y dos cursos. Pruebe desde navegadores diferentes.

- A y B no pueden ver ni modificar registros, códigos, archivos privados o indicadores del otro.
- X, sin matrícula o pendiente, no puede ver materiales, actividades o descargar archivos del curso A. Y tampoco puede si no está matriculado.
- Tras aprobar X, solo ve recursos publicados del curso A; no ve privados, programados a futuro ni datos de Y. Verifique también solicitudes directas a la API con la cuenta X, no solo la pantalla.
- Suspenda/bloquee X y confirme que nuevas lecturas de base de datos y nuevas descargas no autorizadas fallan. Revise el comportamiento de caché de Storage y la vigencia de enlaces firmados. Pruebe reactivación.
- Compruebe que X no puede otorgarse el rol docente, cambiar matrículas ni repetir la solicitud para desbloquearse.
- Compruebe subida/descarga de PDF, JPG y DOCX, archivos de más de 20 MiB, cierre de sesión y recuperación de contraseña.
- Configure copias de seguridad y revise retención de registros, privacidad de menores, consentimiento/autorización institucional y permisos antes de la puesta en producción. Limite el registro a personas autorizadas según los mecanismos de autenticación que adopte la institución.

## 7. Alcance y limitaciones

Incluye interfaz web, esquema PostgreSQL y políticas de acceso. No se ha ejecutado el SQL contra un proyecto real ni se han validado las políticas con sesiones reales. No hay un servidor Supabase creado o una URL pública configurada. La demostración V2.0 es independiente y sus registros locales no se migran automáticamente. El piloto no incluye gestión completa de carpetas vacías/papelera, compartición entre cursos sin duplicar, integración Drive, entregas, notas, exámenes, informes Word ni importación de respaldos a la nube.

Plan Free de Supabase: 1 GB de archivos, 500 MB de base de datos y 5 GB de transferencia sin caché según la página de precios consultada; pausa tras una semana de inactividad y no incluye respaldos automáticos. Verifique condiciones actuales en https://supabase.com/pricing. Consulte https://supabase.com/docs/guides/storage/buckets/fundamentals y https://supabase.com/kb/troubleshooting/storage-private-bucket-files-still-accessible-after-remove-access-or-logout para las limitaciones de almacenamiento privado y caché.
