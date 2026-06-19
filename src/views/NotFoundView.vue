<template>
  <div class="not-found-container">
    <div class="error-code">404</div>
    <h1 class="error-title">Oops! Page Not Found</h1>
    <p class="error-message">
      The page you are looking for might have been removed, had its name changed, or is temporarily unavailable.
    </p>
    <router-link to="/" class="back-home-btn">
      &larr; Back to Home
    </router-link>
  </div>
</template>

<style scoped>
.not-found-container {
  max-width: 600px;
  margin: 100px auto;
  padding: 0 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  text-align: center;
}

.error-code {
  font-size: 8rem;
  font-weight: 800;
  color: #007bff;
  line-height: 1;
  margin-bottom: 10px;
  letter-spacing: -2px;
  /* បន្ថែម Effect ស្រមោលតិចៗលើអក្សរ */
  text-shadow: 4px 4px 0px rgba(0, 123, 255, 0.1);
}

.error-title {
  font-size: 2.2rem;
  color: #111;
  margin: 0 0 15px 0;
}

.error-message {
  font-size: 1.1rem;
  color: #666;
  line-height: 1.6;
  margin-bottom: 40px;
}

.back-home-btn {
  display: inline-block;
  background: #1a1a1a;
  color: white;
  padding: 14px 30px;
  border-radius: 8px;
  font-weight: 600;
  text-decoration: none;
  transition: all 0.2s ease;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.back-home-btn:hover {
  background: #007bff;
  transform: translateY(-2px);
  box-shadow: 0 8px 15px rgba(0, 123, 255, 0.2);
}
</style>