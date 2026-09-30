```java

import java.util.Scanner;

public class SumaYMedia {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce el primer número: ");
        int n1 = sc.nextInt();

        System.out.print("Introduce el segundo número: ");
        int n2 = sc.nextInt();

        System.out.print("Introduce el tercer número: ");
        int n3 = sc.nextInt();

        System.out.print("Introduce el cuarto número: ");
        int n4 = sc.nextInt();

        int suma = n1 + n2 + n3 + n4;

        double media = suma / 4.0;

        System.out.println("Suma: " + suma);
        System.out.println("Media: " + media);

        sc.close();
    }
}

```
