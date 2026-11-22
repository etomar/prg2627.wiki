```java
public class Ejercicio2 {
    private double dinero;
    private double cambio;
    
    public void setDinero(double d){//Dolares
        dinero = d;
    }
    public double getDolares(){
        return dinero;
    }

    public double dolaresToEuros(){//Cambio a Euros
        dinero *= cambio;
        return dinero;
    }

    public double eurosToDolares(){//Cambio a Dolares
        dinero /= cambio;
        return dinero;
    }

    //Prints
    public void printCambioDolares(){
        System.out.println("Tu cambio a euros es de: " + dolaresToEuros());
    }
    public void printCambioEuros(){
        System.out.println("Tu cambio a dolares es de: " + eurosToDolares());
    }

    //Constructor
    Ejercicio2(){
        cambio = 1.36;
    }
    Ejercicio2(double c_d){
        cambio = c_d;
    }
}

import java.util.Scanner;
public class Test_Ejercicio2 {
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);
        double cambio;
        double dinero;

        System.out.print("¿cuanto cambio quieres dar? [Vacio = default(1.36)]: ");
        cambio = dato.nextDouble();

        Ejercicio2 Cambio = new Ejercicio2(cambio);

        System.out.println("¿Cuanto dinero quieres establecer?: ");
        dinero = dato.nextDouble();
        Cambio.setDinero(dinero);

        Cambio.printCambioDolares();
        Cambio.printCambioEuros();
    }
}
```