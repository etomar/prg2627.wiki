```java 
import java.util.Scanner;
    public class prg2_ej6 {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);

        int horas, minutos, segundos;

        System.out.print("Introduce las horas: ");
        horas = tec.nextInt();

        System.out.print("Introduce los minutos: ");
        minutos = tec.nextInt();

        System.out.print("Introduce los segundos: ");
        segundos = tec.nextInt();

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

        tec.close();
    }
}
```