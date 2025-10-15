<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Главная страница</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Навигационная панель -->
    <nav id="main-nav">
        <ul>
            <li class="current"><a href="index.html">Главная</a></li>
            <li><a href="page1.html">Информация 1</a></li>
            <li><a href="page2.html">Информация 2</a></li>
            <li><a href="page3.html">DOM_JS</a></li>
            <li><a href="page4.html">Кириллица/Латиница</a></li>
            <li><a href="page5.html">Алгоритмическая задача</a></li>
            <li><a href="https://github.com/vmarshirov/g06u28" target="_blank">Внешний сайт</a></li>
        </ul>
    </nav>

    <main>
        <h1>Добро пожаловать на наш сайт</h1>
        <p>Это главная страница нашего информационного сайта.</p>
        
        <h2>О нашем сайте</h2>
        <p>Здесь вы найдете разнообразную информацию, формы для отправки данных и примеры работы с JavaScript.</p>
        
        <h2>Форма для контактных данных</h2>
        <form action="https://httpbin.org/post" method="POST">
            <input type="hidden" name="form_type" value="contact">
            
            <label for="surname">Фамилия:</label>
            <input type="text" id="surname" name="surname" required>
            
            <label for="name">Имя:</label>
            <input type="text" id="name" name="name" required>
            
            <label for="group">Группа:</label>
            <input type="text" id="group" name="group" required>
            
            <label for="phone">Мобильный телефон:</label>
            <input type="tel" id="phone" name="phone" required>
            
            <label for="email">Электронная почта:</label>
            <input type="email" id="email" name="email" required>
            
            <label for="date">Дата отправки:</label>
            <input type="date" id="date" name="date" required>
            
            <button type="submit">Отправить</button>
        </form>
    </main>
</body>
</html>
