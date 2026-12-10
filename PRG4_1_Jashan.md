```java
package UTILIDADES.MATES;

public class Sumar {

    public int suma(int a, int b) {
        return a + b;
    }

}




package UTILIDADES.MATES;

public class Potenciar {

    public int potencia(int base, int exponente) {
        return (int) Math.pow(base, exponente);
    }

}






package UTILIDADES; 





import UTILIDADES.MATES.Sumar; 
import UTILIDADES.MATES.Potenciar;


public class TestUtilidades { 



public static void main(String[] args) { 



Sumar s = new Sumar();

Potencia p = new Potencia ();




System.out.println( s.suma(2, 3) );



System.out.println( p.potencia(2,3 )  );


}

}

```