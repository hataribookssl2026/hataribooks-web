# Web de Hatari! Books — cómo publicarla

Esta carpeta es la web completa: páginas, imágenes y tipografías. No necesita nada más.

## 1. Subirla a GitHub
1. Crea una cuenta gratuita en https://github.com
2. Pulsa «New repository», llámalo `hataribooks-web` y créalo.
3. En el repositorio, pulsa «uploading an existing file» y arrastra **todo el contenido de esta carpeta** (no la carpeta en sí: `index.html` debe quedar en la raíz). Pulsa «Commit changes».

## 2. Publicarla en Netlify
1. Crea una cuenta gratuita en https://www.netlify.com entrando con tu cuenta de GitHub.
2. «Add new site» → «Import an existing project» → GitHub → elige `hataribooks-web` → «Deploy».
3. En un minuto tendrás la web en una dirección de prueba (algo como `nombre.netlify.app`). Revísala.

## 3. Avisos del formulario de contacto
1. En Netlify, entra en el sitio → «Forms». Debe aparecer el formulario «contacto».
2. En «Form notifications» → «Add notification» → «Email notification», pon **hataribookssl@gmail.com**.
3. Envía un mensaje de prueba desde la web y comprueba que llega (mira también la carpeta de spam de Gmail la primera vez).

## 4. Conectar hataribooks.es (GoDaddy)
1. En Netlify: «Domain management» → «Add a domain» → `hataribooks.es`. Netlify te indicará los registros DNS.
2. En GoDaddy: «Mis productos» → hataribooks.es → «DNS». Cambia o crea:
   - Registro **A** con nombre `@` apuntando a la IP que te indique Netlify.
   - Registro **CNAME** con nombre `www` apuntando a la dirección `….netlify.app` de tu sitio.
   - Borra cualquier otro registro A de `@` o CNAME de `www` que hubiera (los de «Parked» de GoDaddy).
3. Espera de unos minutos a unas horas. Netlify activa el https solo.

## 5. Actualizar la web más adelante
Pide los cambios a Claude, que te dará los archivos nuevos. En GitHub, «Add file» → «Upload files», arrástralos (sustituyen a los antiguos) y «Commit changes». Netlify actualiza la web sola en un par de minutos.
Formularios activados
