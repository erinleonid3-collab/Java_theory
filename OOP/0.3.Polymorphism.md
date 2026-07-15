**Полиморфизм — это возможность работать с несколькими типами так,
будто это один и тот же тип. При этом поведение объектов будет разным в зависимости от
типа, к которому они принадлежат.**

Родительская ссылка может указывать на объект любого дочернего класса, и при вызове метода будет выполнена реализация именно того класса, к которому относится объект.
Это называется динамическим связыванием (dynamic binding) или поздним связыванием (late binding) — решение о том, какой метод вызывать, принимается во время выполнения, а не компиляции.

_Как реализуется полиморфизм в Java?_

В Java полиморфизм достигается через:
Наследование + переопределение методов (@Override)
Интерфейсы

**Пример 1: Наследование и переопределение:**

    public class Animal {
        public void makeSound() {
            System.out.println("Животное издаёт звук");
        }
    }

    public class Dog extends Animal {
        @Override
        public void makeSound() {
            System.out.println("Гав-гав!");
        }
    }

    public class Cat extends Animal {
        @Override
        public void makeSound() {
            System.out.println("Мяу!");
        }
    }
    public class Main {
        public static void main(String[] args) {
            Animal myPet1 = new Dog(); // ← родительская ссылка, дочерний объект
            Animal myPet2 = new Cat();

            myPet1.makeSound(); // Вывод: Гав-гав!
            myPet2.makeSound(); // Вывод: Мяу!
        }
    }

**Пример 2: Через интерфейс**

    public interface Drawable {
        void draw();
    }
    public class Circle implements Drawable {
        @Override
        public void draw() {
            System.out.println("Рисую круг");
        }
    }
    
    public class Rectangle implements Drawable {
        @Override
        public void draw() {
            System.out.println("Рисую прямоугольник");
        }
    }
    public class Main {
        Drawable shape1 = new Circle();
        Drawable shape2 = new Rectangle();
        
        shape1.draw(); // Рисую круг
        shape2.draw(); // Рисую прямоугольник
    }

Важные нюансы
**Поля не полиморфны!**
  
    class Parent { int x = 1; }
        
    class Child extends Parent { int x = 2; }
        
    Parent obj = new Child();
    System.out.println(obj.x); // Выведет 1, а не 2!

→ Поля определяются по типу ссылки, а не по объекту.

2. **Приватные и статические методы не участвуют в полиморфизме**
   static методы — связываются на этапе компиляции
   private — недоступны для переопределения

3. **Конструкторы не полиморфны**
   В конструкторе super() вызывается всегда конкретный метод родителя.



