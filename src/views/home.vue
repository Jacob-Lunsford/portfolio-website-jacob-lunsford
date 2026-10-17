<template>
  <section class="home-container">
    <div class="hero">
      <img
        class="profile-img"
        src="/profile.jpg"
        alt="Professional photo of Jacob Lunsford"
      />

      <div class="intro">
        <h1 class="title">Jacob Lunsford</h1>
        <h2 class="subtitle">Aspiring  Developer</h2>

        <p class="description">
          Since a young age, I’ve been fascinated with technology and how things
          work behind the scenes. That curiosity pushed me to self‑teach nearly
          everything I know today from basic HTML to building full web
          applications. I’m now pursuing a future in web development, focusing
          on creating clean, modern, and meaningful digital experiences.
        </p>

        <p class="description">
          My goal is to continue growing as a developer, learning new things
          everyday about technology and the applications of developing applications.
         I’m committed to building a career where I can solve real problems, design intuitive
         interfaces, and contribute to impactful projects.
        </p>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.home-container {
  display: flex;
  justify-content: center;
  padding: 3rem 1.5rem;
  background: #f2f4f7;
}

.hero {
  max-width: 900px;
  display: flex;
  flex-direction: row;
  gap: 2rem;
  align-items: center;
}

.profile-img {
  width: 260px;
  height: 260px;
  object-fit: cover;
  border-radius: 12px;
  border: 4px solid #1e2a38;
}

.intro {
  flex: 1;
}

.title {
  font-size: 2.8rem;
  margin: 0;
  color: #1e2a38;
}

.subtitle {
  font-size: 1.6rem;
  margin: 0.3rem 0 1rem;
  color: #3a7dff;
}

.description {
  font-size: 1.1rem;
  line-height: 1.6;
  color: #2c2c2c;
  margin-bottom: 1rem;
}

@media (max-width: 768px) {
  .hero {
    flex-direction: column;
    text-align: center;
  }

  .profile-img {
    width: 200px;
    height: 200px;
  }
}
</style>
