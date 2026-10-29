```java
//Itzel
29/10/26
 private static void ejercicio27() {
        /*
         * Realiza el juego del Master Mind (indica los muertos y heridos de cada
         * tirada) con 2 caracteres y 2 intentos.
         */
        final char S1 = 'A', S2 = 'B';
        final int N = 2;
        boolean acertado = false;
 
        for (int i = 1; i <= N && !acertado; i++) {
            int muerto = 0;
            int herido = 0;
 
            System.out.println("Intento " + i + " de " + N);
            System.out.print("Introduce el primer caracter: ");
            char c1 = tec.next().charAt(0);
            System.out.print("Introduce el segundo caracter: ");
            char c2 = tec.next().charAt(0);
 
            if (c1 == S1)
                muerto++;
            if (c2 == S2)
                muerto++;
            if (c1 == S2 && c2 != S2)
                herido++;
            if (c2 == S1 && c1 != S1)
                herido++;
 
            System.out.println("Muertos: " + muerto + ", heridos: " + herido);
 
            if (muerto == 2) {
                acertado = true;
            }
        }
 
        if (acertado) {
            System.out.println("¡Has ganado!");
        } else {
            System.out.println("Has perdido. El secreto era " + S1 + S2);
        }
    }