import java.util.Scanner;

public class SumaTres {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in); 
System.out.println("introduce el primer numero:");
int numero = tec.nextInt();

System.out.println("introduce el segundo numero:");
int numero2 = tec.nextInt();

System.out.println("introduce el tercer numero:");
int numero3 = tec.nextInt();

System.out.println("la suma de los 3 es igual a : "+(numero + numero2 + numero3));


    }
}