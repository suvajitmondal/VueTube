  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #f4f6f8;
    }
    header {
      background: #1f2937;
      color: white;
      padding: 15px 30px;
      display: flex;
      gap: 20px;
    }
    header button {
      background: transparent;
      border: none;
      color: #9ca3af;
      font-size: 16px;
      cursor: pointer;
    }
    header button.active {
      color: #ffffff;
      border-bottom: 2px solid #38bdf8;
      padding-bottom: 4px;
    }
    
    .container {
      max-width: 400px;
      margin: 40px auto;
      background: white;
      padding: 25px;
      border-radius: 8px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    h2 {
      margin-bottom: 20px;
    }
    input {
      width: 100%;
      padding: 10px;
      margin-bottom: 15px;
      border: 1px solid #d1d5db;
      border-radius: 4px;
    }
    button.submit {
      width: 100%;
      padding: 10px;
      background: #2563eb;
      color: white;
      border: none;
      border-radius: 4px;
      cursor: pointer;
    }
    .info p {
      margin: 8px 0;
    }
  </style>
</head>
<body>

<div id="app">
  <!-- Header Tabs -->
  <header>
    <button
      :class="{ active: activeTab === 'login' }"
      @click="activeTab = 'login'"
    >
      Login
    </button>
    <button
      :class="{ active: activeTab === 'register' }"
      @click="activeTab = 'register'"
    >
      Register
    </button>
    <button
      :class="{ active: activeTab === 'profile' }"
      @click="activeTab = 'profile'"
    >
      Profile
    </button>
  </header>

  <!-- Content -->
  <div class="container">

    <!-- Login -->
    <div v-if="activeTab === 'login'">
      <h2>Login</h2>
      <input type="email" v-model="login.email" placeholder="Email" />
      <input type="password" v-model="login.password" placeholder="Password" />
      <button class="submit" @click="handleLogin">Login</button>
    </div>

    <!-- Register -->
    <div v-if="activeTab === 'register'">
      <h2>Register</h2>
      <input type="text" v-model="register.name" placeholder="Full Name" />
      <input type="email" v-model="register.email" placeholder="Email" />
      <input type="password" v-model="register.password" placeholder="Password" />
      <button class="submit" @click="handleRegister">Register</button>
    </div>

    <!-- Profile -->
    <div v-if="activeTab === 'profile'" class="info">
      <h2>Personal Information</h2>
      <p><strong>Name:</strong> {{ user.name }}</p>
      <p><strong>Email:</strong> {{ user.email }}</p>
      <button class="submit" @click="logout">Logout</button>
    </div>

  </div>
</div>

<script>
const { createApp, ref, reactive } = Vue;

createApp({
  setup() {
    // FIX: state must be defined inside setup and returned
    const activeTab = ref('login');
    const isLoggedIn = ref(false);

    const login = reactive({
      email: '',
      password: ''
    });

    const register = reactive({
      name: '',
      email: '',
      password: ''
    });

    const user = reactive({
      name: '',
      email: ''
    });

    const handleRegister = () => {
      user.name = register.name;
      user.email = register.email;
      alert('Registration successful. You may now log in from the Login tab.');
      // Do NOT switch tabs automatically
    };

    const handleLogin = () => {
      if (login.email && login.email === user.email) {
        isLoggedIn.value = true;
        alert('Login successful. You can now open the Profile tab.');
        // Do NOT switch tabs automatically
      } else {
        alert('Invalid credentials');
      }
    };

    const logout = () => {
      isLoggedIn.value = false;
      login.email = '';
      login.password = '';
      alert('Logged out successfully.');
      // Do NOT switch tabs automatically
    };

    // Basic runtime sanity checks (simple test cases)
    console.assert(activeTab.value === 'login', 'Default tab should be login');
    console.assert(isLoggedIn.value === false, 'User should be logged out initially');

    return {
      activeTab,
      isLoggedIn,
      login,
      register,
      user,
      handleRegister,
      handleLogin,
      logout
    };
  }
}).mount('#app');
</script>

</body>
</html>
