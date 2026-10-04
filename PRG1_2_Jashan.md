```Java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        
        Scanner teclado = new Scanner(System.in);
        
        
        double numero1, numero2, numero3, suma;
        
        
        System.out.print("Introduce el primer número real: ");
        numero1 = teclado.nextDouble();
        
        System.out.print("Introduce el segundo número real: ");
        numero2 = teclado.nextDouble();
        
        System.out.print("Introduce el tercer número real: ");
        numero3 = teclado.nextDouble();
        
        
        suma = numero1 + numero2 + numero3;
        
        
        System.out.println("La suma de los tres números es: " + suma);
        
       
        teclado.close();
    }
}
```