<template>
  <div class="about-container">
    <div class="about-card">
      <div class="about-header">
        <h1 class="about-title">About Me</h1>
        <div class="title-line"></div>
      </div>
      
      <p class="about-text">
        Hello! I am a passionate Vue.js Developer who loves turning complex problems into simple, beautiful, and intuitive designs. I focus on writing clean, elegant, and efficient code.
      </p>

      <h3 class="skills-title">My Toolbox & Skills</h3>
      <div class="skills-grid">
        <div class="skill-tag">Vue.js</div>
        <div class="skill-tag">JavaScript (ES6+)</div>
        <div class="skill-tag">Vite</div>
        <div class="skill-tag">Vue Router</div>
        <div class="skill-tag">HTML5 & CSS3</div>
        <div class="skill-tag">Responsive Design</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.about-container {
  max-width: 800px;
  margin: 60px auto;
  padding: 0 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.about-card {
  background: white;
  border-radius: 16px;
  padding: 40px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
  border: 1px solid #eee;
}

.about-header {
  margin-bottom: 25px;
}

.about-title {
  font-size: 2.2rem;
  color: #111;
  margin: 0 0 10px 0;
}

.title-line {
  width: 60px;
  height: 4px;
  background: #007bff;
  border-radius: 2px;
}

.about-text {
  font-size: 1.1rem;
  color: #555;
  line-height: 1.7;
  margin-bottom: 35px;
}

.skills-title {
  font-size: 1.3rem;
  color: #222;
  margin-bottom: 15px;
}

.skills-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.skill-tag {
  background: #f1f3f5;
  color: #495057;
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 0.95rem;
  font-weight: 500;
  border: 1px solid #e9ecef;
  transition: all 0.2s ease;
}

.skill-tag:hover {
  background: #007bff;
  color: white;
  border-color: #007bff;
}
</style>