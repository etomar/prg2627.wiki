```java
import java.util.Scanner;
    public class prg2_ej17 {
        public static void main(String[] aregs) {

            Scanner tec = new Scanner(System.in);

            int suma = 0;

            for (int i = 0; i <=50; i++) {
                suma += i;
            }

            System.out.println("La suma de los 50 numeros positivos son: " + suma);

            tec.close();

        }
    }
```