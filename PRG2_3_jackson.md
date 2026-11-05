```java
public static void eje3()
    {
    
        System.out.println("Introduzca un número: ");
        int num1 = tec.nextInt();
        System.out.println("Introduzca un número: ");
        int num2 = tec.nextInt();
        System.out.println("Introduzca un número: ");
        int num3 = tec.nextInt();

        
        if (num1 <= num2 && num1 <= num3)
        {
            if (num2 <= num3)
            {
                System.out.println("Ordenados de forma ascendente: " + num1 + ", " + num2 + ", " + num3);
            }
            else
            {
                System.out.println("Ordenados de forma ascendente: " + num1 + ", " + num3 + ", " + num2);
            }
        }

        else if (num2 <= num1 && num2 <= num3)
            {
            if (num1 <= num3)
            {
                System.out.println("Ordenados de forma ascendente: " + num2 + ", " + num1 + ", " + num3);
            }
            else
            {
                System.out.println("Ordenados de forma ascendente: " + num2 + ", " + num3 + ", " + num1);
            }
        }
        else
        {
            if (num1 <= num2)
            {
                System.out.println("Ordenados de forma ascendente: " + num3 + ", " + num1 + ", " + num2);
            } 
            else
            {
                System.out.println("Ordenados de forma ascendente: " + num3 + ", " + num2 + ", " + num1);
            }
        }
    }
```