
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Отдых — аренда жилья</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <a class="logo" href="#">⌂ ОТДЫХ</a>
    <nav>
        <a href="#offers">Апартаменты</a>
        <a href="#offers">Виллы</a>
        <a href="#reviews">Отзывы</a>
        <a href="#contacts">Поддержка</a>
    </nav>
    <button class="login">Войти</button>
</header>

<main>

<section class="hero">
    <div class="hero-content">
        <h1>Найдите жильё<br>для идеального отдыха</h1>
        <p>Откройте для себя лучшие места для путешествий</p>

        <div class="search">
            <input placeholder="📍 Куда поедем?">
            <input placeholder="📅 Даты поездки">
            <input placeholder="👤 Количество гостей">
            <button>Найти жильё</button>
        </div>
    </div>
</section>

<section class="offers" id="offers">
    <div class="section-heading">
        <h2>Популярные предложения</h2>
        <p>Выберите место для своего отдыха</p>
    </div>

    <div class="cards">

        <article class="card">
            <img src="https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?w=700" alt="Уютная квартира">
            <div class="card-info">
                <span class="tag">Апартаменты</span>
                <h3>Уютная квартира в центре</h3>
                <p>Светлая квартира со всеми удобствами</p>
                <div class="price">
                    <strong>3 000 ₽</strong> / сутки
                </div>
                <button>Забронировать</button>
            </div>
        </article>

        <article class="card">
            <img src="https://images.unsplash.com/photo-1449158743715-0a90ebb6d2d8?w=700" alt="Загородная вилла">
            <div class="card-info">
                <span class="tag">Вилла</span>
                <h3>Загородная вилла</h3>
                <p>Просторный дом среди природы</p>
                <div class="price">
                    <strong>6 000 ₽</strong> / сутки
                </div>
                <button>Забронировать</button>
            </div>
        </article>

        <article class="card">
            <img src="https://images.unsplash.com/photo-1499793983690-e29da59ef1c2?w=700" alt="Дом у моря">
            <div class="card-info">
                <span class="tag">Дом у моря</span>
                <h3>Дом у моря</h3>
                <p>Отдых с видом на красивый пляж</p>
                <div class="price">
                    <strong>5 000 ₽</strong> / сутки
                </div>
                <button>Забронировать</button>
            </div>
        </article>

    </div>
</section>

<section class="map" id="reviews">
    <div>
        <h2>Карта доступных объектов</h2>
        <p>Выбирайте жильё в удобном для вас месте.</p>
        <button>Посмотреть объекты</button>
    </div>
    <div class="map-picture">
        <span>📍</span>
        <span>📍</span>
        <span>📍</span>
    </div>
</section>

</main>

<footer id="contacts">
    <div>
        <h2>⌂ ОТДЫХ</h2>
        <p>Ваш идеальный отдых начинается здесь!</p>
    </div>
    <div>
        <h3>Контакты</h3>
        <p>support@otdyh.ru</p>
        <p>+7 (800) 555-35-35</p>
    </div>
    <div>
        <h3>Мы в соцсетях</h3>
        <p>ВКонтакте | Telegram</p>
    </div>
    <div>
        <h3>Информация</h3>
        <p>Условия отмены бронирования</p>
    </div>
    <p class="copyright">© 2026 ОТДЫХ. Все права защищены.</p>
</footer>

</body>
</html>

