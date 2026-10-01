```Java
//Autor MarcosH

package Clase.Programacion;

import java.util.Scanner;

public class Llamada {
    public static void main(String[] args) {
       
        int minutos; 
        int coste;

        Scanner teclado = new Scanner(System.in);

        System.out.print("Introduce la duración de la llamada en minutos: ");

        minutos = teclado.nextInt();

        coste = 12 + Math.max(0, minutos - 3) * 9;

        System.out.println("El coste de la llamada es: " + coste + " céntimos.");

        teclado.close();
    }
}

```