### Stack trace

Stack trace - cписок, состоящий из текущего метода, метода, который его вызвал, его вызвавшего метода и т.д

    StackTraceElement[] methods = Thread.currentThread().getStackTrace();

Или

    Thread current = Thread.currentThread();
    StackTraceElement[] methods = current.getStackTrace();

.getStackTrace(); Возвращает массив элементов с информацией о текущей нити(потоке выполнения)

### StackTraceElement

Класс StackTraceElement - создан для того, чтобы хранить информацию по одному элементу stack trace — т.е. по одному
методу из StackTrace

| Метод                       | Описание                                                      |
|-----------------------------|---------------------------------------------------------------|
| `String` getClassName()     | Возвращает имя класса                                         |
| `String` getMethodName()    | Возвращает имя метода                                         |
| `String` getFileName()      | Возвращает имя файла (в одном файле может быть много классов) |
| `int`    getLineNumber()    | Возвращает номер строки в файле, в которой был вызов метода   |
| `String` getModuleName()    | Возвращает имя модуля (может быть null)                       |
| `String` getModuleVersion() | Возвращает версию модуля (может быть null)                    |

Пример:

    for(StackTraceElement info: methods){   //цикл пройдёт по каждому элементу массива с информацией о методах
        System.out.println(info.getClassName());    //имя класса
        System.out.println(info.getMethodName());   //имя метода

    }

Когда в программе происходит ошибка и создается исключение, в Stack Trace записывается текущий stack trace: массив,
состоящий из списка методов начиная с метода main и заканчивая методом, где произошла ошибка

Пример трассировки:

    Exception in thread "main" java.lang.NullPointerException: Cannot invoke "String.length()" because "str" is null
        at com.example.Main.process(Main.java:15)
        at com.example.Main.calculate(Main.java:10)
        at com.example.Main.main(Main.java:5)

| Строка                                      | Что означает                                           |
|---------------------------------------------|--------------------------------------------------------|
| Exception in thread "main"                  | Ошибка произошла в главном потоке                      |
| java.lang.NullPointerException              | Тип исключения (что случилось)                         |
| Cannot invoke...                            | Сообщение ошибки (детали)                              |
| at com.example.Main.process(Main.java:15)   | Где ошибка (метод, файл, строка) ← СМОТРИ СЮДА ПЕРВЫМ! |
| at com.example.Main.calculate(Main.java:10) | Кто вызвал process в котором произошла ошибка          |
| at com.example.Main.main(Main.java:5)       | С чего всё началось                                    |

Что делать:
* Открой Main.java
* Перейди на строку 15
* Посмотри в чём ошибка
* Добавь проверку
