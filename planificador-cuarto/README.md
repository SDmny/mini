# Planificador de cuarto

Mini app (un solo `index.html`, sin dependencias) para acomodar muebles en una cuadrícula a escala.

Ábrela con doble clic en `index.html` o en cualquier navegador.

## Qué hace
- **Mueble (M):** arrastra para dibujar un mueble. En el panel derecho le pones nombre, medidas en cm, color y redondeo de esquinas (al máximo queda círculo si es cuadrado, o cápsula si es alargado).
- **Mover (V):** arrastra para mover (con Shift se queda en horizontal o vertical), los cuadritos azules cambian el tamaño. Doble clic para renombrar, el círculo de arriba lo gira libremente (Shift = de 15° en 15°; también `[` y `]` o el campo Ángulo), `R` gira 90°, Shift en una esquina conserva la proporción, `Ctrl+D` duplica, `Supr` borra, flechas para mover fino.
- **Forma del cuarto (C):** arrastra esquinas, haz clic en una pared para agregar una esquina, doble clic o clic derecho en una esquina para quitarla. “Dibujar forma nueva” permite trazar un contorno irregular punto por punto (Shift = líneas rectas).
- **Varias habitaciones:** “Agregar habitación” dibuja otra; cada una tiene su nombre, que se muestra como una etiqueta pequeña en el plano. Haz clic dentro de una habitación (o en la lista) para editarla; un mueble debe quedar dentro de alguna.
- **Medio azulejo (H):** clic en un azulejo para marcarlo a medias (1 clic = mitad vertical, 2 = horizontal, 3 = ambas, 4 = quitar). El imán también se pega a esa línea central, solo en ese azulejo; el resto de la cuadrícula no cambia. Útil si usas la cuadrícula como azulejos (cambia el tamaño del cuadro).
- **Límite (L):** traza límites rectos o curvos que marcan hasta dónde puedes usar (puerta, ventana, clóset…). Sus extremos se pegan a las paredes. Para curvarlo, selecciónalo y arrastra el punto del centro.
- Los muebles que se salen del cuarto, cruzan un límite o chocan con otro se marcan en rojo.
- Medidas de cada pared y área del cuarto en m².
- Imán a la cuadrícula, a las paredes y a los límites; al mover un mueble se ajusta el borde que quede más cerca, no solo la esquina superior izquierda (desactívalo o mantén `Alt` para mover libre). Tamaño del cuadro configurable.
- Deshacer/rehacer, guardado automático en el navegador, exportar/importar JSON y guardar como PNG.
- Ayuda desplegable: botón "?" en la esquina inferior izquierda.
- Rueda del mouse = zoom; espacio o clic central + arrastrar = mover la vista.
