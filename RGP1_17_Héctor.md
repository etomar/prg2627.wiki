```java
import java.util.Scanner;

public class TotalAverage {
    public static void main (String[] args) {
        Scanner lector = new Scanner(System.in);

        System.out.println("Dame un numero");
        int num1 = lector.nextInt();
        System.out.println("Dame otro numero");
        int num2 = lector.nextInt();
        System.out.println("Dame otro numero");
        int num3 = lector.nextInt();
        System.out.println("Dame otro numero");
        int num4 = lector.nextInt();

        int total = num1 + num2 + num3 + num4;
        int average = total / 4;

        System.out.println("El total es " + total);
        System.out.println("La media es " + average);
    }
}
```