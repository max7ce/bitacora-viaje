# Bitácora de viaje – Tarija → Sucre → Cochabamba

PWA para registrar el viaje con hora y coordenadas GPS. Funciona sin internet una vez instalada. Los datos se guardan solo en el celular (localStorage).

## Archivos
- `index.html`: la app completa (HTML, CSS y JS en un solo archivo)
- `manifest.webmanifest`: nombre, colores e íconos para instalarla
- `sw.js`: service worker para que abra sin señal
- `icon-192.png`, `icon-512.png`: íconos

## Publicar en GitHub Pages (opción más simple)
1. Crea el repositorio `bitacora-viaje` en tu cuenta `max7ce` y sube los 5 archivos a la raíz.
2. En el repo: Settings → Pages → Source: "Deploy from a branch" → `main` / `(root)` → Save.
3. Después de 1 o 2 minutos queda en `https://max7ce.github.io/bitacora-viaje/`.

Con `gh` desde la carpeta:
```
git init && git add . && git commit -m "Bitácora de viaje"
gh repo create bitacora-viaje --public --source=. --push
gh api -X POST repos/max7ce/bitacora-viaje/pages -f "source[branch]=main" -f "source[path]=/"
```

Tiene que estar en HTTPS: el navegador no entrega el GPS a páginas `http://`. GitHub Pages y Railway ya usan HTTPS.

## Instalar en el celular Android
1. Abre la URL en Chrome.
2. Menú ⋮ → "Instalar app" (o "Agregar a pantalla principal").
3. La primera vez que toques "Iniciar viaje", permite el acceso a la ubicación ("Mientras se usa la app").
4. Ábrela una vez con señal antes de salir, para que quede guardada y funcione sin internet.

## Uso
- **Preparar** (antes del viaje): checklist por categorías (documentos y dinero, vehículo, seguridad y herramientas, comida y agua, personal, llaves y casa, antes de arrancar). Puedes marcar, agregar, editar, mover o borrar ítems y crear categorías. Cada ítem acepta fecha de vencimiento y nota. Si pones la fecha de salida, la app avisa qué vence antes del viaje o en los 30 días siguientes. Con "Desmarcar todo" reutilizas la lista en el próximo viaje.
- **Iniciar viaje**: guarda la hora y el GPS del punto de partida.
- **Botones de actividad** (Comer, Baño, Combustible…): un toque registra la hora y el GPS de la parada y empieza a contar el tiempo detenido. Con **+ Nueva actividad** creas otra, que queda guardada para las siguientes paradas.
- **Seguir viaje**: cierra la parada con la hora y el GPS de salida.
- **Marcar punto**: registra hora y GPS sin detenerte (por ejemplo, al pasar por el desvío de Belén / Tres Cruces).
- **Registro → Editar**: agrega una nota o la lectura del odómetro. Con el odómetro de cada pueblo completas los km "sin dato" de la tabla de Ruta.
- **Exportar**: CSV (se abre en Excel, separado por punto y coma), KML (Google Earth / My Maps, con los puntos y la línea del recorrido) y respaldo JSON para restaurar en otro celular.

Si en algún punto no hay señal GPS, se guarda la hora igual y luego puedes tocar "Reintentar GPS" en el registro. Hazlo solo si sigues en el mismo lugar, porque toma la posición actual.

## Limitaciones
- **Android Auto no muestra PWAs ni páginas web**: la app se usa desde el celular.
- El GPS se lee solo cuando tocas un botón. La app no registra un trazado continuo en segundo plano.
- Si borras los datos de Chrome, se borra la bitácora. Exporta el respaldo al terminar.

## Actualizar
Si modificas `index.html`, cambia `VERSION` en `sw.js` (por ejemplo `bitacora-v2`) para que el celular descargue la versión nueva.
