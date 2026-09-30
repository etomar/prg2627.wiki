Autor GabrielG

import java.util.Scanner;

public class SumaTres_2 {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in); 
System.out.println("introduce el primer numero:");
double numero = tec.nextDouble();

System.out.println("introduce el segundo numero:");
double numero2 = tec.nextDouble();

System.out.println("introduce el tercer numero:");
double numero3 = tec.nextDouble();

System.out.println("la suma de los 3 es igual a : "+(numero + numero2 + numero3));


    }
}