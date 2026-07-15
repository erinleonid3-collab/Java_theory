downcasting - сужение типа

Если в результате присваивания мы двигаемся по цепочке наследования вниз (к типу объекта), то это сужение типа(Нисходящее преобразование)

    class Animal {
        public void doAnimalActions() {}
    }
    class Cat extends Animal {
        public void doCatActions() {}
    }
    class Tiger extends Cat {
        public void doTigerActions() {}
    }

    Object obj = new Tiger();
    Animal animal = (Animal) obj; 
    Cat cat = (Cat) obj; 
    Tiger tiger = (Tiger) animal; 
    Tiger tiger2 = (Tiger) cat;

При сужении типа, нужно использовать оператор преобразования типа, то есть мы выполняем явное преобразование.

