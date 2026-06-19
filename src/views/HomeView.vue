<template>
  <div class="hero-container">
    <div class="hero-content">
      <span class="greeting">Hello, I'm a Developer</span>
      <h1 class="hero-title">Welcome to My Portfolio</h1>
      <p class="hero-subtitle">
        I build beautiful, high-performance, and user-friendly web applications using modern technologies like Vue.js.
      </p>
      <div class="hero-buttons">
        <router-link to="/projects" class="btn btn-primary">View My Work</router-link>
        <router-link to="/about" class="btn btn-secondary">More About Me</router-link>
      </div>
    </div>
  </div>
</template>

<style scoped>
.hero-container {
  max-width: 1100px;
  margin: 80px auto;
  padding: 0 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  text-align: center;
}

.hero-content {
  max-width: 700px;
  margin: 0 auto;
}

.greeting {
  color: #007bff;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 0.9rem;
  display: inline-block;
  margin-bottom: 15px;
}

.hero-title {
  font-size: 3.5rem;
  color: #111;
  margin: 0 0 20px 0;
  line-height: 1.2;
}

.hero-subtitle {
  font-size: 1.25rem;
  color: #666;
  line-height: 1.6;
  margin-bottom: 40px;
}

.hero-buttons {
  display: flex;
  gap: 15px;
  justify-content: center;
}

.btn {
  padding: 12px 30px;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  text-decoration: none;
  transition: all 0.2s ease;
}

.btn-primary {
  background: #007bff;
  color: white;
}

.btn-primary:hover {
  background: #0056b3;
  transform: translateY(-2px);
}

.btn-secondary {
  background: #e9ecef;
  color: #333;
}

.btn-secondary:hover {
  background: #dedede;
  transform: translateY(-2px);
}


</style>