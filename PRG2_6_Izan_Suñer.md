```java
import java.util.Scanner;
public class j {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);
        int horas ;
        int minutos ;
        int segundos ;
        int mas_un_segundo;
        
        System.out.print("Ingrese las horas: ");
        horas = tec.nextInt();
        if (horas < 0 || horas > 1000000) {
            System.out.println("Error: Las horas deben estar entre 0 y 1000000.");
            return;
        }
        System.out.print("Ingrese los minutos: ");
        minutos = tec.nextInt();
        if (minutos < 0 || minutos > 59) {
            System.out.println("Error: Los minutos deben estar entre 0 y 59.");
            return;
        }
        System.out.print("Ingrese los segundos: ");
        segundos = tec.nextInt();
        if (segundos < 0 || segundos > 59) {
            System.out.println("Error: Los segundos deben estar entre 0 y 59.");
            return;
        }
        mas_un_segundo = segundos + 1;
        if (mas_un_segundo == 60) {
            mas_un_segundo = 0;
            minutos++;
            if (minutos == 60) {
                minutos = 0;
                horas++;
                if (horas == 1000000) {
                    horas = 0;
                }
            }
        };
        System.out.println("La hora con un segundo más es: " + horas + ":" + minutos + ":" + mas_un_segundo);


    };

    
};

```