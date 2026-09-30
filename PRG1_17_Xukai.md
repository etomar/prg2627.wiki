```Java
import java.util.Scanner;
public class EjercicioDiecisiete {
    public static void main(String[] args) {
        
        int n1, n2, n3, n4, suma;
        double media;

        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce el primer número: ");
        n1 = sc.nextInt();
        
        System.out.print("Introduce el segundo número: ");
        n2 = sc.nextInt();
        
        System.out.print("Introduce el tercer número: ");
        n3 = sc.nextInt();
        
        System.out.print("Introduce el cuarto número: ");
        n4 = sc.nextInt();

        sc.close();

        suma = n1 + n2 + n3 + n4;
        media = (n1 + n2 + n3 + n4) / 4.0; 

        System.out.println("La suma de los cuatro números es: " + suma);
        System.out.printf("La media de los cuatro números es: %.2f%n", media);
    }
}
```