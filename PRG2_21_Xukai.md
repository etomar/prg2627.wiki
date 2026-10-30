```Java
import java.util.Scanner;
public class Ejercicio21 {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int a, b, counter = 0;

        System.out.print("Introduce el valor a: ");
        a = sc.nextInt();

        System.out.print("Introduce el valor b: ");
        b = sc.nextInt();

        while (a >= b) {
            a = a - b;
            counter++;
        }

        System.out.println("El cociente es: " + counter);

        sc.close();
    }
}
```