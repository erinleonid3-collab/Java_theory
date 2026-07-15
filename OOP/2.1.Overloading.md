## Перегрузка — это создание нескольких методов с одним именем, но разной сигнатурой (разное количество, типы или порядок параметров).

Пример:

    public class Calculator {

        public int add(int a, int b) {
            return a + b;
        }
    
        public double add(double a, double b) {
            return a + b;
        }
    
        public int add(int a, int b, int c) {
            return a + b + c;
        }
    }

Все три метода называются add, но:

Первый работает с двумя int

Второй — с двумя double

Третий — с тремя int

_Нельзя перегружать по возвращаемому значению. Только по колличеству, типу и порядку параметров._

Перегрузка конструкторов

Пример:

public class Person {
private String name;
private int age;

        // Конструктор по умолчанию
        public Person() {
            this("Unknown", 0); // вызов другого конструктора
        }
    
        // Конструктор с именем
        public Person(String name) {
            this(name, 0);
        }
    
        // Полный конструктор
        public Person(String name, int age) {
            this.name = name;
            this.age = age;
        }
    }

Используется this(...) для вызова другого конструктора в первой строке.

