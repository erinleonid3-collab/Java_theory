Spring Data JPA — это часть экосистемы Spring, которая представляет собой высокоуровневую абстракцию над технологией JPA (Java Persistence API), избавляющую разработчика от написания рутинного SQL и шаблонного кода при взаимодействии с базами данных


![JPA.png](../../Resources/JPA.png)

Для использования Spring Data JPA достаточно выполнить три шага.

1. Создание Сущности (Entity)

Класс связывается с таблицей в базе данных с помощью аннотаций.

    import jakarta.persistence.*;

    @Entity
    @Table(name = "users")
    public class User {
        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        private Long id;
        
            private String name;
            private String email;
        
            // Геттеры, сеттеры, конструкторы
        }

2. Создание Репозитория (Repository)

Интерфейс наследуется от JpaRepository. Нам не нужно писать методы сохранения или удаления — они уже встроены.

    import org.springframework.data.jpa.repository.JpaRepository;
    import java.util.Optional;
    
    public interface UserRepository extends JpaRepository<User, Long> {
    
        // Spring автоматически сгенерирует SQL-запрос на основе имени метода!
        Optional<User> findByEmail(String email);
    }

3. Использование в Сервисе

Внедряем репозиторий через конструктор и выполняем операции.

    import org.springframework.stereotype.Service;
    
    @Service
    public class UserService {
    private final UserRepository userRepository;
    
        public UserService(UserRepository userRepository) {
            this.userRepository = userRepository;
        }
    
        public User registerUser(User user) {
            return userRepository.save(user); // Метод .save() доступен "из коробки"
        }
    }




HPQL JPQL

DELETE от TRUNCATE