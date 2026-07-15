Оператор `obj instanceof Class` проверяет является ли obj классом, потомком или имплементирует интерфейс Class

Возвращает true если `o` имеет указанный тип

    Object o = new Integer(3);
    boolean isInt = o instanceof Integer;

Вернёт true если `o` имеет указанный тип

Пример с наследованием:

    class Cat extends Animal {}
    Object o = new Cat();  //true 
    boolean isCat = o instanceof Animal;  //true 
