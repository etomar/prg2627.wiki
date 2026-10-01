```java
public class Main {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);
        double primer_numero ;
        double segundo_numero ;
        
      System.out.println("dame un el primer numero");
      primer_numero  = tec.nextDouble();
      System.out.println("dame un el segundo numero");
      segundo_numero  = tec.nextDouble();
      double suma = primer_numero + segundo_numero;
      double resta = primer_numero - segundo_numero;
      double multiplicacion = primer_numero * segundo_numero;
      double division = primer_numero / segundo_numero;
      System.out.println("la suma es: " + suma);
      System.out.println("la resta es: " + resta);
      System.out.println("la multiplicación es: " + multiplicacion);
      System.out.println("la división es: " + division);
    }
}
```