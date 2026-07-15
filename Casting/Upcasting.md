upcasting - расширение типов.

Если в результате присваивания мы двигаемся по цепочке наследования вверх (к типу Object), то это — расширение типа (оно же — восходящее преобразование или upcasting)

    class Animal {
        public void doAnimalActions() {}
    }
    class Cat extends Animal {
        public void doCatActions() {}
    }
    class Tiger extends Cat {
        public void doTigerActions() {}
    }

    Tiger tiger = new Tiger();
    Cat cat = new Tiger(); 
    Animal animal = new Tiger(); 
    Object obj = new Tiger();

Объект класса Tiger всегда можно спокойно присвоить переменной с типом класса-родителя.

Движение вверх приводит к более общему типу. Но при этом теряется возможность вызвать методы, которые были добавлены в класс при наследовании.

т.е нельзя вызвать метод объекта Tiger, только методы класса Animal при `Animal animal = new Tiger();`

