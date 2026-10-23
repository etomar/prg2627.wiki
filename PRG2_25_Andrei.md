```java
// Nombre: Andrei Anton Veres
// Fecha: 23/10/2026
// Descripción: Acepta 10 enteros y muestra el par mayor y el impar menor.

        int num, contador, max, min;
        num = 0;
        contador = 0;
        max = Integer.MIN_VALUE;
        min = Integer.MAX_VALUE;

        //[ WHILE ]
        while (contador < 10) {
            System.out.println("Dame un numero: ");
            num = tec.nextInt();

            if (num % 2 == 0) {
                if (contador == 0 || num > max) {
                    max = num;
                }
            } else {
                if (contador == 0 || num < min) {
                    min = num;
                }
            }
            contador++;
        }

        System.out.println("El par mayor es: " + max);
        System.out.println("El impar menor es: " + min);

        // [ FOR ]
        for (contador = 0; contador < 10; contador++) {
            System.out.println("Dame un numero: ");
            num = tec.nextInt();

            if (num % 2 == 0) {
                if (contador == 0 || num > max) {
                    max = num;
                } else {
                    if (contador == 0 || num < min) {
                        min = num;
                    }
                }
            }
            System.out.println("El par mayor es: " + max);
            System.out.println("El impar menor es: " + min);
        }
```