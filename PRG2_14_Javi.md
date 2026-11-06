```Java
import java.util.Scanner;

public class PRG2_14_Javi {
    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        String palabra;

        System.out.println("Dame una palabra de 5 carácteres para ver si es un palíndromo.");
        palabra = tec.nextLine(); 

        if (palabra.length() !=5) 
            System.out.println("La palabra debe tener 5 carácteres.");
        else
            if (palabra.charAt(0) == palabra.charAt(4) && palabra.charAt(1) == palabra.charAt(3)) 
                System.out.println("La palabra es un palíndromo.");
            else
                System.out.println("La palabra no es un palíndromo.");

        tec.close();
                
        }
            
    }