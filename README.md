# Boletines Escolares

Aplicación HTML sencilla para crear boletines escolares. Abre `index.html` en un navegador moderno. Requiere conexión a internet para cargar Supabase y las librerías externas.

## Privacidad

- El repositorio es privado y GitHub Pages no está activado. No publiques el sitio ni habilites Pages hasta terminar la configuración de Supabase.
- No uses datos reales de estudiantes en una versión pública. El HTML se ejecuta en el navegador y no debe contener secretos.
- La clave `publishable` de Supabase puede aparecer en el cliente; la protección de los datos depende de RLS.

## Supabase y datos por cuenta

La aplicación inicia una sesión anónima si no hay una cuenta iniciada. Esa sesión solo se conserva en ese navegador. Para usar los mismos datos en varios dispositivos, inicia sesión con la misma cuenta Supabase.

Antes de ejecutar las políticas nuevas que muestra la aplicación:

1. Haz una copia de seguridad de las tablas `public.datos_app` y `public.alumnos_principal`.
2. Decide qué cuenta será propietaria de los datos existentes. Las filas que pertenezcan a otra cuenta no serán visibles después del cambio; las filas sin `user_id` deben asignarse a su propietario antes.
3. Ejecuta las políticas desde la aplicación. El bloque reemplaza las políticas existentes de esas dos tablas por políticas privadas por `auth.uid()`.
4. Elimina la tabla antigua que guardaba credenciales en texto plano, si existe:

   ```sql
   DROP TABLE IF EXISTS public.master_credenciales;
   ```

El panel Master ya no usa contraseña local. Requiere iniciar sesión con una cuenta Supabase cuyo `app_metadata` contenga `"role": "admin"`. Asigna ese rol solo desde un entorno confiable con la API Admin de Supabase; nunca expongas la `service_role` key en este HTML.

## Uso local

Abre `index.html` directamente en el navegador. Si el navegador bloquea funciones locales, sírvelo desde un servidor web local. No hay un despliegue web configurado en este repositorio.
