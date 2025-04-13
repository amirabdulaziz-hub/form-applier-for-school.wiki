Welcome to the form-applier-for-school wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Login</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body {
      margin: 0;
      padding: 0;
      height: 100vh;
      font-family: 'Arial', sans-serif;
    }

    .background {
      background-image: url('2184236.jpg'); /* Background image */
      background-size: cover;
      background-position: center;
      position: absolute;
      top: 0;
      right: 0;
      width: 50%;
      height: 100vh;
      filter: brightness(80%); /* Brighter image */
    }
  </style>
</head>
<body class="flex items-center justify-center">

  <!-- Page Layout -->
  <div class="flex w-full h-full">

    <!-- Left Side: Login Box -->
    <div class="flex items-center justify-center w-1/2 bg-white p-10">
      <div class="w-full max-w-md">
        <h2 class="text-4xl font-extrabold text-gray-800 text-center mb-6">Login</h2>

        <!-- Login Form -->
        <form action="register.html" method="GET">
          <div class="space-y-6">
            <!-- Email -->
            <div>
              <label for="email" class="block text-lg text-gray-700">Email</label>
              <input
                type="email"
                id="email"
                name="email"
                class="w-full p-4 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="Enter your email"
                required
              />
            </div>

            <!-- Password -->
            <div>
              <label for="password" class="block text-lg text-gray-700">Password</label>
              <input
                type="password"
                id="password"
                name="password"
                class="w-full p-4 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="Enter your password"
                required
              />
            </div>

            <!-- Remember Me + Forgot Password -->
            <div class="flex items-center justify-between">
              <div class="flex items-center">
                <input type="checkbox" id="remember-me" name="remember-me" class="h-4 w-4 text-blue-500 focus:ring-blue-500"/>
                <label for="remember-me" class="ml-2 text-sm text-gray-600">Remember me</label>
              </div>
              <a href="#" class="text-sm text-blue-500 hover:underline">Forgot Password?</a>
            </div>

            <!-- Submit Button -->
            <div>
              <button
                type="submit"
                class="w-full py-3 bg-blue-500 text-white rounded-lg font-semibold hover:bg-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500"
              >
                Login
              </button>
            </div>

            <!-- Register Link -->
            <div class="text-center mt-4">
              <p class="text-gray-600 text-sm">
                Don't have an account? <a href="register.html" class="text-blue-500 hover:underline">Register here</a>
              </p>
            </div>
          </div>
        </form>
      </div>
    </div>

    <!-- Right Side: Background Image -->
    <div class="background"></div>

  </div>

</body>
</html>
