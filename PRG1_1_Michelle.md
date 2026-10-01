```` java
import java.util.Scanner;

public class PRG1_1_Michelle
{
         private static Scanner sc = new Scanner(System.in);

	public static void main(String[] args)
        {
		
		int numero1, numero2, numero3;
		
		System.out.print("Dame un número: ");
		numero1 = Integer.parseInt(nextLine());
		System.out.print("Dame un número: ");
		numero2 =  Integer.parseInt(nextLine());
		System.out.print("Dame un número: ");
		numero3 =  Integer.parseInt(nextLine());
		
		int suma = numero1 + numero2 + numero3;
		
		System.out.println(numero1 + " + "+ numero2 + " + " + numero3 + " = " + suma);
	}
}
````