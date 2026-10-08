```java
import java.util.Scanner;

public class SumaDe3Reales {
    Scanner tec = new Scanner(System.in);
    public static void main(String[] args) {

        System.out.println("Dame un número: ");
        double num1 = tec.nextDouble();
        System.out.println("Dame otro número: ");
        double num2 = tec.nextDouble();
        System.out.println("Dame otro número: ");
        double num3 = tec.nextDouble();

        double total = num1 + num2 + num3;
        System.out.println("La suma de esos 3 números da " + total);


    }
}
```