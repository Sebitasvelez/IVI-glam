# IVI Glam Studio

App web instalable (PWA) del estudio: agenda de citas, fichas de clientas, caja y reservas en línea.

- `index.html`: la app del estudio (requiere iniciar sesión).
- `reservar.html`: página pública para que las clientas reserven.
- Base de datos: Supabase, proyecto `ivi-glam-studio`. Solo los correos en la tabla `admins` ven los datos.
  La primera cuenta que entra queda como administradora; las demás se agregan desde Ajustes.
