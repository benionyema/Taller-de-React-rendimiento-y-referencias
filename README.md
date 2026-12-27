Q0 => 
Node: v22.20.0. 
Navegador: Chrome. 
Nombre y grupo: Benedit Onyema Emose, 2ºDAW. 
Repositorio: https://github.com/benionyema/Taller-de-React-rendimiento-y-referencias.git.
Al pulsar «Cambiar padre +1» cambia el estado seconds de App.
Último cálculo (no tiempo de render): 1955.20 ms
-----------------------------------
Laboratorio React: Prueba 1, Protocolo de medición

Productos: 1200
Total catálogo: 544.500€
Último calculo (no tiempo de render): 2221.50 ms

Render App: 1
Cálculo de catálogo: 1
Catálogo: 2220.889892578125 ms
Render Summary: 1
Render ProductList: 1
[Profiler] Summary | mount | 2.40 ms
[Profiler] ProductList | mount | 12.50 ms

Render App: 2
Cálculo de catálogo: 2
Catálogo: 2003.49609375 ms
Render Summary: 2
Render ProductList: 2
[Profiler] Summary | update | 0.80 ms
[Profiler] ProductList | update | 9.30 ms

Render App: 3
Cálculo de catálogo: 3
Catálogo: 1928.860107421875 ms
Render Summary: 3
Render ProductList: 3
[Profiler] Summary | update | 1.00 ms
[Profiler] ProductList | update | 10.00 ms

Render App: 4
Cálculo de catálogo: 4
Catálogo: 1898.173095703125 ms
Render Summary: 4
Render ProductList: 4
[Profiler] Summary | update | 0.90 ms
[Profiler] ProductList | update | 10.60 ms

Render App: 5
Cálculo de catálogo: 5
Catálogo: 1936.263916015625 ms
Render Summary: 5
Render ProductList: 5
[Profiler] Summary | update | 1.00 ms
[Profiler] ProductList | update | 8.30 ms

Render App: 6
Cálculo de catálogo: 6
Catálogo: 1954.94287109375 ms
Render Summary: 6
Render ProductList: 6
[Profiler] Summary | update | 1.30 ms
[Profiler] ProductList | update | 11.90 ms

Q1 =>
Porque al cambiar seconds, React vuelve a ejecutar la función App. La llamada calculate(PRODUCTS, category) está escrita directamente en el cuerpo de App, así que se ejecuta en cada render, aunque category no haya cambiado. En mis mediciones, tras cinco clics, App y calculate subieron 5 ejecuciones cada uno (1 → 6), con una media de 1944,35 ms por cálculo.

Q2 =>
No. Son tres cosas distintas. El cálculo es la ejecución de calculate. El render es la ejecución de las funciones de los componentes, y Summary se ejecutó 5 veces en la fase inicial. El commit es cuando React aplica cambios al DOM, y solo lo hace si el resultado del render es distinto. Como Summary siguió mostrando «Todos» con el mismo texto, React no necesitaba modificar su DOM, aunque la función se hubiera ejecutado.

Q3 =>
a) Un cálculo de 0 ms sí se ejecutó y fue muy rápido. Un cálculo «no ejecutado» no se hizo: en la fase + useMemo no apareció ninguna línea Catálogo nueva tras los clics, porque useMemo reutilizó el resultado.
b) El tiempo de un mismo cálculo varía porque influyen la carga de la CPU, otros procesos y pestañas, el navegador y las optimizaciones internas de JavaScript. En mis datos, la carga inicial fue de 2220,89 ms y los clics rondaron los 1900-2000 ms.
-------------------------------------------------
Laboratorio React: Prueba 2, memo: evitar renders de hijos

Render App: 1
Cálculo de catálogo: 1
Catálogo: 2259.068115234375 ms
Render Summary: 1
Render ProductList: 1
[Profiler] Summary | mount | 0.50 ms
[Profiler] ProductList | mount | 6.50 ms

Render App: 2
Cálculo de catálogo: 2
Catálogo: 1984.718017578125 ms
Render ProductList: 2
[Profiler] Summary | update | 0.10 ms
[Profiler] ProductList | update | 9.40 ms

Render App: 3
Cálculo de catálogo: 3
Catálogo: 1906.5380859375 ms
Render ProductList: 3
[Profiler] Summary | update | 0.00 ms
[Profiler] ProductList | update | 10.60 ms

Render App: 4
Cálculo de catálogo: 4
Catálogo: 1941.718017578125 ms
Render ProductList: 4
[Profiler] Summary | update | 0.00 ms
[Profiler] ProductList | update | 10.10 ms

Render App: 5
Cálculo de catálogo: 5
Catálogo: 1935.551025390625 ms
Render ProductList: 5
[Profiler] Summary | update | 0.00 ms
[Profiler] ProductList | update | 9.50 ms

Render App: 6
Cálculo de catálogo: 6
Catálogo: 1886.623046875 ms
Render ProductList: 6
[Profiler] Summary | update | 0.00 ms
[Profiler] ProductList | update | 9.60 ms


Hipótesis: memo no bastará para evitar que ProductList se ejecute cuando cambie el reloj. memo compara las props con Object.is. items viene de calculate, que usa filter y crea un array nuevo en cada ejecución. onAdd recibe add, una función declarada dentro de App que se crea de nuevo en cada render. Aunque su contenido sea igual, son referencias distintas, así que memo las verá como props cambiadas.

Q4 =>
Expresión	                               Resultado
Object.is("Audio", "Audio")	                 true
Object.is([1, 2], [1, 2])	                 false
Object.is(() => {}, () => {})	             false
Object.is(a, a) (misma variable)	         true

Los valores simples (textos, números) se comparan por su valor. Los arrays y las funciones se comparan por referencia: dos objetos con el mismo contenido son objetos distintos en memoria. Solo es true cuando es literalmente el mismo objeto.

Q5 =>
Summary solo recibe category, un texto que no cambia con el reloj, así que memo ve props iguales y se salta el render. ProductList recibe items y onAdd. items sale de filter, que crea un array nuevo en cada ejecución de calculate, y onAdd recibe add, una función creada de nuevo en cada render de App. Aunque el contenido sea el mismo, son referencias distintas y memo las considera cambiadas.
-----------------------------------------------

Laboratorio React: Prueba 3, useMemo: conservar un resultado

Render App: 1
Cálculo de catálogo: 1
Catálogo: 2359.198974609375 ms
Render Summary: 1
Render ProductList: 1
[Profiler] Summary | mount | 2.10 ms
[Profiler] ProductList | mount | 14.20 ms

Render App: 2
Render ProductList: 2
[Profiler] Summary | update | 0.00 ms
[Profiler] ProductList | update | 11.90 ms

Render App: 3
Render ProductList: 3
[Profiler] Summary | update | 0.00 ms
[Profiler] ProductList | update | 11.60 ms

Render App: 4
Render ProductList: 4
[Profiler] Summary | update | 0.00 ms
[Profiler] ProductList | update | 12.30 ms

Render App: 5
Render ProductList: 5
[Profiler] Summary | update | 0.00 ms
[Profiler] ProductList | update | 8.80 ms

Render App: 6
Render ProductList: 6
[Profiler] Summary | update | 0.00 ms
[Profiler] ProductList | update | 9.90 ms

Render App: 7
Cálculo de catálogo: 2
Catálogo: 3407.5361328125 ms
Render Summary: 2
Render ProductList: 7
[Profiler] Summary | update | 2.30 ms
[Profiler] ProductList | update | 10.70 ms

Q6 =>
memo evita que un componente hijo se ejecute cuando sus props no cambian. useMemo conserva el resultado de un cálculo mientras no cambien sus dependencias. La tarjeta conserva su tiempo cuando cambia el reloj porque se reutiliza el objeto result completo, incluido ms, y no hay un nuevo cálculo. Cuando cambia la categoría, la dependencia cambia, se recalcula y el tiempo de la tarjeta se actualiza.

Q7 =>
Con [], al elegir Audio la tarjeta se quedó en 1200 productos (y el total y la lista no cambiaron), sin ningún cálculo nuevo: los datos quedaron obsoletos porque useMemo no sabía que category había cambiado. Con [category, seconds], cada clic en «Cambiar padre +1» recalculó el catálogo (contador 3 y 4) aunque seconds no se usa en el cálculo, así que se perdió la optimización. En la secuencia Todos → Audio → Hogar → Audio, hubo un cálculo nuevo en cada cambio, incluido el último, porque useMemo solo recuerda el último resultado.
Dependencias definitivas: [category]. Es el único valor reactivo que usa el cálculo. PRODUCTS es una constante externa, y seconds y cart no intervienen.

Q8 =>
Con useMemo, items mantiene la referencia del resultado memorizado. Pero onAdd recibe add, que se declara dentro de App y se crea de nuevo en cada render. memo compara onAdd con Object.is, ve una función distinta y vuelve a ejecutar ProductList. En la Tabla A, fase + useMemo: ProductList 5.
------------------------------
Laboratorio React: Prueba 4, useCallback: conservar una función

Q9 =>
useCallback conserva la referencia de una función mientras sus dependencias no cambien. No ejecuta la función ni memoriza su resultado. Las dependencias de add son [] porque usa setCart(previous => [...previous, id]): React le da el estado anterior, así que no lee cart directamente. id es un parámetro de la llamada y setCart tiene una referencia estable. Con useCallback, ProductList pasó de 5 a 0 ejecuciones tras los cinco clics.

Q10 =>
Experimento A (items={[...result.items]}): calculate siguió en 0, pero ProductList subió a 5. El spread crea un array nuevo en cada render, y memo lo ve como una prop distinta aunque el contenido sea el mismo.
Experimento B (sin memo): calculate 0 y ProductList 5. Sin memo, React ejecuta el hijo siempre que se ejecuta el padre, aunque las props sean estables.
Conclusión: para que ProductList se omita hacen falta las tres piezas a la vez: memo en el hijo, useMemo para items y useCallback para onAdd.

Q11 =>
useCallback tiene un coste: guarda la función en memoria y compara dependencias en cada render. Solo compensa si la función se pasa a un hijo con memo o es dependencia de otro hook. Aplicarlo a todas las funciones añade código y complejidad sin ningún beneficio, y puede ocultar errores de dependencias.

Q16 =>
Inicial → memo: Summary pasó de 5 a 0 ejecuciones, porque su única prop, category, no cambia. ProductList siguió en 5 porque items y onAdd cambian de referencia. calculate siguió en 5 y tardando ~1,9 s, porque memo no evita que App calcule.
memo → + useMemo: calculate pasó de 5 a 0 y desaparecieron los tiempos tras los clics, porque useMemo reutiliza el resultado mientras category no cambie.
+ useMemo → + useCallback: ProductList pasó de 5 a 0, porque add mantiene su referencia y items ya era estable.
Coste inicial que permanece: la primera carga siempre calcula (~2,2-2,4 s) y App se ejecuta 5 veces en todas las fases (el estado seconds sigue cambiando).
Desviaciones: la carga inicial de la fase + useCallback fue de 3994 ms, casi el doble que en las otras. Con el mismo código y el mismo límite de iteraciones, lo atribuyo a la carga del equipo en ese momento y no a la optimización. También hubo carga inicial de 4503 ms en una prueba previa y clics de ~3000 ms en otra.