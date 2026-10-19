```java

import java.util.Scanner;

public class PRG2_6_Ismael {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        int horas, minutos, segundos;

        System.out.print("Introduce las horas: ");
        horas = teclado.nextInt();

        System.out.print("Introduce los minutos: ");
        minutos = teclado.nextInt();

        System.out.print("Introduce los segundos: ");
        segundos = teclado.nextInt();

        segundos++;

        if (segundos == 60) {
            segundos = 0;
            minutos++;

            if (minutos == 60) {
                minutos = 0;
                horas++;

                if (horas == 24) {
                    horas = 0;
                }
            }
        }

        System.out.printf("La hora dentro de un segundo será: %02d:%02d:%02d%n",
                horas, minutos, segundos);

        teclado.close();
    }
}

```