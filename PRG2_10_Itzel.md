```java
/*Autora: Itzel
*fecha:23/10/26*/
    private static void Ejercicio10() {
        /* Acepta 4 números por teclado y muestra el mayor por pantalla */
        int num1, num2, num3, num4;
        System.out.println("Introduzca el numero 1: ");
        num1 = tec.nextInt();
        System.out.println("Introduzca el numero 2: ");
        num2 = tec.nextInt();
        System.out.println("ntroduzca el numero 3: ");
        num3 = tec.nextInt();
        System.out.println("ntroduzca el numero 4: ");
        num4 = tec.nextInt();
        int mayor = num1;
        if (num2 > mayor) {
            mayor = num2;

        }
        if (num3 > mayor) {
            mayor = num3;
        }

        if (num4 > mayor) {
            mayor = num4;

        }
        System.out.print("El numero mayor es: " + mayor);
    }