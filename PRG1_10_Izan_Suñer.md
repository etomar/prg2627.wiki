```java
import java.util.Scanner;
public class programacion {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
       double Precio_final;
       double Descuento;
       double Precio_inicial;
       double Tarifa;
       System.out.println("Ingrese el precio  del producto: ");
       Precio_inicial = scanner.nextDouble();
       System.out.println("Ingrese la tarifa del producto: ");
       Tarifa = scanner.nextDouble();
       System.out.println("Ingrese el descuento del producto: ");
       Descuento = scanner.nextDouble();
       Precio_final = Precio_inicial - (Precio_inicial * Descuento) + (Precio_inicial * Tarifa);
       System.out.println("El precio final del producto es: " + Precio_final);


    }
}
```

