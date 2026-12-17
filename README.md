# Horarios ART y EE. UU.

PWA que muestra los horarios de 9:00 a 19:00 hora de Argentina (ART) convertidos a CST, EST, MST y PST, en una lista de botones estilo calendario.

## Funciones

- Elegir la fecha: en horario de verano de EE. UU. las siglas cambian solas a CDT, EDT, MDT y PDT (usa `Intl.DateTimeFormat` con zonas IANA).
- Intervalo cada 30 minutos o cada hora.
- Tocar un horario y copiar la línea con todas las zonas.
- Instalable y usable offline (manifest + service worker).

## Uso local

Cualquier servidor estático sirve, por ejemplo:

```bash
npx serve .
```

El service worker necesita HTTPS (o `localhost`).

## Publicar con GitHub Pages

Settings > Pages > Deploy from a branch > `main` / root. Queda en `https://matiasperrone.github.io/time-zone-comparizon/`.
