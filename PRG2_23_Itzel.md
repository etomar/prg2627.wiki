```java
//Itzel
//Fecha:27/10/26
// Acepta 100 números y muestra cuantos de dichos números son iguales, menores o
// mayores que 0.
    public static void Ejercicio23() {
        int positivos = 0, negativos = 0, ceros = 0;
        // final int TOTAL = 100; 
        for (int i = 1; i <= 100; i++) {
            System.out.println("Introduzca n: ");
            int n = tec.nextInt();// leer número

            if (n > 0) {
                positivos++;

            } else if (n < 0) {
                negativos++;
            } else { 
                ceros++;
            }

        }
        System.out.println("Positivos: " + positivos);
        System.out.println("Negativos: " + negativos);
        System.out.println("Ceros: " + ceros); 
    }