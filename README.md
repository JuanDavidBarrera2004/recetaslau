# RecetasLau

El recetario de Lau: escribe tus recetas, cocina paso a paso y arma tu lista de compras.

## Descargar

- **Android:** [Descargar RecetasLau.apk](https://github.com/JuanDavidBarrera2004/recetaslau/releases/latest/download/RecetasLau.apk). Ábrelo en el celular y toca *Instalar*.
- **iPhone:** abre [juandavidbarrera2004.github.io/recetaslau](https://juandavidbarrera2004.github.io/recetaslau/) en Safari → *Compartir* → *Agregar a pantalla de inicio*.
- **Página de descarga con instrucciones:** [juandavidbarrera2004.github.io/recetaslau/descargar.html](https://juandavidbarrera2004.github.io/recetaslau/descargar.html)

## Qué trae

- Recetas con foto, ingredientes, pasos, tiempo, porciones y notas
- Las 25 fichas técnicas y salsas madres de Lau ya cargadas
- Porciones que recalculan las cantidades
- Modo cocina paso a paso
- Lista de compras
- Copia de seguridad (exportar e importar)
- Funciona sin internet; los datos se guardan solo en el celular

## Cómo se actualiza

Cada cambio que se sube a la rama `main` hace que GitHub Actions:

1. compile la app de Android y publique `RecetasLau.apk` en [Releases](https://github.com/JuanDavidBarrera2004/recetaslau/releases);
2. actualice la versión web en GitHub Pages.

La app está en `www/index.html`. Las recetas de Lau están en `data/recetas-lau.py` (ejecútalo para regenerarlas dentro de la app).
