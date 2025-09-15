![Stars](https://img.shields.io/github/stars/ebrar-M/css-beginner-notes?style=flat&logo=github)
![Forks](https://img.shields.io/github/forks/ebrar-M/css-beginner-notes?style=flat&logo=github)
![Last Commit](https://img.shields.io/github/last-commit/ebrar-M/css-beginner-notes?color=brightgreen)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=000)



**---**

## 🌍 Languages
- 🇹🇷 [Türkçe](#-tr-türkçe)
- 🇬🇧 [English](#-gb-english)

---

## 🇹🇷 TR Türkçe

# ⚡ JavaScript Temelleri - Yeni Başlayanlar İçin Notlar

## 1. 📖 JavaScript Nedir?
- **JavaScript**, web sayfalarını dinamik ve etkileşimli hale getiren programlama dilidir.  
- HTML → yapı 🏗️, CSS → tasarım 🎨, JavaScript → etkileşim ⚡.  
- Tarayıcı üzerinde çalışır ama Node.js sayesinde sunucu tarafında da kullanılabilir.  

---

## 2. 🏗️ İlk JS Programı
```html
<!DOCTYPE html>
<html>
<body>
  <h1>Merhaba Dünya</h1>
  <script>
    console.log("Merhaba JavaScript 🚀");
  </script>
</body>
</html>
```

📌 Açıklama:  
- `console.log()` → Konsola yazı yazar.  
- `<script>` → JS kodunu HTML içine ekler.  

---

## 3. 🔑 Değişkenler
```javascript
var eski = "Bunu artık pek kullanma"; 
let degisken = "Değiştirilebilir";
const sabit = "Değiştirilemez";
```

✔️ Modern JS’de **`let`** ve **`const`** tercih edilir.  
❌ `var` hatalara yol açabilir.  

---

## 4. 🧮 Veri Tipleri
```javascript
let sayi = 42;          // Number
let metin = "Merhaba";  // String
let dogruMu = true;     // Boolean
let liste = [1, 2, 3];  // Array
let nesne = { ad: "Ebrar", yas: 20 }; // Object
let bos = null;         // Null
let tanimsiz;           // Undefined
```

---

## 5. 🔁 Koşullar ve Döngüler

### If - Else
```javascript
let yas = 18;
if (yas >= 18) {
  console.log("Reşitsiniz ✅");
} else {
  console.log("Reşit değilsiniz ❌");
}
```

### Switch
```javascript
let gun = 3;
switch (gun) {
  case 1: console.log("Pazartesi"); break;
  case 2: console.log("Salı"); break;
  case 3: console.log("Çarşamba"); break;
  default: console.log("Bilinmiyor");
}
```

### For Döngüsü
```javascript
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

### While Döngüsü
```javascript
let sayac = 0;
while (sayac < 3) {
  console.log("Sayaç: " + sayac);
  sayac++;
}
```

---

## 6. 📦 Fonksiyonlar
```javascript
function selamla(isim) {
  return "Merhaba, " + isim;
}

console.log(selamla("Ebrar"));
```

👉 Modern JS’de **arrow function**:  
```javascript
const kare = x => x * x;
console.log(kare(5));
```

---

## 7. 🏗️ Objeler ve Diziler

### Dizi
```javascript
let meyveler = ["Elma", "Armut", "Muz"];
console.log(meyveler[0]); // Elma
```

### Obje
```javascript
let ogrenci = { ad: "Ebrar", yas: 20 };
console.log(ogrenci.ad);
```

---

## 8. 🎯 DOM Manipülasyonu
HTML ile etkileşim için:  

```html
<!DOCTYPE html>
<html>
<body>
  <h1 id="baslik">Merhaba</h1>
  <button onclick="degistir()">Tıkla</button>

  <script>
    function degistir() {
      document.getElementById("baslik").innerHTML = "JavaScript Çalıştı 🎉";
    }
  </script>
</body>
</html>
```

📌 `document.getElementById()` → HTML öğesine erişim sağlar.  

---

## 9. 🌈 İpuçları & Sık Yapılan Hatalar
✔️ `const` kullan, sadece gerektiğinde `let`.  
✔️ Dizilerde `.forEach()` ve `.map()` kullan → daha temiz kod.  
✔️ Template string kullan:  
```javascript
let isim = "Ebrar";
console.log(`Merhaba ${isim} 🎉`);
```

❌ `var` kullanma.  
❌ `==` yerine `===` kullan (tip karşılaştırması yapar).  

---

## 10. 🎯 Mini Alıştırmalar
1. Kullanıcıdan isim iste → “Merhaba, [isim]” yazdır.  
2. 1’den 20’ye kadar sayıları yazdır ama sadece çiftleri göster.  
3. Bir dizi oluştur (`["elma","armut","muz"]`) → tümünü konsola yazdır.  
4. Bir butona tıklandığında sayfa arka plan rengini değiştir.  

---

## 📌 Son Söz
JavaScript, modern web geliştirmede **olmazsa olmaz** bir dildir.  
Frontend (React, Vue, Angular) ve Backend (Node.js, Express) alanlarında yaygınca kullanılır.  
Kısacası: **HTML + CSS + JavaScript üçlüsü web’in kalbidir ❤️**  

---

## 🇬🇧 GB English

# ⚡ JavaScript Fundamentals - Notes for Beginners

## 1. 📖 What is JavaScript?
- **JavaScript** is a programming language that makes web pages dynamic and interactive.
- HTML → structure 🏗️, CSS → design 🎨, JavaScript → interactivity ⚡.
- Runs in the browser, but can also be used server-side thanks to Node.js.

---

## 2. 🏗️ First JavaScript Program
```html
<!DOCTYPE html>
<html>
<body>
<h1>Hello World</h1>
<script>

console.log("Hello JavaScript 🚀");
</script>
</body>
</html>
```

📌 Description:
- `console.log()` → Writes text to the console.
- `<script>` → Inserts JavaScript code into HTML.

---

## 3. 🔑 Variables
```javascript
var obsolete = "Don't use this anymore";
let variable = "Mustable";
const constant = "Immutable";
```

✔️ In modern JS, **`let`** and **`const`** are preferred.
❌ `var` can lead to errors.

---

## 4. 🧮 Data Types
```javascript
let number = 42; // Number
let text = "Hello"; // String
let true = true; // Boolean
let list = [1, 2, 3]; // Array
let object = { name: "Ebrar", age: 20 }; // Object
let null = null; // Null
let undefined; // Undefined
```

---

## 5. 🔁 Conditions and Loops

### If - Else
```javascript
let age = 18;
if (age >= 18) {
console.log("You are a minor ✅");
} else {
console.log("You are a minor ❌");
}
```

### Switch
```javascript
let day = 3;
switch (day) {
case 1: console.log("Monday"); break;
case 2: console.log("Tuesday"); break;
case 3: console.log("Wednesday"); break;
default: console.log("Unknown");
}
```

### For Loop
```javascript
for (let i = 1; i <= 5; i++) {
console.log(i);
}
```

### While Loop
```javascript
let counter = 0;
while (counter < 3) {
console.log("Counter: " + counter);
counter++;
}
```

---

## 6. 📦 Functions
```javascript
function greet(name) {
return "Hello, " + name;
}

console.log(greet("Ebrar"));
```

👉 **arrow function** in Modern JS:
```javascript
const square = x => x * x;
console.log(square(5));
```

---

## 7. 🏗️ Objects and Arrays

### Array
```javascript
let fruits = ["Apple", "Pear", "Banana"];
console.log(fruits[0]); // Apple
```

### Object
```javascript
let student = { name: "Ebrar", age: 20 };
console.log(student.name);
```

---

## 8. 🎯 DOM Manipulation
To interact with HTML:

```html
<!DOCTYPE html>
<html>
<body>
<h1 id="title">Hello</h1>
<button onclick="change()">Click</button>

<script>
function change() {
document.getElementById("title").innerHTML = "JavaScript Worked 🎉";
}
</script>
</body>
</html>
```

📌 `document.getElementById()` → Accesses the HTML element.

---

## 9. 🌈 Tips & Common Mistakes
✔️ Use `const`, only use `let` when necessary.
✔️ Use `.forEach()` and `.map()` with arrays → cleaner code.
✔️ Use template string:
```javascript
let name = "Ebrar";
console.log(`Hello ${name} 🎉`);
```

❌ Do not use `var`.
❌ Use `===` instead of `==` (performs type comparison).

---

## 10. 🎯 Mini Exercises
1. Ask the user for a name → print “Hello, [name]”.
2. Print numbers from 1 to 20, but only display pairs.
3. Create an array (`["apple","pear","banana"]`) → print all to the console.
4. Change the page background color when a button is clicked.

---

## 📌 Final Word
JavaScript is an essential language in modern web development.
It's widely used in both the frontend (React, Vue, Angular) and backend (Node.js, Express).
In short: **HTML + CSS + JavaScript is the heart of the web ❤️**
