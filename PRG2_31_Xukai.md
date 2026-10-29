```Java
import java.util.Scanner;
public class Ejercicio31 {
    
    public static void main(String[] args) {

    Scanner sc = new Scanner(System.in);
    double price;

    System.out.print("Introduce un precio: ");
    price = sc.nextDouble();
    
    if (price >= 60) {
        price *= 0.9;
    } else if (price >= 6) {
        price *= 0.95; 
    }

    System.out.println("El precio es " + price);

    sc.close();
    }

}
```