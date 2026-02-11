# Clase-1-Java-Maven-
4. Investigación: Arreglos en Java
4.1 ¿Cómo se declara un arreglo en Java?
Un arreglo en Java es una estructura de datos que permite almacenar múltiples valores del mismo tipo en una sola variable. Los arreglos tienen un tamaño fijo que se define al momento de su creación.
Existen varias formas de declarar e inicializar un arreglo:
Forma 1: Declarar el arreglo indicando su tamaño
int[] numeros = new int[5];
En este caso, el arreglo tiene cinco posiciones y sus valores iniciales son cero por defecto.
Forma 2: Declarar e inicializar el arreglo al mismo tiempo
int[] valores = {1, 2, 3, 4, 5};
Aquí Java asigna automáticamente el tamaño y los valores del arreglo.
4.2 Métodos y utilidades principales para arreglos (java.util.Arrays)
La clase Arrays proporciona métodos útiles para trabajar con arreglos. Para utilizarla se debe importar:
import java.util.Arrays;
1. Arrays.sort()
Ordena los elementos del arreglo de menor a mayor.
int[] numeros = {5, 2, 9, 1};
Arrays.sort(numeros);
System.out.println(Arrays.toString(numeros));
2. Arrays.binarySearch()
Busca un elemento dentro de un arreglo ordenado.
int[] numeros = {1, 2, 3, 4, 5};
int posicion = Arrays.binarySearch(numeros, 3);
3. Arrays.copyOf()
Copia un arreglo y permite definir un nuevo tamaño.
int[] original = {1, 2, 3};
int[] copia = Arrays.copyOf(original, 5);
4. Arrays.fill()
Llena todas las posiciones del arreglo con un mismo valor.
int[] numeros = new int[4];
Arrays.fill(numeros, 7);
5. Arrays.equals()
Compara dos arreglos y verifica si son iguales.
int[] a = {1, 2, 3};
int[] b = {1, 2, 3};
System.out.println(Arrays.equals(a, b));
Método adicional: Arrays.toString()
Permite imprimir el contenido del arreglo de forma legible.
System.out.println(Arrays.toString(numeros));

4.3 ¿Cómo se recorren los arreglos en Java?
Existen diferentes formas de recorrer un arreglo:
1. For tradicional
int[] valores = {10, 20, 30};
for (int i = 0; i < valores.length; i++) {
    System.out.println(valores[i]);
}
2. For-each
for (int valor : valores) {
    System.out.println(valor);
}
3. Streams
Arrays.stream(valores).forEach(v -> System.out.println(v));

4.4 Diferencias entre arreglos y ArrayList en Java
Los arreglos y los ArrayList son estructuras para almacenar datos, pero tienen diferencias importantes:
•	Los arreglos tienen tamaño fijo, mientras que los ArrayList son dinámicos.
•	Los arreglos pueden almacenar tipos primitivos (int, double), mientras que los ArrayList usan clases envolventes (Integer, Double).
•	ArrayList ofrece más métodos como add(), remove() y size().
•	Los arreglos son más rápidos, pero menos flexibles.
•	Se recomienda usar arreglos cuando el tamaño es conocido y ArrayList cuando el tamaño puede cambiar.
Ejemplo de ArrayList:
ArrayList<Integer> lista = new ArrayList<>();
lista.add(10);
lista.add(20);




