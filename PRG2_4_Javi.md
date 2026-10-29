´´´Java

import java.util.Scanner;

public class PRG2_04_Javi {
    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);
        
        int nota;

        System.out.println("Escribe tu nota en su valor entero");
            nota = tec.nextInt();
          
        String NotaLetra = switch (nota) {
            case 0 -> "0";
            case 1 -> "J";
            case 2 -> "I";
            case 3 -> "H";
            case 4 -> "G";
            case 5 -> "F";
            case 6 -> "E";
            case 7 -> "D";
            case 8 -> "C";
            case 9 -> "B";
            case 10 -> "A";
            default -> "Se requiere un valor entero entre 0 y 10";
        };
        System.out.println("La nota es "+NotaLetra);

        tec.close();
    }
}