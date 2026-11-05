```java
public static void eje4()
    {
        double nota;

        System.out.println("ingrese su nota: ");
        nota = tec.nextDouble();

        if(nota >= 9 && nota <= 10)
        {
            System.out.println("su nota es una A.");
        }
        else if(nota >= 8 && nota <= 9 )
        {
            System.out.println("su nota es B.");
        }
        else if(nota >= 6 && nota <= 7 )
        {
            System.out.println("su nota es C.");
        }
        else if(nota >= 1 && nota <= 5 )
        {
            System.out.println("su nota es D.");
        }
        else
        {
            System.out.println("ERROR: nota invalida");
        }
    }
```