```Java
import java.util.Scanner;
public class EjercicioTres {
    public static void main(String[] args) {
        double n1, n2, n3, media;
        Scanner sc = new Scanner(System.in);
        System.out.print("Introduce el primer valor: ");
        n1 = sc.nextInt();
            
        System.out.print("Introduce el segundo valor: ");
        n2 = sc.nextInt();

        System.out.print("Introduce el tercervalor: ");
        n3 = sc.nextInt();

        sc.close();

        media = (n1 + n2 + n3) / 3;
        System.out.println(media);

    }
}
```