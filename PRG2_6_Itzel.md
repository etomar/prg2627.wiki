```java
 /*Autora:Itzel
  * Fecha:20/10/26
  * Algoritmo que recibe como datos de entrada una hora expresada en horas,
  * minutos y segundos que
  * nos calcula y escribe la hora, minutos y segundos que serán, transcurrido un
  * segundo.
  */
private static void Ejercicio6() {
       
        final int LIMITE_SEGUNDOS = 60;
        final int LIMITE_MINUTOS = 60;
        final int LIMITE_HORAS = 24;
        int hora, minuto, segundo;
        System.out.println("Introduzca la hora: ");
        hora = tec.nextInt();
        System.out.println("Introduzca los minutos: ");
        minuto = tec.nextInt();
        System.out.println("Introduzca los segundos: ");
        segundo = tec.nextInt();
        segundo++;

        // Cada comprobación depende de la anterior, por eso el orden importa:
        // primero segundos, luego minutos, luego horas.
        if (segundo == LIMITE_SEGUNDOS) {
            segundo = 0;
            minuto++;
        }

        if (minuto == LIMITE_MINUTOS) {
            minuto = 0;
            hora++;
        }

        if (hora == LIMITE_HORAS) {
            hora = 0;
        }

        System.out.printf("Un segundo después serán las %02d:%02d:%02d%n", hora, minuto, segundo);

    }
