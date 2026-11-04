```java
public class Ejercicio4 {
    public static void main(String[] args) {
        int max = 1500;
        int suma = 0;
        
          //Con un For
        for(int i = 3; i <= 1500;i += 4){
            suma += i;
        }
            System.out.println(suma);
        
            
        /* //Con un While
        int i_while = 3;
        while(suma <= max){
            i_while += suma; //"i_while" suma con "suma" para que el resultado sea 3
            suma += 4;  //Aqui "suma" se suma 4 para que sea 7 para que cuando vuelva sume con "i_while"
        }
        System.out.println(i_while);
        */
    }
}
```