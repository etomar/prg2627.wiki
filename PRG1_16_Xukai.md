```Java
import java.util.Scanner;
public class EjercicioDieciseis {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int min, price;

        System.out.print("Introduce la duración de la llamada (minutos): ");
        min = sc.nextInt();

        price = (min <= 3) ? 12 : 12 + (min - 3) * 9 ;
        System.out.println("El precio de la llamada es de: " + price + " céntimos");

        sc.close();

    }
}
```