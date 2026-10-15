```java

import java.util.Scanner;

public class PRG1_11_David

{
    public static void main (String args[]) 
    
    {

    // Variables

    double capital;
    double interes;
    double tiempo;
    double intereses;


    // Programa

    Scanner tec = new Scanner(System.in);

    System.out.println("Dame el capital C en euros depositado en el banco: ");
    capital = tec.nextDouble();

    System.out.println("Dame el interés R un tanto por ciento: ");
    interes = tec.nextDouble();

    System.out.println("Dame el tiempo T en años: ");
    tiempo = tec.nextDouble();

    intereses = (capital > 0 && interes >= 0 && tiempo >= 0) ? (capital * interes * tiempo) / 100 : Double.NaN;

    System.out.println("Los intereses que recibirá transcurridos los " + tiempo + " años son: " + intereses + " euros");

    tec.close();

    }
    
}