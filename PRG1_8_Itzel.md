```java
import java.util.*;

public class Ejercicios {
    public static Scanner teclado = new Scanner(System.in);

    public static void main(String[] args) {
        System.out.print("Introduce un número de 4 dígitos: ");
        int numero = teclado.nextInt();
        
        int unidad = numero % 10;          
        int decena = (numero / 10) % 10;  
        int centena = (numero / 100) % 10;
        int millar = numero / 1000;        
        
        int invertido = (unidad * 1000) + (decena * 100) + (centena * 10) + millar;

        
        System.out.println("El número invertido es: " + invertido);
        }
    }