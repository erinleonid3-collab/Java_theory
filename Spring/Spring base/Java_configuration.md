Вместо того чтобы просить Spring самостоятельно сканировать классы, мы создаем специальный класс-фабрику. Мы сами пишем метод, который создает объект через new, а Spring говорим: "Эй, возьми результат работы этого метода и положи к себе в контейнер!".

Для этого используются две главные аннотации:
* `@Configuration` — вешается на сам класс. Говорит Spring, что этот класс содержит настройки (конфигурацию) бинов.
* `@Bean` — вешается на метод внутри этого класса. Объект, который возвращает этот метод, становится Spring-бином.

Пример:

    // 1. Говорим Spring, что это класс настроек
    @Configuration
    public class MyProjectConfig {
    
        // 2. Говорим Spring: "Запусти этот метод и сделай возвращаемый объект бином"
        // Имя бина по умолчанию будет таким же, как имя метода — "superEncryptor"
        @Bean
        public SuperEncryptor superEncryptor() {
            // Мы сами управляем созданием: можем передать настройки в конструктор
            SuperEncryptor encryptor = new SuperEncryptor();
            encryptor.setAlgorithm("AES-256"); 
            encryptor.setSecretKey("MySuperSecretKey123");
            
            return encryptor;
        }
    }

Теперь в любом другом классе можно писать:

    @Autowired
    private SuperEncryptor superEncryptor; // Spring легко его найдет и внедрит!

Связывание бинов между собой в конифгурации:

* Способ 1: Прямой вызов метода (Inter-bean reference)

        @Configuration
        public class DbConfig {
        
            @Bean
            public DatabaseConnector databaseConnector() {
                return new DatabaseConnector("jdbc:mysql://localhost:3306/db");
            }
        
            @Bean
            public UserRepository userRepository() {
                // Мы просто вызываем метод databaseConnector() прямо здесь!
                // Магия Spring: он перехватит этот вызов и вернет ОДИН И ТОТ ЖЕ синглтон-объект
                return new UserRepository(databaseConnector()); 
            }
        }

* Способ 2: Передача через параметры метода (Рекомендуемый)

        @Configuration
        public class DbConfig {
        
            @Bean
            public DatabaseConnector databaseConnector() {
                return new DatabaseConnector("jdbc:mysql://localhost:3306/db");
            }
        
            @Bean
            public UserRepository userRepository(DatabaseConnector connector) {
                // Spring увидит, что методу нужен DatabaseConnector,
                // найдет существующий Бин этого типа и сам подставит его в аргумент!
                return new UserRepository(connector);
            }
        }

