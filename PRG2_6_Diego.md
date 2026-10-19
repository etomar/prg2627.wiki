```java
import java.util.Scanner;
public class Ejercicio6 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);
        int h, min, sec;

        System.out.println("Dime las horas: ");
        h = dato.nextInt();
        System.out.println("Dime los minutos: ");
        min = dato.nextInt();
        System.out.println("Dime los segundos: ");
        sec = dato.nextInt();

        sec++;

        if (sec == 60) {
            sec = 0;
            min ++;
        }

        if (min == 60) {
            min = 0;
            h ++;
        }

        if (h == 24) {
            h = 0;
        }

        System.out.println(h + ":" + min + ":" + sec);
    }
}
```