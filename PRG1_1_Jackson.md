```` java

// Autor: jackson

import java.util.Scanner;

public class PRG1_1_jackson
{


	public static void main(String[] args)
        {
		
		int num1, num2, num3, suma;
		Scanner tec = new Scanner(System.in);
		
		System.out.println("Dame un número: ");
		num1 = tec.nextInt();
		System.out.println("Dame un número: ");
		num2 = tec.nextInt();
		System.out.println("Dame un número: ");
		num3 = tec.nextInt();
		
		suma = num1 + num2 + num3;
		
		System.out.println(num1 + " + "+ num2 + " + " + num3 + " = " + suma);
	}
}

````