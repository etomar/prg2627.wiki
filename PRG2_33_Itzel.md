```java
//Itzel
//04/11/26
 /*
     * Algoritmo que lee tres números cualesquiera y los escribe ordenados de forma
     * descendente.
     */
    private static void Ejercicio33() {
        int a = 0, b = 0, c = 0, aux = 0;
        System.out.println("Introduce a: ");
        a = tec.nextInt();
        System.out.println("Introduce b: ");
        b = tec.nextInt();
        System.out.println("Introduce c: ");
        c = tec.nextInt();
        if (a < b) {
            aux = a;
            a = b;
            b = aux;
        }
        if (a < c) {
            aux = a;
            a = c;
            c = aux;
        }
        if (b < c) {
            aux = b;
            b = c;
            c = aux;
        }
       System.out.println(a + " > " + b + " > " + c);
    }