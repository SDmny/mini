# Planificador de cuarto

Mini app (un solo `index.html`, sin dependencias) para acomodar muebles en una cuadrícula a escala.

Ábrela con doble clic en `index.html` o en cualquier navegador.

## Qué hace
- **Mueble (M):** arrastra para dibujar rectángulos. Ponles nombre, medidas exactas en cm y color en el panel derecho.
- **Mover (V):** arrastra para mover, los cuadritos azules cambian el tamaño. Doble clic para renombrar, `R` gira 90°, `Ctrl+D` duplica, `Supr` borra, flechas para mover fino.
- **Forma del cuarto (C):** arrastra esquinas, haz clic en una pared para agregar una esquina, doble clic o clic derecho en una esquina para quitarla. “Dibujar forma nueva” permite trazar un contorno irregular punto por punto (Shift = líneas rectas).
- **Línea límite (L):** traza líneas que marcan hasta dónde puedes usar (puerta, ventana, clóset…).
- Los muebles que se salen del cuarto, cruzan una línea límite o chocan con otro se marcan en rojo.
- Medidas de cada pared y área del cuarto en m².
- Imán a la cuadrícula (desactívalo o mantén `Alt` para mover libre). Tamaño del cuadro configurable.
- Deshacer/rehacer, guardado automático en el navegador, exportar/importar JSON y guardar como PNG.
- Rueda del mouse = zoom; espacio o clic central + arrastrar = mover la vista.
