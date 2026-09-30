```java
import java.util.Scanner;

public class SumaTresNumeros {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce el primer número real: ");
        double num1 = sc.nextDouble();

        System.out.print("Introduce el segundo número real: ");
        double num2 = sc.nextDouble();

        System.out.print("Introduce el tercer número real: ");
        double num3 = sc.nextDouble();

        double suma = num1 + num2 + num3;

        System.out.println("La suma de los tres números es: " + suma);

        sc.close();
    }
}
```