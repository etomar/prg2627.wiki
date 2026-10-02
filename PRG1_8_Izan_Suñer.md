```java
import java.util.Scanner;
public class programacion {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int num_1;
        int num_2;
        int num_3;
        int num_4;
        int num_5;
        int numero_entero;
        int numero_invertido;
        System.out.print("Ingrese un número entero de 5 cifras de uno en uno , empieza por la primera cifra: ");
        num_1 = scanner.nextInt();
        System.out.print("Ingrese la segunda cifra: ");
        num_2 = scanner.nextInt();
        System.out.print("Ingrese la tercera cifra: ");
        num_3 = scanner.nextInt();
        System.out.print("Ingrese la cuarta cifra: ");
        num_4 = scanner.nextInt();
        System.out.print("Ingrese la quinta cifra: ");
        num_5 = scanner.nextInt();
        numero_entero = num_1 * 10000 + num_2 * 1000 + num_3 * 100 + num_4 * 10 + num_5;
        System.out.println("El número entero es: " + numero_entero);
        numero_invertido = num_5 * 10000 + num_4 * 1000 + num_3 * 100 + num_2 * 10 + num_1;
        System.out.println("El número invertido es: " + numero_invertido);
    }
}


```