```Java

import java.util.Scanner;

public class Ejercicio_9a {
    public static void main(String[] args) {
        int n1, n2, n3, sumaTotal;
        try (Scanner sc = new Scanner(System.in)) {

            System.out.print("Introduce el primer valor: ");
            n1 = sc.nextInt();
            
            System.out.print("Introduce el segundo valor: ");
            n2 = sc.nextInt();

            System.out.print("Introduce el tercervalor: ");
            n3 = sc.nextInt();

            sc.close();

            sumaTotal = n1 + n2 + n3;
            System.out.println(sumaTotal);
        }

    }
}
´´´