```java
package UtilidadesMates;

public class Sumar {
    public int suma (int a, int b){
        return a + b;
    }
}

package UtilidadesMates;

public class Potenciar {
   public int potencia(int a, int b){
        double operacion = Math.pow(a, b);
        return (int) operacion;
   } 
}

package UtilidadesMates;

public class Test_Utilidades{
    public static void main (String[] Args){
       Sumar suma = new Sumar();
       Potenciar potencia = new Potenciar();
       
       System.out.println("La suma de 2 numeros: " + suma.suma(7,2));
       System.out.println("La potencia de numero elevado a otro: " + potencia.potencia(4,2));
    }
}
```