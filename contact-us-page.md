<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Contact Us</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gradient-to-r from-green-100 to-yellow-200">

  <!-- Navbar -->
  <nav class="bg-white shadow-md p-4 flex justify-between items-center">
    <div class="flex items-center space-x-3">
      <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/59/Empty.png/600px-Empty.png" class="h-10 w-10" alt="Logo" />
      <span class="text-xl font-bold text-gray-700">My School</span>
    </div>
    <div class="space-x-6">
      <a href="register.html" class="text-gray-600 hover:text-blue-500">Register</a>
      <a href="aboutus.html" class="text-gray-600 hover:text-blue-500">About Us</a>
    </div>
  </nav>

  <!-- Contact Us Section -->
  <div class="text-center py-16 px-8 bg-white rounded-3xl mx-4 my-16 shadow-xl">
    <h2 class="text-4xl font-bold text-gray-800 mb-4">Contact Us</h2>
    <p class="text-xl text-gray-600 max-w-4xl mx-auto mb-12">
      We would love to hear from you! Whether you have questions, feedback, or inquiries, feel free to reach out to us using the contact details below.
    </p>

    <!-- Contact Details -->
    <div class="flex justify-center space-x-8">
      <div class="w-1/3 p-6 bg-blue-50 rounded-lg shadow-md">
        <h3 class="text-2xl font-semibold text-gray-700 mb-4">Phone</h3>
        <p class="text-gray-600">(123) 456-7890</p>
      </div>
      <div class="w-1/3 p-6 bg-blue-50 rounded-lg shadow-md">
        <h3 class="text-2xl font-semibold text-gray-700 mb-4">Email</h3>
        <p class="text-gray-600">contact@myschool.edu</p>
      </div>
      <div class="w-1/3 p-6 bg-blue-50 rounded-lg shadow-md">
        <h3 class="text-2xl font-semibold text-gray-700 mb-4">Address</h3>
        <p class="text-gray-600">123 School St., City, Country</p>
      </div>
    </div>

    <!-- Contact Form -->
    <div class="mt-16 max-w-xl mx-auto bg-blue-50 p-8 rounded-xl shadow-md">
      <h3 class="text-3xl font-semibold text-gray-700 mb-6">Send Us a Message</h3>
      <form action="#" method="POST" class="space-y-6">
        <input type="text" name="name" placeholder="Your Name" class="w-full px-4 py-2 border rounded-lg" required>
        <input type="email" name="email" placeholder="Your Email" class="w-full px-4 py-2 border rounded-lg" required>
        <textarea name="message" rows="4" placeholder="Your Message" class="w-full px-4 py-2 border rounded-lg" required></textarea>
        <button type="submit" class="w-full bg-blue-500 hover:bg-blue-600 text-white py-2 rounded-lg font-semibold">
          Send Message
        </button>
      </form>
    </div>
  </div>

</body>
</html>
