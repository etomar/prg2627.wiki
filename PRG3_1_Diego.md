```java
public class Ejercicio1 {
    private double temp;

    public void setTemp(double t){//Celsius
        temp = t;
    }
    public double getTemp(){
        return temp;
    }

    public double celsiusToFaren(){
        temp = (temp * 1.8) + 32;
        return temp;    
    }
    public double farenToCelcius(){
        temp = (temp - 32) / 1.8;
        return temp;
    }

    public void printCelcius(){
        System.out.println("De Farenheit a Celsius: " + farenToCelcius());
    }
    public void printFaren(){
        System.out.println("De Celsius a Farenheit: " + celsiusToFaren());
    }
}

import java.util.Scanner;
public class Test_ejercicio1 {
    public static void main(String[] args) {
        Ejercicio1 Temperatura = new Ejercicio1();
        Scanner dato = new Scanner(System.in);

        char tipo;
        double temp;

        System.out.println("¿Que temperaturas vas a introducir? [F = Farenheit / C = Celsius]: " );
        tipo = dato.next().charAt(0);

         System.out.println("Establece la temperatura para pasarla a Farenheit: ");
        temp = dato.nextDouble();
        Temperatura.setTemp(temp);

        if(tipo == 'C'){ //Si da grados en Celsius
            Temperatura.printFaren();
        }
        else if(tipo == 'F'){ //Si da grados en Farenheit
            Temperatura.printCelcius();
        }
    }
}
```