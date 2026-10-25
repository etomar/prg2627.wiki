```Java
import java.util.Scanner;

public class Main
{
	public static void main(String[] args) {
	    
		Scanner teclado = new Scanner (System.in);
		
		
	System.out.print("Dime el primer número: ");
        int numero1 = teclado.nextInt();
		
		  System.out.print("Dime el segundo número: ");
        int numero2 = teclado.nextInt();
		
	if (numero1 == numero2) {
            System.out.println("Empate: los dos números valen lo mismo.");
        } 
        
        else if (numero1 > numero2) {
           System.out.println("El mayor es " + numero1 + " y es más grande que " + numero2);

        } 
        
        else {
            System.out.println("El mayor es " + numero2 + " y es más grande que " + numero1);

        }
        
teclado.close();
	}
}

```