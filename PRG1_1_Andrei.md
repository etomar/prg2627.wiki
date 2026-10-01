```java
// Autor: Andrei Anton Veres.
// Sumar tres enteros.

import java.util.Scanner;

public class PRG1_1 {

	public static void main(String[] args) {

		Scanner tec = new Scanner(System.in);

 		int dato1, dato2, dato3, suma;

		System.out.println("Dame un número: ");
		dato1 = tec.nextInt();
		System.out.println("Dame un número: ");
		dato2 = tec.nextInt();
		System.out.println("Dame un número: ");
		dato3 = tec.nextInt();
		
		suma = dato1 + dato2 + dato3;
		
		System.out.println(dato1 + " + "+ dato2 + " + " + dato3 + " = " + suma);
		
	}
}
```