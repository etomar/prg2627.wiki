```Java
import java.util.Scanner;
public class Ejercicio5 {
    public static void main(String[] args) {
    
    Scanner sc = new Scanner(System.in);
    int n1, n2, n3;

    System.out.print("Introduce el primer valor: ");
    n1 = sc.nextInt();
    
    System.out.print("Introduce el segundo valor: ");
    n2 = sc.nextInt();
    
    System.out.print("Introduce el tercer valor: ");
    n3 = sc.nextInt();

    if (n1 > n2) {
        System.out.println("El " + n1 + " es mayor que " + n2);
    } else if (n1 < n2) {
        System.out.println("El " + n1 + " es menor que " + n2);
    } else {
        System.out.println("El " + n1 + " es igual que " + n2);
    }

    if (n2 > n3) {
        System.out.println("El " + n2 + " es mayor que " + n3);
    } else if (n2 < n3) {
        System.out.println("El " + n2 + " es menor que " + n3);
    } else {
        System.out.println("El " + n2 + " es igual que " + n3);
    }
    
    if (n3 > n1) {
        System.out.println("El " + n3 + " es mayor que " + n1);
    } else if (n3 < n1) {
        System.out.println("El " + n3 + " es menor que " + n1);
    } else {
        System.out.println("El " + n3 + " es igual que " + n1);
    }

    sc.close();
    }
}
```