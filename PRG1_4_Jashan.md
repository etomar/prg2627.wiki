```Java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);
        
        double num1, num2;
        double suma, resta, producto, division;
        
        
        System.out.print("Introduce el primer número: ");
        num1 = teclado.nextDouble();
        
        System.out.print("Introduce el segundo número: ");
        num2 = teclado.nextDouble();
        
        suma = num1 + num2;
        resta = num1 - num2;
        producto = num1 * num2;
        division = num1 / num2; 
        
        System.out.println("La suma es: " + suma);
        System.out.println("La resta es: " + resta);
        System.out.println("El producto es: " + producto);
        System.out.println("La división es: " + division);
        
        
        teclado.close();
    }
}
```