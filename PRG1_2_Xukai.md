```Java
import java.util.Scanner;
public class EjercicioDos {
    public static void main(String[] args) {
       
        double n1, n2, n3, sumaTotal;
        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce el primer valor: ");
        n1 = sc.nextDouble();
        
        System.out.print("Introduce el segundo valor: ");
        n2 = sc.nextDouble();

        System.out.print("Introduce el tercervalor: ");
        n3 = sc.nextDouble();

        sc.close();

        sumaTotal = n1 + n2 + n3;
        System.out.println(sumaTotal);

    }
}
```