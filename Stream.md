Stream — это абстракция над последовательностью элементов, позволяющая описывать операции фильтрации, преобразования,
агрегации и поиска в декларативном стиле.

Stream не меняет исходную коллекцию/массив

Как создать Stream:

    Stream<T> stream = objName.stream(); 

| Источник                 | Код                                                              |
|--------------------------|------------------------------------------------------------------|
| Коллекция                | list.stream() / list.parallelStream()                            |
| Массив                   | Arrays.stream(arr) / Stream.of(arr)                              |
| Отдельные элементы       | Stream.of("A", "B", "C")                                         |
| Бесконечные/генерируемые | Stream.generate(Math::random) / Stream.iterate(0, n -> n + 1)    |
| Файлы/IO                 | Files.lines(path) / BufferedReader.lines()                       |
| Регулярные выражения     | Pattern.compile(",").splitAsStream(str)                          |
| Примитивы                | IntStream.range(1, 10), LongStream.of(), DoubleStream.generate() |

Создание потока:

1. Создание пустого потока с помощью метода Stream.empty()

         Stream<String> str = Stream.empty();

2. Создание потока с использованием метода Stream.builder() с экземпляром Stream.Builder

          Stream.Builder<Integer> numBuilder = Stream.builder(); 
          numBuilder.add(1).add(2).add( 3);
          Stream<Integer> numStream = numBuilder.build();

3. Создание потока с указанными значениями с помощью метода Stream.of()

          Stream<Integer> numStream = Stream.of(1, 2, 3);

4. Объединение двух существующих потоков с помощью метода Stream.concat()

          Stream<Integer> combinedStream = Stream.concat( numStream1, numStream2);
Есть две формы записи аргумента:
1. Лямбда-выражение. `map(s -> s.toUpperCase())` - сделай что-то с s
2. Ссылка на метод. `(String::toUpperCase)` - вызови готовый метод
   * ClassName::instanceMethod
   * object::instanceMethod
   * ClassName::staticMethod
   * ClassName::new

Операции:

1. **Промежуточные (Intermediate).** Возвращают Stream<T>, ленивые, могут комбинироваться.
   * filter(Predicate) - Отбор элементов по условию 

           .filter(n -> n % 2 == 0) //оставит только чётные числа
   
   *  map(Function) - Преобразование каждого элемента в новый объект

            .map(n -> n*2)//умножит все объекты на 2
            .map(String::length)//реобразует пток String в поток int(длина строк)
            .map(Integer::parseInt)//преобразует объекты String в int
   * distinct() - удаляет дубликаты 
   * peek(Consumer)- совершает операцию над объектом не меняя его
   * sorted() - сортирует элементы потока (требует Comparable)
     * 
     * Comparator.comparing(функция, компаратор_который сравнивает извлечённые ключи)
   * sorted(Comparator) - сортирует поток согласно переданному правилу сравнения

            .sorted(Comparator.comparingInt(String::length))//Сортирует эелменты по их длине
   * flatMap(Function) - Преобразование + "разворачивание" вложенных коллекций

            .flatMap(List::stream) - делает из списка списков плоский список
   * limit(n) - оставляет n элементов в начале, остальные отсекает
   * skip(n) - пропускает n элементов в начале, остальные оставляет


   

2. **Терминальные (Terminal).** Запускают выполнение пайплайна, возвращают результат или void. После вызова поток
   закрывается.
   * forEach() перебор и выполнение функции для каждого элемента.  (без гарантий порядка в параллельном режиме)
   * collect(Collector) - Сборка в коллекцию
      * Collector - готовые стратегии сбора:
        * Сбор в коллекции (toList, toSet, toCollection) - `.collect(Collectors.toSet());`
          * `toCollection(типКоллекции)` - соберёт строку в выбранную коллекцию
        * Сбор в строку (joining) - `Collectors.joining(", ", "[", "]")` Аргументы: разделитель, префикс, суффикс
        * Сбор в карту (toMap) - `Collectors.toMap(User::getName(ключ), User::getAge(значение), (oldValue, newValue) -> oldValue // Что делать при конфликте? (оставить старое)))` альтернативная форма записи: `Collectors.toMap(x->x(ключ),x->x.length()(значение)`
        * Группировка (groupingBy) - 
        * Разбиение (partitioningBy) - `.collect(Collectors.partitioningBy(n -> n % 2 == 0))// true: [2, 4, 6], false: [1, 3, 5]`
        * Статистика (summarizing..., averaging...)
        * Кастомные коллекторы - `Collector.of()`
   * reduce() - Свёртка в одно значение - выполняет терминальные операции возвращая резултат. 
   * count() - Возвращают колличество элементов
   * min(), max(Comparator<T>) - Возвращают минимальный или максимальный элемент(Тип Optional)
   * anyMatch(), allMatch(), noneMatch() - терминальные операции короткого замыкания
      * anyMatch() - Проверяет, существует ли хотя бы один элемент, проходящий проверку.
      * allMatch() - Проверяет, соответствуют ли все элементы условию.
      * noneMatch() - Проверяет, что ни один элемент не соответствует условию
   * findFirst(), findAny() - Вовзвращают первый/случайный элемент(Типа Optional) потока. (Короткое замыкание)

Короткое замыкание - прерывает поток как только один эдемент удоволетворяет условию





