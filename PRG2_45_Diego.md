```java
import java.util.Scanner;
public class Ejercicio45 {
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);

        int num, mult;

        System.out.println("Dame el numero que quieras multiplicar");
        num = dato.nextInt();
        
        for (int i = 0; i <= 10; i++){
            mult = num * i;
            System.out.println(num + " x " + i + " = " + mult);
        }

        System.out.println("¡Ya sabes la tabla del " + num + "!");
    }
}
```