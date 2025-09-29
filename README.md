# https-aliur.github.io-
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>আমার ওয়েবসাইট</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <div class="container">
            <h1>আমার ওয়েবসাইট</h1>
            <nav>
                <a href="index.html">হোম</a>
                <a href="about.html">অ্যাবাউট</a>
                <a href="contact.html">কন্ট্যাক্ট</a>
            </nav>
        </div>
    </header>

    <main>
        <section class="hero">
            <h2>স্বাগতম আমার ওয়েবসাইটে!</h2>
            <p>এটি একটি ফ্রি GitHub Pages ওয়েবসাইট।</p>
        </section>

        <section class="features">
            <div class="feature">
                <h3>শেখার জন্য</h3>
                <p>জাপানি ভাষা শেখার কনটেন্ট সহজে পড়ুন।</p>
            </div>
            <div class="feature">
                <h3>ইন্টারঅ্যাক্টিভ</h3>
                <p>কোড বা ব্লগ পোস্টের মাধ্যমে শেখা আরও মজা।</p>
            </div>
            <div class="feature">
                <h3>ফ্রি ও সহজ</h3>
                <p>100% ফ্রি এবং GitHub Pages দিয়ে লাইভ।</p>
            </div>
        </section>
    </main>

    <footer>
        <p>© 2025 আমার ওয়েবসাইট</p>
    </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>অ্যাবাউট - আমার ওয়েবসাইট</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <div class="container">
            <h1>আমার ওয়েবসাইট</h1>
            <nav>
                <a href="index.html">হোম</a>
                <a href="about.html">অ্যাবাউট</a>
                <a href="contact.html">কন্ট্যাক্ট</a>
            </nav>
        </div>
    </header>

    <main>
        <section class="about">
            <h2>আমাদের সম্পর্কে</h2>
            <p>এই ওয়েবসাইটটি তৈরি করা হয়েছে জাপানি ভাষা শেখার জন্য। এখানে সহজ উদাহরণ, টিউটোরিয়াল এবং রিসোর্স পাওয়া যাবে।</p>

            
        </section>
    </main>

    <footer>
        <p>© 2025 আমার ওয়েবসাইট</p>
    </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>কন্ট্যাক্ট - আমার ওয়েবসাইট</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <div class="container">
            <h1>আমার ওয়েবসাইট</h1>
            <nav>
                <a href="index.html">হোম</a>
                <a href="about.html">অ্যাবাউট</a>
                <a href="contact.html">কন্ট্যাক্ট</a>
            </nav>
        </div>
    </header>

    <main>
        <section class="contact">
            <h2>যোগাযোগ করুন</h2>
            <p>ইমেইল: example@email.com</p>
            <p>ফোন: +880 123 456 789</p>
        </section>
    </main>

    <footer>
        <p>© 2025 আমার ওয়েবসাইট</p>
    </footer>
</body>
</html>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Arial', sans-serif;
}

body {
    line-height: 1.6;
    color: #333;
    background-color: #f4f4f4;
}

header {
    background-color: #007acc;
    color: #fff;
    padding: 20px 0;
}

header h1 {
    text-align: center;
    margin-bottom: 10px;
}

nav {
    text-align: center;
}

nav a {
    color: #fff;
    margin: 0 15px;
    text-decoration: none;
    font-weight: bold;
}

nav a:hover {
    text-decoration: underline;
}

.hero {
    text-align: center;
    padding: 50px 20px;
    background-color: #e0f7fa;
}

.features {
    display: flex;
    justify-content: space-around;
    padding: 20px;
    flex-wrap: wrap;
}

.feature {
    background-color: #fff;
    padding: 20px;
    margin: 10px;
    flex: 1 1 200px;
    text-align: center;
    border-radius: 8px;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

footer {
    text-align: center;
    padding: 20px;
    background-color: #007acc;
    color: #fff;
}
