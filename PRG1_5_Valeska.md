```Java
import java.util.Scanner;

public class Ejercicio5 {
    public static void main(String[] args) {
    
        Scanner leer = new Scanner (System.in);
        int num;

        System.out.print("Introduce un número: ");
        num = leer.nextInt();
        
        num = (num % 2 == 0)? num + 2 : num + 1;

        System.out.println("El número par más próximo y mayor es: " + num);

    }
}
``` 