<template>
  <div class="projects-container">
    <h1 class="page-title">My Projects</h1>
    <p class="page-subtitle">Here are some of the projects I have worked on.</p>

    <div class="projects-grid">
      <router-link to="/projects/1" class="project-card">
        <div class="card-icon">💻</div>
        <h3>POS System</h3>
        <p>A point of sale project for businesses.</p>
        <span class="view-btn">View Detail &rarr;</span>
      </router-link>

      <router-link to="/projects/2" class="project-card">
        <div class="card-icon">💰</div>
        <h3>Finance Tracker</h3>
        <p>An application to track income and expenses.</p>
        <span class="view-btn">View Detail &rarr;</span>
      </router-link>

      <router-link to="/projects/3" class="project-card">
        <div class="card-icon">🛒</div>
        <h3>E-Commerce Website</h3>
        <p>An online shopping platform with full features.</p>
        <span class="view-btn">View Detail &rarr;</span>
      </router-link>
    </div>
  </div>
</template>

<style scoped>
.projects-container {
  max-width: 1100px;
  margin: 40px auto;
  padding: 0 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.page-title {
  font-size: 2.5rem;
  color: #222;
  margin-bottom: 5px;
}

.page-subtitle {
  color: #666;
  margin-bottom: 40px;
  font-size: 1.1rem;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 25px;
}

.project-card {
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 12px;
  padding: 25px;
  text-decoration: none;
  color: inherit;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
}

.project-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 20px rgba(0, 0, 0, 0.1);
  border-color: #007bff;
}

.card-icon {
  font-size: 2.5rem;
  margin-bottom: 15px;
}

.project-card h3 {
  margin: 0 0 10px 0;
  font-size: 1.4rem;
  color: #111;
}

.project-card p {
  color: #555;
  font-size: 0.95rem;
  line-height: 1.5;
  margin: 0 0 20px 0;
  flex-grow: 1;
}

.view-btn {
  color: #007bff;
  font-weight: 600;
  font-size: 0.95rem;
  transition: color 0.2s;
}

.project-card:hover .view-btn {
  color: #0056b3;
}
</style>