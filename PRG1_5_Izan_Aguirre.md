```java
import java.util.Scanner;

public class Par {
    public static void main(String[] args) {

        Scanner par = new Scanner(System.in);

        System.out.print("Introduce un número entero: ");
        
        int n = par.nextInt();

        int res = n + (n % 2 == 0 ? 0 : 1);

        System.out.println("El número par mayor más próximo es: " + res);
        
        par.close();
    }
}
```