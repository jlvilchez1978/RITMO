# Ritmo · menú y seguimiento

Aplicación web estática en español, pensada para móvil. Incluye un botón que genera un menú mensual rotativo, además del menú semanal inspirado en el PDF adjunto, registro diario de peso y tensión, resumen semanal, gráfica, copia de seguridad JSON y funcionamiento sin conexión tras la primera visita.

## Abrir en el ordenador

Abre `index.html` en un navegador. Para probar la instalación PWA o el modo sin conexión, sirve esta carpeta desde un servidor local (por ejemplo, `npx serve .`) o publícala en GitHub Pages.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub y sube estos archivos a la rama principal.
2. En **Settings → Pages**, elige **Deploy from a branch**, la rama principal y la carpeta `/ (root)`.
3. Guarda y abre la URL que GitHub Pages indique. En el móvil, abre esa URL en el navegador y selecciona **Añadir a pantalla de inicio** o **Instalar aplicación**.

Al ser una web estática, no necesita servidor de datos. Cada navegador conserva el perfil y los registros en almacenamiento local. Completa tus datos personales en Mi progreso; no están escritos en los archivos del proyecto. En el móvil, **Guardar CSV en Drive** abre el menú de compartir del dispositivo para que elijas Drive (si está disponible). Si no hay menú de compartir, descarga el CSV y abre Google Drive para subirlo desde Descargas. **Descargar CSV** guarda el archivo para abrirlo en Sheets o subirlo manualmente. También puedes usar **Copia JSON** y **Importar** para una copia completa/restauración. GitHub Pages aloja la aplicación, pero no sincroniza registros entre dispositivos.

## Privacidad y salud

Los datos de salud se guardan en el almacenamiento local del navegador y no se envían a un servidor. No incluyas datos identificativos en la nota. Borrar datos del navegador puede eliminar registros; exporta una copia para conservarlos.

El menú semanal y mensual sigue tus preferencias de desayuno, comida y cena, y se ha adaptado para limitar sal y grasas saturadas. La cerveza aporta calorías: el tercio de cerveza se estima en unas 150 kcal según el Ministerio de Sanidad. La aplicación no plantea un cupo de alcohol como meta; consulta a tu profesional sanitario antes de beber si tienes hipertensión. El menú del documento se ha adaptado como sugerencia general. El PDF no especifica todas las cantidades, así que la aplicación no presenta calorías exactas ni una meta calórica individual. La aplicación no diagnostica ni ajusta tratamiento. Si tienes hipertensión diagnosticada, acuerda alimentación, raciones, objetivos de peso y control de tensión con tu equipo sanitario. No cambies la medicación por los datos de esta aplicación.

Si una lectura es de 180 mmHg o más de sistólica o 120 mmHg o más de diastólica, espera al menos un minuto y repítela. Si sigue así, contacta de inmediato con un profesional sanitario; si además tienes dolor torácico, dificultad para respirar, debilidad, cambios de visión o dificultad al hablar, llama al 112. Orientación de la [American Heart Association](https://www.heart.org/en/health-topics/high-blood-pressure/understanding-blood-pressure-readings/when-to-call-911-for-high-blood-pressure).


La guía de alcohol distingue calorías de riesgo sanitario: reducir alcohol es especialmente importante con tensión alta. La app muestra una estimación por cerveza, no un cupo recomendado. Consulta con tu profesional sanitario qué hacer según tu hipertensión y medicación.


En el menú semanal puedes intercambiar las fichas arrastrándolas o usando **Mover** y eligiendo otra ficha. El orden se conserva en ese navegador; **Restablecer orden** recupera los días originales.
