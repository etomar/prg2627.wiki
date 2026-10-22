```Java
import java.util.Scanner;
public class Ejercicio25 {
    
    public static void main(String[] args) {
        
        int contador = 0, n;
        Scanner sc = new Scanner(System.in);

        while (contador < 10) {
            contador++;
            System.out.print("Introduce un valor: ");
            n = sc.nextInt();
            if (n % 2 == 0) {
                System.out.println(n + 2);
                System.out.println(n - 1);
            } else {
                System.out.println(n + 1);
                System.out.println(n - 2);
            }
            if (n % 2 == 0) {
                System.out.println(n - 1);
            } else {
                System.out.println(n - 2);
            }
        }

        sc.close();
    }
}
```