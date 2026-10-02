```java
import java.util.Scanner;
public class Main {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);
        int num ;
        System.out.println("Ingrese un numero entero: ");
        num = tec.nextInt();
        if (num % 2 == 0) {
          num = num + 2;
            System.out.println("El numero es : " + num);
        } else {
          num = num + 1;
            System.out.println("El numero es : " + num);
        }
    }
}
```