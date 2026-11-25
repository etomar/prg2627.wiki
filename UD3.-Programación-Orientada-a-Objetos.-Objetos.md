**Programas**

1. Realice una clase Temperatura, la cual convierta grados Celsius a Farenheit y viceversa. Para ello cree dos métodos double celsiusToFarenheit(double) y farenheitToCelsius(double). Pruebe dicha clase. [[PRG3_1_Diego]] | [[PRG3_1_Itzel]] | [[PRG3_1_Álvaro]] | [[PRG3_1_Alejandro]] | [[PRG3_1_David]] |
2. Realiza una clase _Finanzas_ que convierta dólares a euros y viceversa. Codifica los métodos _dolaresToEuros_ y _eurosToDolares_. Prueba que dicha clase funciona correctamente haciendo conversiones entre euros y dólares. 

La clase tiene que tener:

- Un constructor _Finanzas ()_ por defecto, el cual establecerá el cambio Dólar-Euro en 1.36.
- Un constructor _Finanzas (double)_, el cual permitirá configurar el cambio dólar-euro.
[[PRG3_2_Diego]]|| [[PRG3_2_Itzel]] | [[PRG3_2_Alejandro]] | [[PRG3_2_David]] |
3. Realiza una clase _MiNumero_ que proporcione el doble, triple y cuádruple de un número proporcionado en su constructor (realiza un método para doble, otro para triple y otro para cuádruple). Haz que la clase tenga un método _main_ y comprueba los distintos métodos. [[PRG3_3_Diego]]|| [[PRG3_3_Itzel]] | [[PRG3_3_Álvaro]] | [[PRG3_3_David]] |
4. Realiza una clase _Número_ que almacene un número entero y tenga las siguientes características:
    - Constructor por defecto que inicializa a 0 el número interno.
    - Constructor que inicializa el número interno.
    - Método aniade que permite sumarle un número al valor interno.
    - Método resta que resta un número al valor interno.
    - Método getValor. Devuelve el valor interno.
    - Método getDoble. Devuelve el doble del valor interno.
    - Método getTriple. Devuelve el triple del valor interno.
    - Método setNumero. Inicializa de nuevo el valor interno.
[[PRG3_4_Diego]]|| [[PRG3_4_Itzel]] 
5. Modifica clase satélite de la cuestión 4, añadiendo los siguientes métodos y creando una clase de prueba:
    - Método _void variaAltura(double desplazamiento)_: Este método acepta un parámetro que será positivo o negativo dependiendo de si el satélite tiene que alejarse o acercarse a La Tierra.
    - Método _boolean enOrbita()_: Este método devolverá _false_ si el satélite está en tierra, y _true_ en caso contrario.
    - Método _void variaPosicion(double variap, double variam)_: Este método permite modificar los atributos de posición (meridiano y paralelo) mediante los parámetros variap y variam. Estos parámetros serán valores positivos o negativos relativos que harán al satélite modificar su posición.|| [[PRG3_5_Itzel]] || [[PRG3_5_Diego]]
6. Crea la clase _Peso_, la cual tendrá las siguientes características:
    - Deberá tener un atributo donde se almacene el peso de un objeto en kilogramos.
    - En el constructor se le pasará el peso y la medida en la que se ha tomado (‘Lb’ para libras, ‘Li’ para lingotes, ‘Oz’ para onzas, ‘P’ para peniques, ‘K’ para kilos, ‘G’ para gramos y ‘Q’ para quintales).
    - Deberá de tener los siguientes métodos:
        - getLibras. Devuelve el peso en libras.
        - getLingotes. Devuelve el peso en lingotes.
        - getPeso. Devuelve el peso en la medida que se pase como parámetro (‘Lb’ para libras, ‘Li’ para lingotes, ‘Oz’ para onzas, ‘P’ para peniques, ‘K’ para kilos, ‘G’ para gramos y ‘Q’ para quintales).

Para la realización del ejercicio toma como referencia los siguientes datos:

1 Libra = 16 onzas = 453 gramos.

1 Lingote = 32,17 libras = 14,59 kg.

1 Onza = 0,0625 libras = 28,35 gramos.

1 Penique = 0,05 onzas = 1,55 gramos.

1 Quintal = 100 libras = 43,3 kg.

Crea además un método _main_ para testear y verificar los métodos de esta clase. [[PRG3_6_Itzel]] 

7. Crea una clase con un método _millasAMetros()_ que toma como parámetro de entrada un valor en millas marinas y las convierte a metros. Una vez tengas este método escribe otro _millasAKilometros()_ que realice la misma conversión, pero esta vez exprese el resultado en kilómetros. Nota: 1 milla marina equivale a 1852 metros. [[PRG3_7_Diego]]|| [[PRG3_7_Itzel]] | [[PRG3_7_Álvaro]]
8. Crea la clase _Coche_ con dos constructores. Uno no toma parámetros y el otro sí. Los dos constructores inicializarán los atributos marca y modelo de la clase. Crea dos objetos (cada objeto llama a un constructor distinto) y verifica que todo funciona correctamente.|| [[PRG3_8_Itzel]] 
9. Implementa una clase _Consumo_, la cual forma parte de la centralita electrónica de un coche y tiene las siguientes características:
    - Atributos:

– kms. Kilómetros recorridos por el coche.

– litros. Litros de combustible consumido.

– vmed. Velocidad media.

– pgas. Precio de la gasolina.

- Métodos:

– getTiempo. Indicará el tiempo empleado en realizar el viaje.

– consumoMedio. Consumo medio del vehículo (en litros cada 100 kilómetros).

– consumoEuros. Consumo medio del vehículo (en euros cada 100 kilómetros).
No olvides crear un constructor para la clase que establezca el valor de los atributos. Elige el tipo de datos más apropiado para cada atributo.
[[PRG3_9_Diego]]|| [[PRG3_9_Itzel]] 

10. Para la clase anterior implementa los siguientes métodos, los cuales podrán modificar los valores de los atributos de la clase:
    - setKms
    - setLitros
    - setVmed
    - setPgas
|| [[PRG3_10_Itzel]] 
11. El restaurante mejicano de Israel cuya especialidad son las papas con chocos nos pide diseñar un método con el que se pueda saber cuántos clientes pueden atender con la materia prima que tienen en el almacén. El método recibe la cantidad de papas y chocos en kilos y devuelve el número de clientes que puede atender el restaurante teniendo en cuenta que, por cada tres personas, Israel utiliza un kilo de papas y medio de chocos. [[PRG3_11_Diego]]|| [[PRG3_11_Itzel]] | [[PRG3_11_Jackson]] 

12. Modifica el programa anterior creando una clase que permita almacenar los kilos de papas y chocos del restaurante. Implementa los siguientes métodos:
    - _public void addChocos(int x)_: Añade x kilos de chocos a los ya existentes.
    - _public void addPapas(int x_): Añade x kilos de papas a los ya existentes.
    - _public int getComensales()_: Devuelve el número de clientes que puede atender el restaurante (este es el método anterior).
    - _public void showChocos()_: Muestra por pantalla los kilos de chocos que hay en el almacen.
    - _public void showPapas()_: Muestra por pantalla los kilos de papas que hay en el almacen.
[[PRG3_12_Diego]]|| [[PRG3_12_Itzel]] | [[PRG3_12_Jackson]] 
