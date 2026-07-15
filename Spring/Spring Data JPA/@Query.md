## @Query

Для больших сложных запросов используется аннотация @Query, она позволяет написать запрос вручную прямо над методом.

1. JPQL (Java Persistence Query Language) — по умолчанию

Это объектный аналог SQL. Здесь мы пишем запросы не к таблицам и колонкам в базе, а к классам и их полям в Java.

    
        // Пишем запрос к классу Product и его свойствам category и price
        @Query("SELECT p FROM Product p WHERE p.category = :cat AND p.price < :maxPrice")
        List<Product> findCheapProducts(String cat, double maxPrice);

2. Native SQL (Обычный SQL под конкретную базу данных)
   
Если тебе нужно использовать специфические фичи базы данных (например, PostgreSQL или Oracle), можно включить режим «чистого SQL» с помощью флага nativeQuery = true:

    @Query(value = "SELECT * FROM products WHERE category_name = :cat AND price < :maxPrice", nativeQuery = true)
    List<Product> findCheapProductsNative(String cat, double maxPrice);

3. HPQL
