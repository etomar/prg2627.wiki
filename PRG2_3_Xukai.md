```Java
import java.util.Scanner;
public class Ejercicio3 {
    public static void main(String[] args) {
    
    Scanner sc = new Scanner(System.in);
    int n1, n2, n3, min, max;

    System.out.print("Introduce el primero valor: ");
    n1 = sc.nextInt();

    System.out.print("Introduce el segundo valor: ");
    n2 = sc.nextInt();

    System.out.print("Introduce el tercer valor: ");
    n3 = sc.nextInt();

    if (n1 > n2) {
        aux = n1;
        n1 = n2;
        n2 = aux;
    }

    if (n1 > n3) {
        aux = n1;
        n1 = n3;
        n3 = aux;
    }

    if (n2 > n3) {
        aux = n2;
        n2 = n3;
        n3 = aux;
    }

    System.out.println("Orden ascendente: " + n1 + ", " + n2 + ", " + n3);

    sc.close();
    }
}
```