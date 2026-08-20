# Avtomatik-Hisoblagich
<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Avtomatik Hisoblagich</title>
</head>
<body>

    <!-- Hisoblagich soni ko'rsatiladigan element -->
    <h1 id="counterValue">0</h1>

    <!-- Oshirish tugmasi -->
    <button id="increaseBtn">Oshirish (+1)</button>

    <!-- JavaScript faylini ulash -->
    <script src="app.js"></script>
</body>
</html>

/**
 * Loyiha: Avtomatik Hisoblagich (Counter)
 * Mavzu: DOM, addEventListener va localStorage
 */

// 1. HTML elementlarini o'zgaruvchilarga tutib olish
const counterValueEl = document.getElementById("counterValue");
const increaseBtn = document.getElementById("increaseBtn");

// 2. Dastur boshida LocalStorage-dan oxirgi qiymatni olish
// Agar xotirada qiymat bo'lmasa, boshlang'ich qiymat sifatida 0 olinadi
let count = localStorage.getItem("counterCount") ? Number(localStorage.getItem("counterCount")) : 0;

// Ekranga boshlang'ich qiymatni chiqarish
counterValueEl.innerText = count;

// 3. Tugma bosilganda ishlaydigan hodisa (click)
increaseBtn.addEventListener("click", function() {
    // Sonni 1 taga oshirish
    count++;

    // Ekranda yangilash
    counterValueEl.innerText = count;

    // LocalStorage-ga saqlash
    localStorage.setItem("counterCount", count);
});
