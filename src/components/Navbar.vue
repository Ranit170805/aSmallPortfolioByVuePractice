<template>
  <nav class="navbar">
    <div class="nav-container">
      <div class="logo">MyPortfolio</div>
      <div class="nav-links">
        <router-link to="/">Home</router-link>
        <router-link to="/about">About</router-link>
        <router-link to="/projects">Projects</router-link>
      </div>
    </div>
  </nav>
</template>

<style scoped>
body {
  margin: 0;
  padding: 0;
  background-color: #f8f9fa; 
  color: #333;
}
.navbar {
  background: #1a1a1a;
  padding: 18px 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.nav-container {
  max-width: 1100px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
}

.logo {
  color: #ffffff;
  font-size: 1.4rem;
  font-weight: bold;
  letter-spacing: 1px;
}

.nav-links a {
  color: #cccccc;
  text-decoration: none;
  margin-left: 25px;
  font-size: 1rem;
  font-weight: 500;
  transition: color 0.2s ease;
}

.nav-links a:hover {
  color: #ffffff;
}


.router-link-active {
  color: #007bff !important; 
  border-bottom: 2px solid #007bff;
  padding-bottom: 5px;
}
</style>