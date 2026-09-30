import java.util.Scanner;

public class dosGGM {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in); 
System.out.println("introduce el primer numero:");
double numero = tec.nextDouble();

System.out.println("introduce el segundo numero:");
double numero2 = tec.nextDouble();

System.out.println("total  : "+ (numero + numero2));
System.out.println("total  : "+ (numero - numero2));
System.out.println("total  : "+ (numero * numero2));
System.out.println("total  : "+ (numero / numero2));
    }
}