# Praktikum 4: CSS Layout

Mata Kuliah: Pemrograman Web

Dosen Pengampu: Agung Nugroho, M.Kom

Nama: Pradya Muhamad Fatah

NIM: 312410408

Kelas: Teknik Informatika – Universitas Pelita Bangsa

## Tujuan Praktikum

1. Memahami struktur dasar pembuatan layout web.

2. Menerapkan konsep Box Element.

3. Menerapkan CSS Float Property dan Clearfix.

4. Memahami penggunaan HTML5 Semantic Element.

5. Membuat layout web sederhana menggunakan HTML dan CSS.

### 1. Membuat File dan Folder

Buat folder baru bernama ``` Lab4Web ```, lalu di dalamnya buat file berikut:
```
Lab4Web/
│
├── lab4_box.html
├── home.html
├── about.html
├── contact.html
└── style.css
```
### 2. Box Element (lab4_box.html)
🔹 Kode:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Box Element</title>
    <style>
        div { float: left; padding: 10px; }
        .div1 { background: red; }
        .div2 { background: yellow; }
        .div3 { background: green; }
        .div4 { background: blue; clear: left; float: none; }
    </style>
</head>
<body>
    <header><h1>Box Element dengan Float</h1></header>
    <section>
        <div class="div1">Div 1</div>
        <div class="div2">Div 2</div>
        <div class="div3">Div 3</div>
        <div class="div4">Div 4 (Clearfix)</div>
    </section>
</body>
</html>
```
#### Penjelasan:

``` float ```digunakan untuk mengatur posisi elemen sejajar ke kiri atau kanan.

```clear: left``` berfungsi untuk menghentikan efek float pada elemen berikutnya.

### 3. Membuat Layout Sederhana (home.html)
🔹 Kode:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Layout Sederhana</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div id="container">
        <header><h1>Layout Sederhana</h1></header>

        <nav>
            <a href="home.html" class="active">Home</a>
            <a href="artikel.html">Artikel</a>
            <a href="about.html">About</a>
            <a href="contact.html">Contact</a>
        </nav>

        <section id="hero">
            <h1>Hello World!</h1>
            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
            <a href="#" class="btn btn-large">Learn More &raquo;</a>
        </section>

        <section id="wrapper">
            <section id="main">
                <div class="row">
                    <div class="box">
                        <img src="https://dummyimage.com/120/db7d25/fff.png" class="image-circle">
                        <h3>Heading</h3>
                        <p>Donec sed odio dui.</p>
                    </div>
                    <div class="box">
                        <img src="https://dummyimage.com/120/3e73e6/fff.png" class="image-circle">
                        <h3>Heading</h3>
                        <p>Etiam porta sem malesuada magna mollis euismod.</p>
                    </div>
                    <div class="box">
                        <img src="https://dummyimage.com/120/71e6d4/fff.png" class="image-circle">
                        <h3>Heading</h3>
                        <p>Integer pharetra est nunc, nec pretium nunc pretium ac.</p>
                    </div>
                </div>

                <hr class="divider" />

                <article class="entry">
                    <h2>First Featurette</h2>
                    <img src="https://dummyimage.com/150/7b8a70/fff.png">
                    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
                </article>

                <hr class="divider" />

                <article class="entry">
                    <h2>Second Featurette</h2>
                    <img src="https://dummyimage.com/150/7b8a70/fff.png" class="right-img">
                    <p>Proin in leo fringilla, vestibulum mi porta, faucibus felis.</p>
                </article>
            </section>

            <aside id="sidebar">
                <div class="widget-box">
                    <h3 class="title">Widget Header</h3>
                    <ul>
                        <li><a href="#">Widget Link</a></li>
                        <li><a href="#">Widget Link</a></li>
                        <li><a href="#">Widget Link</a></li>
                    </ul>
                </div>

                <div class="widget-box">
                    <h3 class="title">Widget Text</h3>
                    <p>Vestibulum lorem elit, iaculis in nisl volutpat.</p>
                </div>
            </aside>
        </section>

        <footer><p>&copy; 2025 - Universitas Pelita Bangsa</p></footer>
    </div>
</body>
</html>
```
### 4. File CSS (style.css)
```
@import url('https://fonts.googleapis.com/css2?family=Open+Sans:wght@300;400;600&display=swap');

* { margin: 0; padding: 0; }

body {
    font-family: 'Open Sans', sans-serif;
    color: #5a5a5a;
}

#container {
    width: 980px;
    margin: 0 auto;
    box-shadow: 0 0 1em #ccc;
}

/* Header */
header { padding: 20px; }
header h1 { color: #555; }

/* Navigasi */
nav {
    background-color: #1f5faa;
}
nav a {
    padding: 15px 30px;
    color: #fff;
    text-decoration: none;
    display: inline-block;
}
nav a.active, nav a:hover {
    background-color: #2b83ea;
}

/* Hero */
#hero {
    background-color: #e4e4e5;
    padding: 50px 20px;
    margin-bottom: 20px;
}

/* Main dan Sidebar */
#main {
    float: left;
    width: 640px;
    padding: 20px;
}
#sidebar {
    float: left;
    width: 260px;
    padding: 20px;
}

/* Widget */
.widget-box {
    border: 1px solid #eee;
    margin-bottom: 20px;
}
.widget-box .title {
    background-color: #428bca;
    color: white;
    padding: 10px 16px;
}

/* Box Layout */
.box {
    float: left;
    width: 33.33%;
    padding: 0 10px;
    text-align: center;
}
.image-circle {
    border-radius: 50%;
}

/* Artikel */
.divider {
    border-top: 1px solid #eee;
    margin: 40px 0;
}
.entry img {
    float: left;
    margin-right: 15px;
    border-radius: 5px;
}
.entry .right-img {
    float: right;
}

/* Footer */
footer {
    clear: both;
    background: #1d1d1d;
    color: #eee;
    text-align: center;
    padding: 20px;
}
```
### 5. Membuat Halaman Tambahan
about.html
```
<section id="main">
    <h2>Tentang Kami</h2>
    <p>Kami adalah tim pengembang web yang berfokus pada pembelajaran dan desain web modern.</p>
    <h3>Portfolio</h3>
    <ul>
        <li>Website Kampus</li>
        <li>Aplikasi Kasir Online</li>
        <li>Dashboard Admin</li>
    </ul>
</section>
```
### contact.html
```
<section id="main">
    <form>
        <label>Nama:</label><br>
        <input type="text" name="nama"><br><br>
        <label>Email:</label><br>
        <input type="email" name="email"><br><br>
        <label>Pesan:</label><br>
        <textarea name="pesan" rows="5"></textarea><br><br>
        <button type="submit">Kirim</button>
    </form>
</section>
```
### 6. Hasil Tampilan (Simulasi)

1. Box Element: menampilkan 4 div dengan warna berbeda.

2. Layout Utama: memiliki header, navigasi, hero, main content, sidebar, dan footer.

3. Sidebar Widget: berisi tautan dan teks.

4. Halaman About & Contact: memiliki struktur yang sama, namun isi berbeda.

