```java
import java.util.Scanner;

public class CallTime {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);

        System.out.println("Cuanto ha durado la llamada");
        float duration = lector.nextFloat();
        float cost = 12;

        if (duration < 3) {
            System.out.println("El coste de la llamada es de " + cost + "céntimos");
        } else {
            cost += 9 * (duration - 3);
            System.out.println(cost >= 100 ? "El coste de la llamada es de " + (cost / 100) + " euros" : "El coste de la llamada es de " + cost + "centimos");
        }

        lector.close();
    }
}

```