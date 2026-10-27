```java
//Itzel
//27/10/26
// Algoritmo que lee un número entero y positivo N y escribe los N primeros
    // términos de la sucesión de Fibonacci. La sucesión se caracteriza porque cada
    // término es igual a la suma de sus dos anteriores, a0=1; a1=1; an=an-1 + an-2
    public static void Ejercicio22() {

        int n;
        int anterior = 1;
        int actual = 1;

        do {
            System.out.println("Introduzca un numero entero: ");
            n = tec.nextInt();

        } while (n <= 0);
        System.out.print(anterior + " ");
        if (n >= 2) {
            System.out.print(actual + " ");
            for (int i = 3; i <= n; i++) {
                int siguiente = anterior + actual;
                System.out.print(siguiente + " ");
                anterior = actual;
                actual = siguiente;
            }
        }

    }