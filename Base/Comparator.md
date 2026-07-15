Comparator — это интерфейс в Java, который позволяет определять пользовательский порядок сортировки объектов. Он используется, когда нужно отсортировать объекты по различным критериям, особенно когда класс не реализует интерфейс Comparable или требуется несколько вариантов сортировки.

Компаратор возвращает int в зависимости от сравнения объектов:
* отрицательный int (первый объект отрицательный, то есть меньше)
* положительный int (первый объект положительный, хороший, то есть больший)
* 0 - Объекты равны
Пример:


    Comparator<Person> byAge = new Comparator<Person>() {
        @Override
            public int compare(Person p1, Person p2) {
            return Integer.compare(p1.getAge(), p2.getAge());
        }
    };
Теперь метод compare будет сравнивать объекты по переменной Age

Comparator через анонимный внутренний класс:

    Comparator < String > comparator = new Comparator < String > () {
        public int compare(String obj1, String obj2) {
            return obj1.length() - obj2.length();
        }
    };
Comparator черезлямбду(сразу передаётся как объект в метод сортировки):

    Collections.sort(list, (obj1,obj2) ->
        obj1.length() - obj2.length();
    );
или

    .sorted(Comparator.comparing((функция которая извлекает ключ)Student::getRecordBookNumber)


Comparable — это интерфейс, входящий в пакет java.lang и используемый для сортировки классов на основе их естественного порядка. Интерфейс Comparable должен быть реализован в классе, который будет использоваться для сортировки. Этот класс можно сортировать на основе отдельных атрибутов, таких как идентификатор, имя, отдел и так далее. 

Класс, реализующий интерфейс Comparable, сравнивает себя с другими объектами. Реализованный класс предлагает пользовательскую реализацию int CompareTo(T var1) для пользовательской сортировки.

Пример:

    public class Student  implements Comparable<Student>{
    private Integer id;
    private String name;
    private String department;
    
        @Override
        public int compareTo(Student student) {
           return this.name.compareTo(student.name);
        }
    }
* Comparator.comparing(keyExtractor)-создание объекта определяющий порядок сортировки(keyExtractor-функция извлечения ключа)
* Comparator.comparing(keyExtractor, keyComparator)-создание объекта определяющий порядок сортировки(keyComparator- другой компаратор, который определит логику сравнения для этих полей)


* Comparator.nullsFirst(Вспомогательный компаратор) - Метод сначала проверяет объекты на null. Если один из них null, он считается «меньшим». Если оба не null, управление передается внутреннему компаратору.
* Comparator.nullsLast(Вспомогательный компаратор) - Метод сначала проверяет объекты на null. Если один из них null, он считается «большим». Если оба не null, управление передается внутреннему компаратору.

* Comparator.naturalOrder() -  — это статический метод в интерфейсе Comparator, который возвращает компаратор для сравнения объектов в их естественном порядке.

Пример ортировки по полю `getName` которая помещает null элементы в начало
        
        Comparator.comparing(
        Class::getName,
        Comparator.nullsFirst(Comparator.naturalOrder())
        )