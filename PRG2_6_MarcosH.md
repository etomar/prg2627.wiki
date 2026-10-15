```Java
import java.util.Scanner;

public class HorasMinSec {
     public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int horas, minutos, segundos;

        System.out.print("Introduce las horas: ");
         horas = sc.nextInt();

        System.out.print("Introduce los minutos: ");
         minutos = sc.nextInt();

        System.out.print("Introduce los segundos: ");
         segundos = sc.nextInt();

        // Sumamos un segundo
        segundos++;

        // Si los segundos llegan a 60
        if (segundos == 60) {
            segundos = 0;
            minutos++;
        }

        // Si los minutos llegan a 60
        if (minutos == 60) {
            minutos = 0;
            horas++;
        }

        // Si las horas llegan a 24
        if (horas == 24) {
            horas = 0;
        }

        System.out.println("La hora después de un segundo será: "
                + horas + ":" + minutos + ":" + segundos);

        sc.close();
    }
}
```