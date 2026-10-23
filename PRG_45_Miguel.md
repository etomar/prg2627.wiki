```Java
import java.util.Scanner;

public class Ejercicio45 {
    public static void main(String[] agrs) {
        Scanner sc = new Scanner(System.in);
        int num;

        System.out.println("Dime un número y te digo su tabla de multiplicar.");
        num = sc.nextInt();

        for (int i = 1; i <= 10; i++) {
            System.out.println(i + " x " + num + " = " + (i*num));
        }

        sc.close();
    }
}
```
