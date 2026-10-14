```Java
import java.util.Scanner;
public class Ejercicio1 {
    
    public static void main(String[] args) {

    Scanner sc = new Scanner(System.in);
    int n1, n2;

    System.out.print("Introduce el primero valor: ");
    n1 = sc.nextInt();

    System.out.print("Introduce el segundo valor: ");
    n2 = sc.nextInt();

    if (n1 > n2) {
        System.out.println("El primero valor es mayor. " + n1 + " > " + n2);
    } else if (n2 > n1) {
        System.out.println("El segundo valor es mayor. " + n1 + " < " + n2);
    } else {
        System.out.println("Los valores son iguales. " + n1 + " = " + n2);
    }

    sc.close();
    }
}
```