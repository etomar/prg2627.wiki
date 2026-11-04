```java
//Itzel
//04/11/26
    /* Acepta un número entero y comprueba si es primo o no. */
    private static void Ejercicio30() {
        boolean esPrimo = true;
        System.out.print("Introduce un numero: ");
        int n = tec.nextInt();
        if (n < 2) {
            esPrimo = false;
        }
        for (int i = 2; i <= n / 2 && esPrimo; i++) {
            if (n % i == 0) {
                esPrimo = false;
            }
        }
        if (esPrimo) {
            System.out.println(n + " es primo");
        } else {
            System.out.println(n + " no es primo");
        }
    }