
```java
public class Temperatura{

    private double temp;

    public double getTemp(){

        return temp;

    }

    public void CelsiusToFarenheit(double cf){

        temp = cf * 1.8 + 32.0;
        System.out.println("Tu temperatura en celsius son " + temp + " en farenheit");

    }

    public void FarenheitToCelsius(double fc){

        temp = fc - 32.0 / 1.8;
        System.out.println("Tu temperatura en celsius son " + temp + " en celsius");

    }

    Temperatura (double t){

        temp = t;

    }

}



import java.util.Scanner;
public class TestTemperatura{
    public static void main (String[] args){
        Scanner tec = new Scanner (System.in);

        System.out.println("Temperatura:");
        double temp = tec.nextInt();

        Temperatura elegida;
        elegida = new Temperatura(temp);

        elegida.CelsiusToFarenheit(temp);
        elegida.FarenheitToCelsius(temp);

    }
}
```