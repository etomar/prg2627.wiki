```java
// Nombre: Andrei Anton Veres
// Fecha: 23/10/2026
// Descripción: Acepta 10 enteros y muestra el par mayor y el impar menor.

        Scanner tec = new Scanner(System.in);

        int num = 10;
        int parMayor = 0;
        int imparMenor = 0;
        boolean hayPar = false;
        boolean hayImpar = false;
        int contador = 0;

        //[ WHILE ]

               while (contador < total) {
            System.out.print("Introduce un entero (" + (contador + 1) + "/" + total + "): ");
            int num = tec.nextInt();

            if (num % 2 == 0) {
                if (!hayPar || num > parMayor) {
                    parMayor = num;
                    hayPar = true;
                }
            } else {
                if (!hayImpar || num < imparMenor) {
                    imparMenor = num;
                    hayImpar = true;
                }
            }

            contador++;
        }

        if (hayPar) {
            System.out.println("El par mayor es: " + parMayor);
        } else {
            System.out.println("No has introducido ningún número par.");
        }

        if (hayImpar) {
            System.out.println("El impar menor es: " + imparMenor);
        } else {
            System.out.println("No has introducido ningún número impar.");
        }

        tec.close();
    }
}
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