```java
//Fecha:23/10/26
// Autor: Itzel
// Acepta fecha en formato numérico y muestra por pantalla el mes en formato alfabético (Enero, Febrero,...).

import java.util.Scanner;
public class PRG2_11 {

    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);
  
        int mes;
        System.out.println("Introduzca el numero del mes(1-12): ");
        mes = tec.nextInt();
        String mesN = switch (mes) {
            case 1 -> "Enero";
            case 2 -> "Febrero";
            case 3 -> "Marzo";
            case 4 -> "Abril";
            case 5 -> "Mayo";
            case 6 -> "Junio";
            case 7 -> "Julio";
            case 8 -> "Agosto";
            case 9 -> "Septiembre";
            case 10 -> "Octubre";
            case 11 -> "Noviembre";
            case 12 -> "Diciembre";
            default -> "Número inválido";
        };
        System.out.println( mesN);
        tec.close();
    }
}