Hibernate — это фреймворк с открытым исходным кодом, который реализует спецификацию JPA. Его главная задача — ORM (Object-Relational Mapping, объектно-реляционное отображение).
Связывает объекты приложения и таблицы в SQL БД

При запуске приложения Hibernate видит твои JPA-аннотации, читает их и под капотом генерирует правильный SQL для PostgreSQL.

## Три кита, на которых держится Hibernate
* **Маппинг (Mapping)**
  * Ты берешь свой обычный Java-класс (POJO) и вешаешь на него JPA-аннотации. Этим ты говоришь Hibernate: "Смотри, этот класс — это таблица в базе, а это поле — первичный ключ".
    * @Entity — этот класс является сущностью базы данных.
    * @Table(name = "users") — имя таблицы в БД.
    * @Id и @GeneratedValue — это первичный ключ, и база должна генерировать его автоматически.
    * @Column — настройка конкретной колонки (имя, длина, можно ли null).
* **Session (Сессия) и Контекст постоянства**
  * Главный рабочий инструмент Hibernate — это Session (в чистом Hibernate) или EntityManager (в стандарте JPA).
    Представь Session как умную рабочую область или кэш первого уровня.
    * Когда ты запрашиваешь объект из базы, Hibernate кладет его в Session.
    * Если ты запросишь этот же объект по ID второй раз в рамках той же сессии, Hibernate не пойдет в базу. Он отдаст его из кэша. Это сильно ускоряет работу.
* **Dirty Checking (Грязная проверка)**
  * В чистом JDBC, чтобы обновить данные, ты пишешь: UPDATE users SET name = 'New' WHERE id = 1.
  * В Hibernate ты делаешь так:
    * Загружаешь объект: User user = session.get(User.class, 1L);
    * Меняешь поле: user.setName("New");
  * Когда транзакция завершается (или происходит flush), Hibernate сравнивает текущее состояние объекта с его исходным "снимком" (snapshot), который был сделан при загрузке. Если он видит разницу ("грязь"), он автоматически генерирует и выполняет SQL-запрос UPDATE. Тебе не нужно писать метод update().

_Благодаря "диалектам" (hibernate.dialect), один и тот же Java-код будет работать и с PostgreSQL, и с MySQL, и с Oracle. Hibernate сам подставит правильный синтаксис SQL._

_Hibernate автоматически использует PreparedStatement под капотом, защищая тебя от SQL-инъекций._

В Hibernate есть два главных понятия:
1. SessionFactory: это тяжеловесный, потокобезопасный (thread-safe) объект, который создается один раз при запуске приложения и живет всё время его работы. Он является фабрикой для создания Session и хранит в себе:
   * Конфигурацию подключения к БД (URL, логин, пароль).
   * Маппинги (соответствия между Java-классами и таблицами БД).
   * Кэш второго уровня (Second Level Cache) — общий для всего приложения.
   * Пул соединений с БД.
2. Session: это легковесный, НЕ потокобезопасный объект, который представляет собой одну единицу работы с базой данных. Он создается из SessionFactory и используется для выполнения CRUD-операций



### Configuration
Configuration — это главный класс-строитель (builder) в Hibernate, который отвечает за сбор всей информации, необходимой для создания SessionFactory

Создание объекта configuration

    Configuration configuration = new Configuration();
Загрузка настроек из .xml файла

    configuration.configure("hibernate.cfg.xml")
Програмная(альтернативная) настройка:

JDBC URL для подключения к БД.

    configuration.setProperty("hibernate.connection.url", "jdbc:postgresql://localhost:5432/mydb");
Имя пользователя БД.

    configuration.setProperty("hibernate.connection.username", "myuser");
Пароль пользователя БД.

    configuration.setProperty("hibernate.connection.password", "secret");
Указывает Hibernate, на каком "диалекте" SQL говорить с конкретной БД.

    configuration.setProperty("hibernate.dialect", "org.hibernate.dialect.PostgreSQLDialect");
Автоматическое управление схемой БД. Значения: create (создать с нуля), create-drop (создать и удалить при закрытии), update (обновить схему, не удаляя данные), validate (только проверить соответствие), none (ничего не делать). В продакшене всегда используйте validate или none!

    configuration.setProperty("hibernate.hbm2ddl.auto", "update");

### Регистрация классов-сущностей

    configuration.addAnnotatedClass(User.class);
    configuration.addAnnotatedClass(Product.class);

или указать в .xml

    <mapping class="com.example.model.User"/>
    <mapping class="com.example.model.Product"/>

Явно говорим Hibernate какие java-классы являются сущностями(помеченными анотацией @Enity)

### Построение SessionFactory

    SessionFactory sessionFactory = configuration.buildSessionFactory();
В этот момент Hibernate
* Валидирует все настройки и маппинги.
* Создает пул соединений с БД.
* Проверяет схему БД (если hbm2ddl.auto не none).
* Инициализирует кэш второго уровня.
* Создает тяжелый SessionFactory.

### Пример использования session:

    // Получаем сессию из фабрики
    Session session = HibernateUtil.getSessionFactory().openSession();
    
    try {
    // Начинаем транзакцию
    Transaction transaction = session.beginTransaction();
    
        // === CREATE: Сохраняем нового пользователя ===
        User newUser = new User("Иван", "ivan@mail.ru");
        session.persist(newUser); // или session.save(newUser)
    
        // === READ: Загружаем пользователя по ID ===
        User user = session.get(User.class, 1L);
        System.out.println("Найден: " + user.getName());
    
        // === UPDATE: Изменяем данные ===
        user.setName("Иван Петров");
        session.merge(user); // или просто меняем объект в рамках транзакции
    
        // === DELETE: Удаляем пользователя ===
        User userToDelete = session.get(User.class, 2L);
        session.remove(userToDelete); // или session.delete(userToDelete)
    
        // Фиксируем транзакцию
        transaction.commit();
    
    } catch (Exception e) {
    // При ошибке откатываем транзакцию
    if (session.getTransaction() != null) {
    session.getTransaction().rollback();
    }
    e.printStackTrace();
    } finally {
    // ОБЯЗАТЕЛЬНО закрываем сессию!
    session.close();
    }

### Современный подход:

    // 1. Создаем стандартный реестр сервисов (читает hibernate.cfg.xml)
    StandardServiceRegistry registry = new StandardServiceRegistryBuilder()
    .configure("hibernate.cfg.xml")  // Загружает настройки
    .build();
    
    try {
    // 2. Создаем метаданные (анализирует классы-сущности)
    MetadataSources sources = new MetadataSources(registry);
    sources.addAnnotatedClass(User.class);
    sources.addAnnotatedClass(Product.class);
    
        Metadata metadata = sources.buildMetadata();
        
        // 3. Строим SessionFactory
        SessionFactory sessionFactory = metadata.buildSessionFactory();
    
    } catch (Exception e) {
    // ВАЖНО: при ошибке нужно уничтожить registry, иначе будет утечка ресурсов
    StandardServiceRegistryBuilder.destroy(registry);
    throw e;
    }

