Final - ключевое слово для создания неизменяемых (immutable) объектов.

## **final для переменных**

Делает переменную неизменяемой после инициализации.

Пример:

    public class Circle {
    private final double radius;
    
        public Circle(double radius) {
            this.radius = radius; // ✅ можно инициализировать в конструкторе
        }
        
        // После этого radius НЕЛЬЗЯ изменить
    }

_final переменная может быть static (глобальная константа принадлежащая классу должна быть public ) и Non-Static (константа принадлежащая объекту)._

final запрещает переприсваивание ссылки, но не защищает содержимое объекта.

Пример:

    final List<String> names = new ArrayList<>();
    names.add("Alice"); // ✅ разрешено! Список изменяется
    names = new ArrayList<>(); // ❌ запрещено! Переприсвоение ссылки

Чтобы сделать объект по-настоящему неизменяемым, нужно:
* Использовать final для поля
* Использовать immutable-коллекции (List.of(), Collections.unmodifiableList)
* Или создавать defensive copies

## **final для методов**

Запрещает переопределение метода в подклассах.

Пример:

    class Parent {
        public final void greet() {
            System.out.println("Привет!");
        }
    }
    
    class Child extends Parent {
        @Override
            public void greet() { // ❌ Ошибка: cannot override final method
        }
    }

Зачем это нужно?
* Защитить критическую логику от изменения
* Обеспечить инварианты класса
* Улучшить производительность (JVM может инлайнить final-методы)

## **final для классов**

Запрещает наследование от этого класса.

Пример:

    public final class String {
        // ... реализация
    }
    
    // Попытка наследовать:
    class MyString extends String { } // ❌ Ошибка: cannot inherit from final 'String'

## **final в анонимных классах и лямбдах**

В Java локальные переменные, используемые в анонимных классах или лямбдах, должны быть effectively final (фактически неизменяемыми).

Пример:

    void example() {
        int x = 10;
        // x = 20; // ← если раскомментировать — ошибка!
    
        Runnable r = () -> System.out.println(x); // OK, x effectively final
    }