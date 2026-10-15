```java
import java.util.Scanner;

// Autor: Andrei Anton Veres
// Descripción: Algoritmo que recibe como datos de entrada una hora expresada en horas, minutos y segundos que nos 
// calcula y escribe la hora, minutos y segundos que serán, transcurrido un segundo. 
// Fecha: 15/10/2026

public class PRG2_6 {

    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);

        System.out.print("Dame la hora: ");
        int hora = tec.nextInt();

        System.out.print("Dame los minutos: ");
        int minutos = tec.nextInt();

        System.out.print("Dame los segundos: ");
        int segundos = tec.nextInt();

        if (hora < 0 || hora > 23 || minutos > 59 || segundos < 0 || segundos > 59) {
            System.out.println("La hora introducida es valida");
            tec.close();
        }

        if (segundos == 60) {
            segundos = 0;
            minutos++;
        }

        if (minutos == 60) {
            minutos = 0;
            hora++;
        }

        if (hora == 24) {
            hora = 0;
        }

        System.out.println("La hora es: " + hora + ":" + minutos + ":" + segundos);
        tec.close();

    }
}
```