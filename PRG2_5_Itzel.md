```java
 /*
Autora:Itzel
Fecha:14/10/26
Algoritmo que lee tres números cualesquiera y nos indica todas sus relaciones de igualdad.
*/
 private static void Ejercicio5() {

        System.out.println("Introduzca un número 1: ");
        int num1 = tec.nextInt();
        System.out.println("Introduzca un número 2: ");
        int num2 = tec.nextInt();
        System.out.println("Introduzca un número 3: ");
        int num3 = tec.nextInt();
        boolean hayIgualdad = false;
        if (num1 == num2) {
            System.out.println(num1 + " es igual que " + num2);
            hayIgualdad = true;
        }
        if (num1 == num3) {
            System.out.println(num1 + " es igual que " + num3);
            hayIgualdad = true;
        }
        if (num2 == num3) {
            System.out.println(num2 + " es igual que " + num3);
            hayIgualdad = true;
        }
        if (!hayIgualdad) {
            System.out.println("No hay ningún número igual.");
        }

    }