<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>InfoNova - A Universe of Knowledge</title>
  <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
</head>
<body class="bg-gray-50 text-gray-800 font-sans">
  <!-- Header -->
  <header class="bg-indigo-700 text-white p-6 shadow-md">
    <div class="max-w-6xl mx-auto flex justify-between items-center">
      <h1 class="text-3xl font-bold">InfoNova</h1>
      <nav>
        <ul class="flex space-x-6">
          <li><a href="#home" class="hover:text-yellow-300">Home</a></li>
          <li><a href="#categories" class="hover:text-yellow-300">Categories</a></li>
          <li><a href="#facts" class="hover:text-yellow-300">Daily Facts</a></li>
          <li><a href="#about" class="hover:text-yellow-300">About</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <!-- Hero Section -->
  <section id="home" class="bg-gradient-to-r from-indigo-600 to-purple-600 text-white py-20">
    <div class="max-w-4xl mx-auto text-center">
      <h2 class="text-5xl font-extrabold mb-6">Welcome to InfoNova</h2>
      <p class="text-xl mb-8">A shining universe of knowledge, discoveries, and timeless facts at your fingertips.</p>
      <a href="#categories" class="bg-yellow-400 text-gray-900 px-6 py-3 rounded-xl font-semibold hover:bg-yellow-300">Explore Knowledge</a>
    </div>
  </section>

  <!-- Categories Section -->
  <section id="categories" class="py-16 max-w-6xl mx-auto px-6">
    <h3 class="text-3xl font-bold text-center mb-10">Explore by Category</h3>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
      <div class="bg-white shadow-lg rounded-2xl p-6 hover:shadow-xl transition">
        <h4 class="text-xl font-semibold mb-3">Science</h4>
        <p>Discover fascinating facts about the universe, nature, and technology.</p>
      </div>
      <div class="bg-white shadow-lg rounded-2xl p-6 hover:shadow-xl transition">
        <h4 class="text-xl font-semibold mb-3">History</h4>
        <p>Learn about important events, people, and cultures that shaped the world.</p>
      </div>
      <div class="bg-white shadow-lg rounded-2xl p-6 hover:shadow-xl transition">
        <h4 class="text-xl font-semibold mb-3">Culture</h4>
        <p>Explore art, music, traditions, and lifestyles from around the globe.</p>
      </div>
    </div>
  </section>

  <!-- Daily Facts Section -->
  <section id="facts" class="bg-gray-100 py-16 px-6">
    <div class="max-w-4xl mx-auto text-center">
      <h3 class="text-3xl font-bold mb-6">✨ Daily Fact</h3>
      <p class="text-lg bg-white shadow-md p-6 rounded-xl">Did you know? The fingerprints of a koala are so similar to humans that they could confuse crime scene investigators!</p>
    </div>
  </section>

  <!-- About Section -->
  <section id="about" class="py-16 max-w-4xl mx-auto px-6">
    <h3 class="text-3xl font-bold text-center mb-8">About InfoNova</h3>
    <p class="text-lg text-gray-700 leading-relaxed text-center">
      InfoNova is your starry gateway to knowledge. We collect, organize, and share timeless facts, exciting discoveries, and helpful information across all fields of life. Whether you’re a student, a teacher, or just a curious explorer, InfoNova is here to spark your imagination.
    </p>
  </section>

  <!-- Footer -->
  <footer class="bg-indigo-700 text-white py-6 mt-10">
    <div class="max-w-6xl mx-auto text-center">
      <p>&copy; 2025 InfoNova. All Rights Reserved.</p>
    </div>
  </footer>
</body>
</html>
