````Java
import java.util.Scanner;

public class PRG2_7_Javi {

    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        char nota;

        System.out.println("Introduce el carácter inicial de una nota (I, s, B, N o S)");
        nota = tec.nextLine().charAt(0);

        switch (nota) {
                case 'S': System.out.println("La nota es: Sobresaliente."); break;
                case 'N': System.out.println("La nota es: Notable."); break;     
                case 'B': System.out.println("La nota es: Bien."); break;
                case 's': System.out.println("La nota es: Suficiente."); break;
                case 'I': System.out.println("La nota es: Insuficiente."); break;
                default: System.out.println("Introduce un carácter válido");
        }
  
        tec.close();
    }
}