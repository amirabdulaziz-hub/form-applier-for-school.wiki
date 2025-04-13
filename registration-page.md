<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>School Registration</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100">

  <!-- Navbar -->
  <nav class="bg-white shadow-md p-4 flex justify-between items-center">
    <div class="flex items-center space-x-3">
      <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/59/Empty.png/600px-Empty.png" class="h-10 w-10" alt="Logo" />
      <span class="text-xl font-bold text-gray-700">My School</span>
    </div>
    <div class="space-x-6">
      <a href="aboutus.html" class="text-gray-600 hover:text-blue-500">About Us</a>
      <a href="contactus.html" class="text-gray-600 hover:text-blue-500">Contact Us</a>
    </div>
  </nav>

  <!-- Main Content -->
  <div class="flex justify-center items-center h-[90vh]">
    <div class="w-full max-w-6xl bg-white shadow-xl rounded-2xl flex overflow-hidden h-[80vh]">

      <!-- Image -->
      <div class="w-1/2 hidden md:block">
        <img
          src="https://images.unsplash.com/photo-1571260899304-425eee4c7efc"
          alt="School Image"
          class="h-full w-full object-cover"
        />
      </div>

      <!-- Form -->
      <div class="w-full md:w-1/2 p-10 flex flex-col justify-center">
        <h2 class="text-3xl font-bold text-center text-gray-800 mb-6">Student Registration</h2>
        <form class="space-y-4" onsubmit="event.preventDefault(); window.location.href='thankyou.html';">
          <div>
            <label class="block text-sm text-gray-700">Name</label>
            <input type="text" class="w-full px-4 py-2 border rounded-lg" required>
          </div>
          <div>
            <label class="block text-sm text-gray-700">Father's Name</label>
            <input type="text" class="w-full px-4 py-2 border rounded-lg" required>
          </div>
          <div>
            <label class="block text-sm text-gray-700">Grade</label>
            <select class="w-full px-4 py-2 border rounded-lg" required>
              <option value="">Select Grade</option>
              <option>8A</option>
              <option>8B</option>
              <option>8C</option>
              <option>8D</option>
            </select>
          </div>
          <div>
            <label class="block text-sm text-gray-700">Email</label>
            <input type="email" class="w-full px-4 py-2 border rounded-lg" required>
          </div>
          <div>
            <label class="block text-sm text-gray-700">Password</label>
            <input type="password" class="w-full px-4 py-2 border rounded-lg" required>
          </div>
          <button
            type="submit"
            class="w-full bg-blue-500 hover:bg-blue-600 text-white py-2 rounded-lg font-semibold transition"
          >
            Register
          </button>
        </form>
      </div>
    </div>
  </div>

</body>
</html>
