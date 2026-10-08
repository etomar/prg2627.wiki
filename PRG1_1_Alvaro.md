```java
import java.util.Scanner;

public class SumaDe3 {
    Scanner tec = new Scanner(System.in);
    public static void main(String[] args) {

        System.out.println("Dame un número: ");
        int num1 = tec.nextInt();
        System.out.println("Dame otro número: ");
        int num2 = tec.nextInt();
        System.out.println("Dame otro número: ");
        int num3 = tec.nextInt();

        int total = num1 + num2 + num3;
        System.out.println("La suma de esos 3 números da " + total);


    }
}
```