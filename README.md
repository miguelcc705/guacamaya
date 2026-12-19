# guacamaya

Una guacamaya roja en 3D que te acompaña en realidad mixta en las Meta Quest. Es una página WebXR que se abre en el navegador de las Quest.

## Qué hace

- Llega volando cuando entras, camina por el piso, se posa en mesas y trepa por las paredes.
- Te mira, ladea la cabeza, parpadea y a veces estira las alas.
- Si aprietas el gatillo o juntas el índice y el pulgar, viene a posarse en tu mano. Hazlo otra vez y se va a volar.
- De vez en cuando grita, y el sonido sale del lugar donde está ella.

## Cómo usarla

1. Publica el repositorio con GitHub Pages (Settings → Pages → Deploy from a branch → `main`, carpeta `/ (root)`).
2. Abre la dirección `https://miguelcc705.github.io/guacamaya/` en el navegador de las Quest.
3. Pulsa «Entrar con la guacamaya» y acepta el permiso para usar los datos de tu espacio.

Para que reconozca tus paredes y mesas, primero haz la configuración del espacio en las Quest. Sin eso solo usará el piso.

Todo está en `index.html`; three.js se carga desde jsDelivr.

## Tormenta de murciélagos

Otra experiencia en la carpeta `murcielagos/`: un remolino de murciélagos gira alrededor de ti, sube y crece mientras levantas las manos hasta rodearte por completo, y sale volando hacia afuera cuando las bajas. Empiezas sin traje: cuando los murciélagos te rodean, aparece de los pies a la cabeza un traje oscuro con guantes y antebrazos blindados que siguen tus manos (con los controles o con seguimiento de manos).

Ábrela en las Quest: `https://miguelcc705.github.io/guacamaya/murcielagos/`
