# Интерфейс
— это контракт (договор), который определяет, какие методы должен реализовать класс, но не говорит, как именно их реализовывать.
В Java интерфейс объявляется с помощью ключевого слова interface.

_Интерфейс описывает роль, а не сущность_

Пример:

    public interface Drawable {
        void draw();
    }
Этот интерфейс говорит: «Любой класс, который хочет быть Drawable, обязан иметь метод draw() без параметров и без возвращаемого значения».

**Можно реализовать несколько интерфейсов:**

    class MyClass implements Drawable, Movable, Resizable { ... }

## Что можно (и нельзя) в интерфейсе?

* До Java 8: только публичные абстрактные методы (без тела).
* Начиная с Java 8:

**Можно добавлять default-методы** (с реализацией по умолчанию):

    default void resize() {
        System.out.println("Изменяю размер");
    }

Дефолтные методы интерфейсов можно переопределять.

**И статические методы:**

    static void info() {
        System.out.println("Это интерфейс Drawable");
    }

Но поля в интерфейсе всегда public static final (т.е. константы).

В отличии от наследования, интерфейсы необходимо использовать при отношении "умеет делать" (can-do / behaves-as), когда тебе нужно определить общее поведение, которое могут реализовать совершенно разные объекты.

Можно наследоваться от одного или нескольких интерфейсов.
## Пример:
создаём интерфейс Messenger

    public interface Messenger{
абстрактные методы

        public void sendMessage();

        public void getMessage();
    }
создаем два класса имплементируя этот интерфейс 

    public class Telegram implements Messenger {
    
        public void sendMessage() {
    
            System.out.println("Отправляем сообщение в Telegram!");
        }
    
         
    }

    public class WhatsApp implements Messenger {
    
        public void sendMessage() {
    
            System.out.println("Отправляем сообщение в WhatsApp!");
        }
    
         
    }
Создаём класс Client

    public class Client {
В классе Clietn создаём внутреннее поле (контракт на поведение)

        private Messenger messenger;
В это поле передаём необходимый мессенджер (класс)

        public void setMessenger(Messenger messenger) {
            this.messenger = messenger;
        }
 Метод для отправки сообщения от имени клиента через выбранный мессенджер (проверяя не пустая ли переменная messenger)


    public void sendMessage() {
            if (messenger != null) {messenger.sendMessage();} else {
                System.out.println("Мессенджер не установлен!");
            }
        }
    }

### Реализация:

   

Создаем объект

    Client client = new Client();
Передаём в метод setMessenger переменную(класс интерфейса Messenger)

    client.setMessenger(new Telegram());
    client.sendMessage(); // Вызовется метод sendMessage() из класса Telegram
Передаём в метод setMessenger другую переменную

    client.setMessenger(new WhatsApp());
    client.sendMessage(); // Вызовется метод sendMessage() из класса WhatsApp


