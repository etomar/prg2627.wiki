```java
import java.util.Scanner;
    public class Invertidos {
        public static void main (String[] args) {
            Scanner tec = new Scanner(System.in);

            System.out.println("Dame un número de 4 cifras");
            int num = tec.nextInt();

            int unidades = num % 10;
            int decenas = (num / 10) % 10;
            int centenas = (num / 100) % 10;
            int millares = (num / 1000);

            System.out.println("El número al revés es " + unidades + decenas + centenas + millares);

        }
    }
```