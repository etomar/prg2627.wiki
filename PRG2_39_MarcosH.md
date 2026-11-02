```Java
import java.util.Scanner;

public class Factorial {
    public static void main(String[] args) {
        
        Scanner tec = new Scanner(System.in);

        int n, fact = 1;

        System.out.println("Dame un número: ");
        n = tec.nextInt();

            if (n > 0) {
                for (; n >= 1 ; n--) {
                    fact *= n;
                    System.out.print(n);

                    if (n > 1) {
                    System.out.print(" x ");
                    }
                }

                System.out.println(" = " + fact);

            } else {
                System.out.println("Introduce un valor positivo.");
        }

        tec.close();
    }
}
```