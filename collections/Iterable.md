Iterable – это базовый интерфейс для всех коллекций в Java. Он предоставляет метод iterator(), который возвращает объект
типа Iterator, необходимый для перебора элементов коллекции. Позволяет любому классу стать «обходным» (iterable). Имеет
два метода:

* iterator <T> iterator();
* void forEach(Consumer<? super T> action)
  Цикл for-each не может удалять элементы коллекции, по этому для этого лучше использовать iterator

Iterable<T> делает объект совместимым с for-each циклом (for (T item : collection)).

Для добавления в свой класс:

    public class Team implements Iterable<String> {
        private List<String> players = new ArrayList<>();
        ...
        @Override
        public Iterator<String> iterator() {
        return players.iterator(); // просто делегируем списку
        }
    }

предоставляет три ключевых метода для работы с элементами:

| Методы            | Описание                                                                             |
|-------------------|--------------------------------------------------------------------------------------|
| E next()          | возвращает следующий элемент коллекции                                               |
| boolean hasNext() | возвращает true, если в коллекции есть следующий элемент                             |
| void remove()     | удаляет из базовой коллекции последний элемент, который был возвращен методом next() |

_Если вызывать remove до `next` или дважды подряд, будет брошено `IllegalStateException`_

И нжен для цикла `for (String s : list)`

Пример:

    Iterator<String> it = set.iterator();
    while (it.hasNext())
    {
      String str = it.next();
      if (str.equals("Hello"))
        it.remove();
    }