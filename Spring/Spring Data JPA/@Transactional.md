Аннотация @Transactional в Java (Spring Framework) автоматически управляет транзакциями базы данных (начало, фиксация или откат при ошибке), обеспечивая целостность данных.

        @Service
        public class BankService {
        
            @Autowired
            private AccountRepository accountRepository;
        
            @Transactional // Любая ошибка внутри метода отменит ВСЕ изменения в БД!
            public void transferMoney(Long moneyFromId, Long moneyToId, double amount) {
                accountRepository.decreaseBalance(moneyFromId, amount);
                
                // Если тут вылетит RuntimeException, баланс первого аккаунта вернется в исходное состояние!
                accountRepository.increaseBalance(moneyToId, amount); 
            }
        }

Когда ты вызывается метод transferMoney, Spring создает прокси-объект и делает следующее:
1. Перехватывает вызов метода.
2. Открывает транзакцию в базе данных (Connection.setAutoCommit(false)).
3. Выполняет твой метод.
4. Если метод завершился успешно - подтверждает транзакцию (Connection.commit()).
5. Если в процессе вылетело исключение - откатывает всё назад (Connection.rollback()).

## Способы обратиться вы звать транзакцию:
1. Внедрение самого себя через @Lazy (Быстрый костыль)

Чтобы не возникло циклической зависимости (когда класс бесконечно пытается создать сам себя), используется аннотация @Lazy.

    @Service
    public class MyService {
    
        @Autowired
        @Lazy // Внедряем прокси-обертку самого себя
        private MyService self;
    
        public void publicMethod() {
            // Вызываем метод ЧЕРЕЗ прокси, транзакция сработает!
            self.transactionalMethod(); 
        }
    
        @Transactional
        public void transactionalMethod() {
            // работа с БД
        }
    }

2. Разделение логики по разным классам (Архитектурно верный)


      @Service
      public class OrderProcessingService { // Класс без транзакций
        
            @Autowired
            private PaymentService paymentService; // Другой сервис
        
            public void publicMethod() {
                // Вызов метода другого бина всегда идет через прокси!
                paymentService.transactionalMethod(); 
            }
        }
       
        @Service
        public class PaymentService { // Класс для транзакционных операций
        
            @Transactional
            public void transactionalMethod() {
                // работа с БД
            }
      }
3. Использование TransactionTemplate (Программный)

Без аннотации @Transactional и управлять транзакцией вручную с помощью специального класса от Spring — TransactionTemplate.

    @Service
    public class MyService {
    
        @Autowired
        private TransactionTemplate transactionTemplate;
    
        public void publicMethod() {
            // Оборачиваем нужную часть кода в транзакцию программно
            transactionTemplate.executeWithoutResult(status -> {
                // Этот код выполнится внутри транзакции!
                doDbWork(); 
            });
        }
    
        private void doDbWork() {
            // работа с БД
        }
    }

## Правила отката (Rollback)

По умолчанию Spring ведет себя очень конкретным образом:
* Транзакция откатится (сделает Rollback), если внутри метода выброшено непроверяемое исключение — наследник RuntimeException (например, NullPointerException, IllegalArgumentException, ArithmeticException) или Error.
* Транзакция НЕ откатится (все равно сделает Commit!), если выброшено проверяемое исключение (наследник Exception, например IOException, SQLException или твое кастомное проверяемое исключение).

Что бы транзакция откатывалась при любой ошибке:

`Transactional(rollbackFor = Exception.class)`

Что бы проигнорировать конкретную ошибку:

`@Transactional(noRollbackFor = SmsDeliveryException.class)`

## Распространение транзакций (Propagation)

REQUIRED (По умолчанию) - если транзакция уже есть - присоеденится к ней, если транзакции еще нет, создаст новую

REQUIRES_NEW - в любом случае приостановит текущую и создаст новую

`@Transactional(propagation = Propagation.REQUIRES_NEW)`

## Изоляция транзакций (Isolation)

`@Transactional(isolation = Isolation.SERIALIZABLE)`

Уровни изоляции:

* READ_UNCOMMITTED: чтение «грязных» данных (возможно чтение незафиксированных изменений).
* READ_COMMITTED: исключает «грязное» чтение, но возможны неповторяющиеся чтения.
* REPEATABLE_READ: исключает неповторяющееся чтение, но возможны фантомы.
* SERIALIZABLE: полная изоляция транзакций, упорядочивание.

### Блокировки (Защита от конфликтов на уровне приложения)
* Оптимистическая блокировка: Защищает от перезаписи чужих данных. При одновременной модификации один из потоков получит ошибку OptimisticLockException.Реализация: Добавьте поле версии @Version в вашу Entity-сущность.
* Пессимистическая блокировка: Блокирует строки в базе данных на время чтения, запрещая другим транзакциям их менять или читать.Реализация: Используйте аннотацию @Lock(LockModeType.PESSIMISTIC_WRITE) в методах вашего репозитория.

## Оптимизация: Транзакции только на чтение
`@Transactional(readOnly = true)`
