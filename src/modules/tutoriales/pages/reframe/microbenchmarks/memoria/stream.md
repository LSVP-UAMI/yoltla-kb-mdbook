# STREAM


## Descripción

STREAM es un benchmark sintético simple que mide el ancho de banda de memoria sostenible 
(en MB/s) y la tasa de cálculo correspondiente para núcleos vectoriales simples.

STREAM está diseñado específicamente para trabajar con conjuntos de datos mucho más 
grandes que el caché disponible en cualquier sistema dado, por lo que los resultados 
son (presumiblemente) más indicativos del rendimiento de aplicaciones de estilo vectorial 
muy grandes.

STREAM mide el rendimiento de cuatro operaciones de vectores largos. Estas operaciones son:

      ------------------------------------------
                                  per iteration:
      name    kernel               bytes  FLOPS
      ------------------------------------------
      COPY:   a(i) = b(i)            16     0
      SCALE:  a(i) = q*b(i)          16     1
      SUM:    a(i) = b(i) + c(i)     24     1
      TRIAD:  a(i) = b(i) + q*c(i)   24     2
      ------------------------------------------

Cada una de estas operaciones agrega información independiente a los resultados:

- **`COPY:`** Mide las tasas de transferencia en ausencia de aritmética.

- **`SCALE:`** Agrega una operación aritmética simple.

- **`SUM:`** Agrega un tercer operando para permitir que se prueben múltiples puertos de 
carga/almacenamiento en máquinas vectoriales.

- **`TRIAD:`** Permite operaciones de multiplicación encadenada/superpuesta/fusionada y de suma.

Para obtener más información, visite el sitio oficial de [STREAM](https://www.cs.virginia.edu/stream/).


## Compilación

1.  Descargue el [código fuente](https://www.cs.virginia.edu/stream/FTP/Code/) del benchmark STREAM:

    ```bash
    [t.800@yoltla Descargas]$ wget https://www.cs.virginia.edu/stream/FTP/Code/stream.c
    --2022-08-07 20:15:23--  https://www.cs.virginia.edu/stream/FTP/Code/stream.c
    Resolving www.cs.virginia.edu... 128.143.67.11
    Connecting to www.cs.virginia.edu|128.143.67.11|:443... connected.
    HTTP request sent, awaiting response... 200 OK
    Length: 19967 (19K) [text/plain]
    Saving to: “stream.c”

    100%[===================================================================================================>] 19,967      --.-K/s   in 0.06s

    2022-08-07 20:15:24 (322 KB/s) - “stream.c” saved [19967/19967]
    ```

2.  Cargue el módulo de GCC:

    ```bash
    [t.800@yoltla Descargas]$ module load gcc/7.2.0
    ```

3.  Compile el archivo fuente:

    ```bash
    [t.800@yoltla Descargas]$ gcc -O -fopenmp -D_OPENMP stream.c -o ./stream
    <command-line>:0:0: warning: "_OPENMP" redefined
    <built-in>: note: this is the location of the previous definition
    ```

```admonish note title=" "
Para compilar STREAM, siga el siguiente formato:
    
        gcc <opciones> stream.c -o stream
    
| **Opción** | **Descripción** |
|------------|-----------------|
| -O         | Compila el código con optimizaciones.<br> Se recomienta utilizar siempre esta opción. |
| -fopenmp   | Habilita el manejo de directivas OpenMP. |
| -D_OPENMP  | Activa una combinación de MPI y OpenMP para la paralelización. |
| -DSTREAM_ARRAY_SIZE=# | Define el tamaño de la matriz.<br> El valor por defecto es 10,000,000. |
| -DNTIMES=# | Define el número de veces que se ejecutará cada kernel.<br> Se informa el mejor resultado.<br> El valor por defecto es 10. |
| -DOFFSET=# | Modifica el valor de la variable `OFFSET`.<br> Cambia la alineación relativa de las matrices.<br> El valor por defecto es 0.|

En el archivo fuente *stream.c* puede encontrar más información acerca de estas opciones.
```


## Ejecución

1.  Modifique la variable de entorno `OMP_NUM_THREADS`:

    ```bash
    [t.800@yoltla Descargas]$ export OMP_NUM_THREADS=2
    ```

2.  Ejecute el benchmark:

    ```bash
    [t.800@yoltla Descargas]$ ./stream
    ```


## Salida

A continuación se presenta la salida de una ejecución de STREAM:

```bash
-------------------------------------------------------------
STREAM version $Revision: 5.10 $                                 (1)   
-------------------------------------------------------------
This system uses 8 bytes per array element.
-------------------------------------------------------------
Array size = 10000000 (elements), Offset = 0 (elements)          (2)
Memory per array = 76.3 MiB (= 0.1 GiB).                         (3)
Total memory required = 228.9 MiB (= 0.2 GiB).                   (4) 
Each kernel will be executed 10 times.                           (5) 
 The *best* time for each kernel (excluding the first iteration)
 will be used to compute the reported bandwidth.
-------------------------------------------------------------
Number of Threads requested = 2                                  (6)
Number of Threads counted = 2                                    (7)
-------------------------------------------------------------
Your clock granularity/precision appears to be 1 microseconds.
Each test below will take on the order of 10450 microseconds.
   (= 10450 clock ticks)
Increase the size of the arrays if this shows that
you are not getting at least 20 clock ticks per test.
-------------------------------------------------------------
WARNING -- The above is only a rough guideline.
For best results, please be sure you know the
precision of your system timer.
-------------------------------------------------------------
Function    Best Rate MB/s  Avg time     Min time     Max time   (8)
Copy:           11685.7     0.013965     0.013692     0.014497
Scale:          11448.9     0.014272     0.013975     0.014857
Add:            12223.7     0.020035     0.019634     0.020522
Triad:          12459.1     0.019429     0.019263     0.019739
-------------------------------------------------------------
Solution Validates: avg error less than 1.000000e-13 on all three arrays
-------------------------------------------------------------
```

1. Versión del benchmark

2. Tamaño de la matriz / Offset

3. Memoria utilizada por matriz

4. Memoria total utilizada

5. Número de veces que se ejecutará cada kernel

6. Número de subprocesos solicitados

7. Número de subprocesos contados

8. Resultados del benchmark

    - Función
    - Mejor velocidad MB/s
    - Tiempo promedio
    - Tiempo mínimo
    - Tiempo máximo


## Nodos de cómputo

{{#include ../../../../partials/reframe/nodos_computo.md}}


## Pruebas

La regla general para STREAM es que cada matriz debe tener al menos 4 veces el tamaño 
de la suma de todos los cachés de último nivel utilizados en la ejecución, o 1 millón 
de elementos, lo que sea mayor.

Para cada tipo de nodo se determinó un tamaño de matriz que cumpliera la condición antes 
mencionada. En las siguientas tablas se da un resumen de las pruebas realizadas:

<span style="color: #990819;">*Tabla 1. Pruebas en los nodos NC*</span>

| **Nodo** | **Tamaño de la matriz** | **Número de iteraciones** | **Número de subprocesos** |
|:--------:|:-----------------------:|:-------------------------:|:-------------------------:|
| nc1             | 40000000        | 20              | 20              |
| nc20            | 40000000        | 20              | 20              |
| nc26            | 40000000        | 20              | 20              |
| nc39            | 40000000        | 20              | 20              |
| nc41            | 40000000        | 20              | 20              |
| nc56            | 40000000        | 20              | 20              |
| nc61            | 40000000        | 20              | 20              |
| nc80            | 40000000        | 20              | 20              |
| nc81            | 40000000        | 20              | 20              |
| nc100           | 40000000        | 20              | 20              |
| nc102           | 40000000        | 20              | 20              |
| nc120           | 40000000        | 20              | 20              |
| nc121           | 40000000        | 20              | 20              |
| nc136           | 40000000        | 20              | 20              |
| nc141           | 40000000        | 20              | 20              |
| nc156           | 40000000        | 20              | 20              |

<span style="color: #990819;">*Tabla 2. Pruebas en los nodos TTv1*</span>

| **Nodo** | **Tamaño de la matriz** | **Número de iteraciones** | **Número de subprocesos** |
|:--------:|:-----------------------:|:-------------------------:|:-------------------------:|
| tt1             | 40000000        | 20              | 20              |
| tt9             | 40000000        | 20              | 20              |
| tt17            | 40000000        | 20              | 20              |
| tt25            | 40000000        | 20              | 20              |
| tt33            | 40000000        | 20              | 20              |
| tt41            | 40000000        | 20              | 20              |
| tt49            | 40000000        | 20              | 20              |
| tt58            | 40000000        | 20              | 20              |

<span style="color: #990819;">*Tabla 3. Pruebas en los nodos TTv2*</span>

| **Nodo** | **Tamaño de la matriz** | **Número de iteraciones** | **Número de subprocesos** |
|:--------:|:-----------------------:|:-------------------------:|:-------------------------:|
| tt60            | 60000000        | 20              | 20              |
| tt65            | 60000000        | 20              | 20              |
| tt74            | 60000000        | 20              | 20              |
| tt87            | 60000000        | 20              | 20              |
| tt92            | 60000000        | 20              | 20              |

```admonish note title=" "
Los nodos no fueron seleccionados bajo ningún criterio en particular, salvo su disponibilidad en el cluster, y con el objetivo de obtener una muestra representativa de cada tipo de nodo.
```


## Scripts


### Estructura de directorios

Dentro de la carpeta raíz *stream* existen tres subdirectorios, uno por cada tipo de 
nodo en el cluster Yoltla:

    stream/
    ├── nc
    │   ├── logs
    │   ├── src
    │   │   └── stream.c
    │   └── stream_nc.py
    ├── ttv1
    │   ├── logs
    │   ├── src
    │   │   └── stream.c
    │   └── stream_ttv1.py
    └── ttv2
        ├── logs
        ├── src
        │   └── stream.c
        └── stream_ttv2.py

Cada uno de estos directorios alberga una prueba de ReFrame.

```admonish note title=" "
La versión de STREAM utilizada en estos scripts es la 5.10.
```


### Lanzar pruebas


#### Individualmente

Para lanzar pruebas de forma individual, ubíquese dentro del directorio de la prueba 
de interés, y ejecute el comando:

```bash
reframe -c <nombre_script> -r
```

Por ejemplo, para lanzar la prueba de los nodos NC, ejecute el comando:

```bash
[t.800@yoltla nc]$ reframe -c stream_nc.py -r
```


#### Etiquetas

Utilizando etiquetas puede lanzar múltiples pruebas con un solo comando. Para lanzar todas las pruebas, siga los siguientes pasos:

1.  Ubíquese en el directorio raíz *stream*:

    ```
    [t.800@yoltla stream]$
    ```

2.  Cree el directorio *logs*:

    ```bash
    [t.800@yoltla stream]$ mkdir logs
    ```

3.  Ejecute el comando:

    ```bash
    [t.800@yoltla stream]$ reframe -c . -R -t stream -r
    ```

```admonish warning title=" "
Si no crea el directorio *logs* obtendrá el siguiente mensaje:

    /LUSTRE/home/uam/.../t.800/spack_scope/deps/linux-centos6-ivybridge/gcc-7.2.0/reframe-3.9.2-gqmjpwbafkinwklzww777oktqutklrfn/bin/reframe: failed to load configuration: [Errno 2] No such file or directory: '/LUSTRE/home/uam/.../t.800/.../stream/logs/rfm.out'
    /LUSTRE/home/uam/.../t.800/spack_scope/deps/linux-centos6-ivybridge/gcc-7.2.0/reframe-3.9.2-gqmjpwbafkinwklzww777oktqutklrfn/bin/reframe: Log file(s) saved in '/tmp/rfm-0mlxw3yi.log'
```


## Resultados


### Nodos NC

<span style="color: #990819;">*Tabla 4. Resultados de las pruebas de Copy y Scale en los nodos NC*</span>

<div class="tabla-scroll">
<table style="text-align: center;">
<thead>

<tr>
<th rowspan="2">No. de<br>ejecuciones</th>
<th rowspan="2">Nodo</th>
<th colspan="4">Copy</th>
<th colspan="4">Scale</th>
</tr>

<tr>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
</tr>

</thead>
<tbody>

<tr>
<td>5</td><td>nc1</td><td>51494.16</td><td>49417.40</td><td>52352.10</td><td>1121.09</td><td>50078.68</td><td>48583.80</td><td>50677.80</td><td>768.16</td>
</tr>

<tr>
<td>5</td><td>nc20</td><td>51272.16</td><td>49272.30</td><td>52236.00</td><td>1056.69</td><td>49797.52</td><td>48484.70</td><td>50334.80</td><td>665.71</td>
</tr>

<tr>
<td>5</td><td>nc26</td><td>51856.30</td><td>50436.90</td><td>52309.30</td><td>719.01</td><td>50355.44</td><td>49379.20</td><td>50906.60</td><td>517.22</td>
</tr>

<tr>
<td>5</td><td>nc39</td><td>51810.88</td><td>50114.00</td><td>52827.10</td><td>917.96</td><td>50478.18</td><td>50039.20</td><td>50838.10</td><td>285.32</td>
</tr>

<tr>
<td>5</td><td>nc41</td><td>51949.84</td><td>51434.30</td><td>52648.90</td><td>476.98</td><td>50615.94</td><td>50184.20</td><td>50983.90</td><td>263.06</td>
</tr>

<tr>
<td>5</td><td>nc56</td><td>51983.16</td><td>50854.50</td><td>52658.20</td><td>605.07</td><td>50524.30</td><td>49635.80</td><td>51158.80</td><td>526.92</td>
</tr>

<tr>
<td>5</td><td>nc61</td><td>50638.14</td><td>48246.80</td><td>52036.50</td><td>1436.15</td><td>49347.26</td><td>47270.60</td><td>50761.20</td><td>1418.52</td>
</tr>

<tr>
<td>5</td><td>nc80</td><td>51733.72</td><td>49712.10</td><td>52666.40</td><td>1049.02</td><td>50130.96</td><td>49000.70</td><td>51012.00</td><td>667.47</td>
</tr>

<tr>
<td>5</td><td>nc81</td><td>59335.10</td><td>56637.90</td><td>60918.10</td><td>1447.47</td><td>59086.56</td><td>57823.80</td><td>59969.50</td><td>777.70</td>
</tr>

<tr>
<td>5</td><td>nc100</td><td>52222.86</td><td>51804.50</td><td>52540.70</td><td>238.98</td><td>50565.86</td><td>50409.50</td><td>50955.90</td><td>206.21</td>
</tr>

<tr>
<td>5</td><td>nc102</td><td>51754.68</td><td>48706.40</td><td>52913.50</td><td>1548.48</td><td>50031.64</td><td>47747.30</td><td>51175.40</td><td>1193.58</td>
</tr>

<tr>
<td>5</td><td>nc120</td><td>60118.82</td><td>59930.70</td><td>60286.00</td><td>122.53</td><td>60445.30</td><td>59976.20</td><td>61456.40</td><td>542.99</td>
</tr>

<tr>
<td>5</td><td>nc121</td><td>59760.54</td><td>57235.70</td><td>61209.80</td><td>1343.50</td><td>60027.98</td><td>58483.90</td><td>61033.00</td><td>885.15</td>
</tr>

<tr>
<td>5</td><td>nc136</td><td>60045.28</td><td>59380.50</td><td>60485.70</td><td>429.80</td><td>60472.38</td><td>60043.30</td><td>61062.20</td><td>344.31</td>
</tr>

<tr>
<td>5</td><td>nc141</td><td>60056.14</td><td>59248.10</td><td>60543.00</td><td>436.02</td><td>60596.66</td><td>60167.10</td><td>61051.10</td><td>348.98</td>
</tr>

<tr>
<td>5</td><td>nc156</td><td>60075.68</td><td>58969.60</td><td>60864.20</td><td>640.02</td><td>60264.42</td><td>59435.70</td><td>60992.80</td><td>498.72</td>
</tr>

</tbody>
</table>
</div>

\
<span style="color: #990819;">*Tabla 5. Resultados de las pruebas de Add y Triad en los nodos NC*</span>

<div class="tabla-scroll">
<table style="text-align: center;">
<thead>

<tr>
<th rowspan="2">No. de<br>ejecuciones</th>
<th rowspan="2">Nodo</th>
<th colspan="4">Add</th>
<th colspan="4">Triad</th>
</tr>

<tr>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
</tr>

</thead>
<tbody>

<tr>
<td>5</td><td>nc1</td><td>57490.50</td><td>54750.70</td><td>58415.60</td><td>1383.32</td><td>58051.78</td><td>55312.50</td><td>58812.40</td><td>1371.71</td>
</tr>

<tr>
<td>5</td><td>nc20</td><td>57233.14</td><td>53652.00</td><td>58539.60</td><td>1819.34</td><td>57626.12</td><td>54106.20</td><td>59084.20</td><td>1791.66</td>
</tr>

<tr>
<td>5</td><td>nc26</td><td>57921.04</td><td>56663.80</td><td>58390.20</td><td>647.02</td><td>58361.62</td><td>57143.10</td><td>58815.80</td><td>615.91</td>
</tr>

<tr>
<td>5</td><td>nc39</td><td>57945.96</td><td>56700.50</td><td>58596.70</td><td>651.03</td><td>58490.48</td><td>57825.10</td><td>59084.20</td><td>506.89</td>
</tr>

<tr>
<td>5</td><td>nc41</td><td>58033.72</td><td>57599.20</td><td>58316.70</td><td>240.44</td><td>58606.52</td><td>58443.60</td><td>58740.30</td><td>129.41</td>
</tr>

<tr>
<td>5</td><td>nc56</td><td>58105.14</td><td>57145.50</td><td>58601.00</td><td>504.33</td><td>58595.48</td><td>58425.80</td><td>58751.50</td><td>134.36</td>
</tr>

<tr>
<td>5</td><td>nc61</td><td>56662.62</td><td>53923.60</td><td>58298.90</td><td>1658.05</td><td>57114.44</td><td>54234.50</td><td>58464.80</td><td>1662.36</td>
</tr>

<tr>
<td>5</td><td>nc80</td><td>57397.56</td><td>54631.90</td><td>58287.10</td><td>1391.67</td><td>58016.82</td><td>55334.60</td><td>58798.70</td><td>1342.72</td>
</tr>

<tr>
<td>5</td><td>nc81</td><td>67367.90</td><td>63902.00</td><td>68679.30</td><td>1759.11</td><td>67969.00</td><td>64808.20</td><td>69259.40</td><td>1602.64</td>
</tr>

<tr>
<td>5</td><td>nc100</td><td>57950.18</td><td>57601.70</td><td>58255.90</td><td>214.24</td><td>58267.92</td><td>57810.10</td><td>58848.50</td><td>361.56</td>
</tr>

<tr>
<td>5</td><td>nc102</td><td>57629.76</td><td>54608.10</td><td>59029.70</td><td>1553.21</td><td>58034.74</td><td>54570.40</td><td>59124.10</td><td>1738.67</td>
</tr>

<tr>
<td>5</td><td>nc120</td><td>68542.08</td><td>68114.70</td><td>68955.70</td><td>358.06</td><td>68747.66</td><td>68119.30</td><td>69692.10</td><td>602.31</td>
</tr>

<tr>
<td>5</td><td>nc121</td><td>68027.12</td><td>65767.20</td><td>69304.70</td><td>1203.59</td><td>68361.44</td><td>65636.40</td><td>70062.00</td><td>1468.55</td>
</tr>

<tr>
<td>5</td><td>nc136</td><td>68411.12</td><td>67882.70</td><td>69034.90</td><td>372.90</td><td>69074.96</td><td>68318.10</td><td>69616.20</td><td>460.26</td>
</tr>

<tr>
<td>5</td><td>nc141</td><td>68163.58</td><td>67719.50</td><td>68424.90</td><td>250.67</td><td>68872.46</td><td>68420.30</td><td>69711.40</td><td>442.25</td>
</tr>

<tr>
<td>5</td><td>nc156</td><td>68457.28</td><td>67738.80</td><td>69069.30</td><td>474.93</td><td>68931.18</td><td>68502.90</td><td>69777.90</td><td>477.55</td>
</tr>

</tbody>
</table>
</div>


\
<span style="color: #1285E3;">Resultados del benchmark STREAM en los nodos NC</span>

![Resultados del benchmark STREAM en los nodos NC](../../../../images/Reframe/microBenchmarks/memoria/stream/nc.png)

<span style="color: #990819;">*Figura 1. Resultados del benchmark STREAM en los nodos NC*</span>


### Nodos TTv1

<span style="color: #990819;">*Tabla 6. Resultados de las pruebas de Copy y Scale en los nodos TTv1*</span>

<div class="tabla-scroll">
<table style="text-align: center;">
<thead>

<tr>
<th rowspan="2">No. de<br>ejecuciones</th>
<th rowspan="2">Nodo</th>
<th colspan="4">Copy</th>
<th colspan="4">Scale</th>
</tr>

<tr>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
</tr>

</thead>
<tbody>

<tr>
<td>5</td><td>tt1</td><td>69020.66</td><td>68238.20</td><td>69481.70</td><td>436.14</td><td>67902.60</td><td>67204.60</td><td>68921.50</td><td>590.30</td>
</tr>

<tr>
<td>5</td><td>tt9</td><td>74144.92</td><td>73429.30</td><td>74625.50</td><td>434.38</td><td>72630.18</td><td>72088.40</td><td>73069.50</td><td>331.26</td>
</tr>

<tr>
<td>5</td><td>tt17</td><td>73750.06</td><td>73487.60</td><td>74410.40</td><td>347.35</td><td>72575.46</td><td>72381.90</td><td>72760.50</td><td>128.00</td>
</tr>

<tr>
<td>5</td><td>tt25</td><td>74410.62</td><td>74186.20</td><td>74565.40</td><td>133.49</td><td>72823.02</td><td>72208.60</td><td>73387.10</td><td>488.75</td>
</tr>

<tr>
<td>5</td><td>tt33</td><td>73738.58</td><td>73193.00</td><td>74408.30</td><td>448.38</td><td>71758.38</td><td>71088.00</td><td>72877.10</td><td>661.77</td>
</tr>

<tr>
<td>5</td><td>tt41</td><td>69618.58</td><td>68020.30</td><td>70267.40</td><td>816.66</td><td>68524.82</td><td>67461.30</td><td>69145.20</td><td>571.74</td>
</tr>

<tr>
<td>5</td><td>tt49</td><td>73355.20</td><td>72007.20</td><td>74323.90</td><td>973.41</td><td>71528.00</td><td>69597.00</td><td>73445.40</td><td>1542.33</td>
</tr>

<tr>
<td>5</td><td>tt58</td><td>73879.80</td><td>71436.10</td><td>75011.30</td><td>1291.25</td><td>72499.12</td><td>70499.90</td><td>73479.50</td><td>1042.12</td>
</tr>

</tbody>
</table>
</div>

\
<span style="color: #990819;">*Tabla7. Resultados de las pruebas de Add y Triad en los nodos TTv1*</span>

<div class="tabla-scroll">
<table style="text-align: center;">
<thead>

<tr>
<th rowspan="2">No. de<br>ejecuciones</th>
<th rowspan="2">Nodo</th>
<th colspan="4">Add</th>
<th colspan="4">Triad</th>
</tr>

<tr>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
</tr>

</thead>
<tbody>

<tr>
<td>5</td><td>tt1</td><td>76139.22</td><td>75502.20</td><td>76732.40</td><td>389.96</td><td>76964.54</td><td>76238.40</td><td>77657.30</td><td>590.23</td>
</tr>

<tr>
<td>5</td><td>tt9</td><td>81575.40</td><td>81142.50</td><td>81861.70</td><td>274.96</td><td>82400.10</td><td>81667.40</td><td>82865.80</td><td>404.02</td>
</tr>

<tr>
<td>5</td><td>tt17</td><td>81184.58</td><td>80971.10</td><td>81370.40</td><td>145.77</td><td>82139.42</td><td>81500.50</td><td>82816.40</td><td>483.25</td>
</tr>

<tr>
<td>5</td><td>tt25</td><td>81500.48</td><td>81067.30</td><td>81953.30</td><td>285.10</td><td>81897.22</td><td>80977.60</td><td>82908.50</td><td>694.73</td>
</tr>

<tr>
<td>5</td><td>tt33</td><td>80889.90</td><td>80301.00</td><td>81446.10</td><td>467.81</td><td>81338.44</td><td>80361.90</td><td>82197.60</td><td>762.69</td>
</tr>

<tr>
<td>5</td><td>tt41</td><td>77164.08</td><td>76371.40</td><td>77607.90</td><td>423.30</td><td>77110.74</td><td>73750.10</td><td>78347.90</td><td>1695.26</td>
</tr>

<tr>
<td>5</td><td>tt49</td><td>80593.88</td><td>78837.20</td><td>81472.50</td><td>990.77</td><td>81267.78</td><td>79947.00</td><td>82318.60</td><td>999.99</td>
</tr>

<tr>
<td>5</td><td>tt58</td><td>81380.86</td><td>79005.80</td><td>82283.30</td><td>1198.40</td><td>82226.24</td><td>79772.80</td><td>83696.00</td><td>1321.99</td>
</tr>

</tbody>
</table>
</div>

\
<span style="color: #1285E3;">Resultados del benchmark STREAM en los nodos TTv1</span> 

![Resultados del benchmark STREAM en los nodos TTv1](../../../../images/Reframe/microBenchmarks/memoria/stream/ttv1.png)

<span style="color: #990819;">*Figura 2. Resultados del benchmark STREAM en los nodos TTv1*</span>


### Nodos TTv2

<span style="color: #990819;">*Tabla 8. Resultados de las pruebas de Copy y Scale en los nodos TTv2*</span>

<div class="tabla-scroll">
<table style="text-align: center;">
<thead>

<tr>
<th rowspan="2">No. de<br>ejecuciones</th>
<th rowspan="2">Nodo</th>
<th colspan="4">Copy</th>
<th colspan="4">Scale</th>
</tr>

<tr>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
</tr>

</thead>
<tbody>

<tr>
<td>5</td><td>tt60</td><td>80427.18</td><td>75853.50</td><td>82382.60</td><td>2419.76</td><td>79311.10</td><td>77226.90</td><td>80800.50</td><td>1550.54</td>
</tr>

<tr>
<td>5</td><td>tt65</td><td>40861.88</td><td>39745.10</td><td>42199.50</td><td>958.58</td><td>41616.92</td><td>41011.30</td><td>42502.20</td><td>648.11</td>
</tr>

<tr>
<td>5</td><td>tt74</td><td>41300.18</td><td>39738.40</td><td>42210.80</td><td>828.44</td><td>42017.56</td><td>41051.90</td><td>42598.70</td><td>521.37</td>
</tr>

<tr>
<td>5</td><td>tt87</td><td>38211.58</td><td>34471.70</td><td>40415.70</td><td>2187.64</td><td>38262.46</td><td>34698.30</td><td>40477.40</td><td>2162.27</td>
</tr>

<tr>
<td>5</td><td>tt92</td><td>78924.80</td><td>77108.60</td><td>81933.30</td><td>1612.29</td><td>77552.16</td><td>74713.40</td><td>79542.70</td><td>1648.86</td>
</tr>

</tbody>
</table>
</div>

\
<span style="color: #990819;">*Tabla 9. Resultados de las pruebas de Add y Triad en los nodos TTv2*</span>

<div class="tabla-scroll">
<table style="text-align: center;">
<thead>

<tr>
<th rowspan="2">No. de<br>ejecuciones</th>
<th rowspan="2">Nodo</th>
<th colspan="4">Add</th>
<th colspan="4">Triad</th>
</tr>

<tr>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
</tr>

</thead>
<tbody>

<tr>
<td>5</td><td>tt60</td><td>90815.30</td><td>88009.10</td><td>92551.20</td><td>1736.15</td><td>92026.66</td><td>88697.90</td><td>93476.50</td><td>1807.30</td>
</tr>

<tr>
<td>5</td><td>tt65</td><td>46129.92</td><td>45227.70</td><td>47109.70</td><td>780.57</td><td>46245.56</td><td>45263.00</td><td>47459.20</td><td>993.36</td>
</tr>

<tr>
<td>5</td><td>tt74</td><td>46772.10</td><td>45314.20</td><td>47445.00</td><td>749.25</td><td>46545.46</td><td>45461.60</td><td>47041.90</td><td>577.42</td>
</tr>

<tr>
<td>5</td><td>tt87</td><td>42337.02</td><td>39073.10</td><td>44713.90</td><td>2205.14</td><td>42485.50</td><td>39180.30</td><td>44491.10</td><td>1897.01</td>
</tr>

<tr>
<td>5</td><td>tt92</td><td>89765.46</td><td>87378.80</td><td>93035.90</td><td>2010.72</td><td>90691.46</td><td>87485.10</td><td>94209.90</td><td>2632.60</td>
</tr>

</tbody>
</table>
</div>

\
<span style="color: #1285E3;">Resultados del benchmark STREAM en los nodos TTv2</span>

![Resultados del benchmark STREAM en los nodos TTv2](../../../../images/Reframe/microBenchmarks/memoria/stream/ttv2.png)

<span style="color: #990819;">*Figura 3. Resultados del benchmark STREAM en los nodos TTv2*</span>


### Yoltla

<span style="color: #990819;">*Tabla10. Resultados de las pruebas de Copy y Scale en el cluster Yoltla*</span>

<div class="tabla-scroll">
<table style="text-align: center;">
<thead>

<tr>
<th rowspan="2">Nodo</th>
<th colspan="4">Copy</th>
<th colspan="4">Scale</th>
</tr>

<tr>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
</tr>

</thead>
<tbody>

<tr>
<td>NC</td><td>54756.72</td><td>48246.80</td><td>61209.80</td><td>4000.61</td><td>53926.19</td><td>47270.60</td><td>61456.40</td><td>4839.48</td>
</tr>

<tr>
<td>TTv1</td><td>72739.80</td><td>68020.30</td><td>75011.30</td><td>2001.14</td><td>71280.20</td><td>67204.60</td><td>73479.50</td><td>1825.40</td>
</tr>

<tr>
<td>TTv2</td><td>55945.12</td><td>34471.70</td><td>82382.60</td><td>19410.79</td><td>55752.04</td><td>34698.30</td><td>80800.50</td><td>18572.01</td>
</tr>

</tbody>
</table>
</div>

\
<span style="color: #990819;">*Tabla 11. Resultados de las pruebas de Add y Triad en el cluster Yoltla*</span>

<div class="tabla-scroll">
<table style="text-align: center;">
<thead>

<tr>
<th rowspan="2">Nodo</th>
<th colspan="4">Add</th>
<th colspan="4">Triad</th>
</tr>

<tr>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
<th>Promedio</th>
<th>Mínimo</th>
<th>Máximo</th>
<th>σ</th>
</tr>

</thead>
<tbody>

<tr>
<td>NC</td><td>61583.70</td><td>53652.00</td><td>69304.70</td><td>5112.20</td><td>62070.20</td><td>54106.20</td><td>70062.00</td><td>5121.30</td>
</tr>

<tr>
<td>TTv1</td><td>80053.60</td><td>75502.20</td><td>82283.30</td><td>2003.50</td><td>80668.10</td><td>73750.10</td><td>83696.00</td><td>2129.70</td>
</tr>

<tr>
<td>TTv2</td><td>63164.00</td><td>39073.10</td><td>93035.90</td><td>22202.90</td><td>63598.90</td><td>39180.30</td><td>94209.90</td><td>22715.10</td>
</tr>

</tbody>
</table>
</div>

\
<span style="color: #1285E3;">Resultados del benchmark STREAM en el cluster Yoltla</span>

![Resultados del benchmark STREAM en el cluster Yoltla](../../../../images/Reframe/microBenchmarks/memoria/stream/yoltla.png)

<span style="color: #990819;">*Figura 4. Resultados del benchmark STREAM en el cluster Yoltla*</span>

```admonish note title=" "
Todos los resultados mostrados en esta sección fueron obtenidos en el mes de Agosto del 2022.
```

## Sitios de interés

- [STREAM: Sustainable Memory Bandwidth in High Performance Computers](https://www.cs.virginia.edu/stream/)

- [Benchmarking Memory Bandwidth](https://www.admin-magazine.com/HPC/Articles/Finding-Memory-Bottlenecks-with-Stream)

- [Optimizing Memory Bandwidth on Stream Triad](https://www.intel.com/content/www/us/en/developer/articles/technical/optimizing-memory-bandwidth-on-stream-triad.html)

- [AMD | STREAM Benchmark](https://www.amd.com/en/developer/zen-software-studio/applications/spack/stream-benchmark.html)

