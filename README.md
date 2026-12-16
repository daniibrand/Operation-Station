# Planta en marcha

Juego de simulación en estilo 16 bits para aprender a operar una planta compresora de gas. Incluye dos plantas: PC Tratayén y PC Salliqueló.

## Aviso

Aplicación con fines educativos. Se usaron como referencia modelos reales de plantas compresoras para garantizar el rigor técnico del desarrollo. No está conectada a ningún sistema de operación, no muestra datos en tiempo real y no reemplaza los procedimientos, la capacitación ni las habilitaciones de planta.

## Cómo se juega

Abrí `index.html` en el navegador. No necesita instalación ni servidor. Las fuentes se cargan de Google Fonts; sin conexión se usa una fuente del sistema.

- **Modo guiado:** el operador indica la próxima maniobra y la válvula correspondiente titila.
- **Modo examen:** sin ayuda ni secuencia a la vista.

Se gana al llevar el TC a la carga de servicio, con el by-pass cerrado, y sostener la planta estable durante 8 segundos.

## Secuencia

1. Habilitar PM 1001, 1002 y 1090 (solo Tratayén).
2. Barrer y presurizar el colector de succión.
3. Barrer y presurizar los separadores.
4. Barrer y presurizar el colector de descarga.
5. Abrir el reciclo de planta.
6. Habilitar los separadores.
7. Barrer y presurizar el TC.
8. Abrir entrada y salida de planta.
9. Abrir entrada y salida del TC.
10. Arrancar el TC y encender los aeroenfriadores.
11. Cerrar el reciclo de planta.
12. Cerrar el by-pass de planta.
13. Aumentar la carga del TC.

## Reglas de operación

| Tema | Criterio en el juego |
|---|---|
| Barrido | Venteo abierto primero, después la válvula de presurización. Unos 5 kg/cm² durante 5 minutos de planta (11 s de juego) |
| Orden de la succión | Primero el colector, con `VT-SUC` antes de los separadores. Después los separadores, con `VT-FIL` a la salida y gas por sus válvulas de presurización |
| Presurización | Se cierra el venteo de a poco (100%, 50%, cerrado) hasta quedar solo presurizando |
| Sin barrer | El aire atrapado calienta la cañería y termina en explosión |
| Válvulas principales | Diferencial máximo de 2 kg/cm². Más de 2 quita 1 corazón, más de 20 quita 2 |
| Entrada y salida de planta | No abren hasta que toda la planta esté barrida y presurizada |
| Permisivos del TC | Entrada y salida de planta abiertas, válvulas del TC abiertas, venteos cerrados, al menos un separador habilitado, tramos barridos y presurizados |
| ASV | Automática: empieza abierta, cierra conforme hay caudal y abre si falta |
| Reciclo de planta | Abierto para ecualizar en el arranque. La carga no sube hasta cerrarlo |

En planta, presurizar 20 kg/cm² lleva unas 2 horas. En el juego está acelerado.

## Dónde ajustar valores

Todo está en `index.html`:

- `PLANTS`: presiones, caudales, temperaturas, carga y tags de cada planta.
- `V`: válvulas, velocidad de apertura y posición en el esquema.
- `SEC`: tramos de barrido y presurización.
- `STEPS`: secuencia del modo guiado.
- `step()`: modelo físico, protecciones y daños.

Los tags `VT-SUC`, `VT-FIL`, `VT-TC` y `VT-DES`, los tiempos y los umbrales de daño son propios del juego.
