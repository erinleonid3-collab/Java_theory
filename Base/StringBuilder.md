StringBuilder — это изменяемый (mutable) класс для работы со строками, находящийся в пакете java.lang. Его главная
задача: эффективно формировать и модифицировать строки без создания лишних объектов.

Обычные строки неизменяемы, в циклах при активном изменении строки это приводит к :

* Огромному количеству мусора в куче
* Падению производительности (аллокации + сборка мусора)
* Росту потребления памяти

StringBuilder решает эту проблему, храня символы в изменяемом буфере и модифицируя его "на месте".

    StringBuilder sb = new StringBuilder("Hello");

| Метод                                                         | Описание                                                                                                     |
|---------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| `StringBuilder` append(obj)                                   | Преобразовывает и добавляет в конец строки obj                                                               |
| `StringBuilder` insert(int index, obj)                        | Вставляет obj после index символа                                                                            |
| `StringBuilder` delete(int start, int end)                    | Удаляет символы в диапазоне start, end                                                                       |
| `StringBuilder` deleteCharAt(int index)                       | Удаляет один символ по индексу.                                                                              |
| `StringBuilder` setLength(int newLength)                      | Устанавливает новую длину. Если newLength < length → обрезает. Если > → дополняет нулевыми символами \u0000. |
| `StringBuilder` replace(int start, int end, String str)       | Заменяет диапазон [start, end) на строку str.                                                                |
| `StringBuilder` setCharAt(int index, char ch)                 | Заменяет символ по индексу на ch.                                                                            |
| `int` indexOf(String str)                                     | Индекс первого вхождения. -1 если нет.                                                                       |
| `int` indexOf(String str, int fromIndex)                      | Поиск с конца.                                                                                               |
| `int` lastIndexOf(String str) / lastIndexOf(..., int)         | Поиск начиная с fromIndex.                                                                                   |
| `int` indexOf(int ch) / lastIndexOf(int ch)                   | Поиск символа (как int).                                                                                     |
| `StringBuilder` reverse()                                     | Разворачивает содержимое на месте. Возвращает this.                                                          |
| `String`  toString()                                          | Создаёт новый неизменяемый String                                                                            |
| `String` substring(int start) / substring(int start, int end) | Возвращает String (подстроку).                                                                               |
| `CharSequence` subSequence(int start, int end)                | Возвращает CharSequence (внутренне тот же substring).                                                        |
| `int`  length()                                               | Текущее количество символов.                                                                                 |
| `char` charAt(int index)                                      | Возвращает символ по индексу.                                                                                |
| `int` capacity()                                              | Возвращает текущий размер внутреннего массива.                                                               |
| `void` ensureCapacity(int min)                                | Гарантирует, что capacity ≥ min. Ускоряет последующие append.                                                |
| `void` trimToSize()                                           | Уменьшает capacity до length (освобождает память).                                                           |


Сравнение: String vs StringBuilder vs StringBuffer

| Критерий           | String                                | StringBuilder                     | StringBuffer                                               |
|--------------------|---------------------------------------|-----------------------------------|------------------------------------------------------------|
| Изменяемость       | Immutable                             | Mutable                           | Mutable                                                    |
| Потокобезопасность | Да (по факту)                         | Нет                               | (методы synchronized)                                      |
| Производительность | Низкая при модификациях               | Высокая                           | Средняя (из-за sync)                                       |
| Когда использовать | Константы, ключи, неизменяемые данные | Циклы, построение текста, парсинг | Легаси-код, многопоточная сборка без внешней синхронизации |

_Правило 2026 года: в 99% случаев используйте StringBuilder. StringBuffer оставлен только для потокобезопасности._

Лучшие практики:

1. Инициализируйте capacity заранее вместо множественных расширений массива.
    * StringBuilder sb = new StringBuilder(40000)
2. Не создавайте StringBuilder внутри цикла. Один экземпляр на весь цикл.
3. toString() создаёт новый String. Многократные вызовы = лишние аллокации.
4. StringBuilder не переопределяет equals() и hashCode(). equls сравнивает ссылка а не значения.

   a.equals(b); // false!
   a.toString().equals(b.toString()); // true


