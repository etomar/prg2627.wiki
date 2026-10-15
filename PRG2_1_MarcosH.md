```Java
import  java.util.Scanner;

public class MostrarMayor {
    public static void main(String[] args) {
        
        int n1, n2;
        Scanner tec = new Scanner(System.in);

        System.out.println("Introduce el primer número");
        n1 = tec.nextInt();

         System.out.println("Introduce el segundo número");
        n2 = tec.nextInt();


        if (n1 > n2) {
            System.out.println("El primer valor es mayor " + n1 + " > " + n2);
        } else if (n2 > n1) {
           System.out.println("El segundo valor es mayor " + n2 + " > " + n1);
        } else {
            System.out.println("Ambos valores son iguales");
        }

    tec.close();
    }
}
```