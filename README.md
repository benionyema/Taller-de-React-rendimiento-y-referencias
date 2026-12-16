Último cálculo (no tiempo de render): 1955.20 ms
Equipo: Acer (Intel celeron)
Navegador: Chrome

Laboratorio React: Prueba 1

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
-------------------------------------------------
Laboratorio React: Prueba 2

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