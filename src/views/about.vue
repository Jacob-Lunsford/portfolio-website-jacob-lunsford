
<template>
  <section class="about-container">
    <div class="about-content">
      <h1 class="title">About Me</h1>

      <p class="description">
        My name is Jacob Lunsford. I have been interested in
        technology from a young age and have always enjoyed
        learning how things work behind the scenes. My curiosity
        about technology led me to teach myself programming
        and explore web development.
      </p>

      <p class="description">
        I enjoy learning new things and working on projects
        that allow me to improve my technical skills. I am
        especially interested in creating websites and
        applications that are clean, modern, and easy to use.
      </p>

      <h2 class="subtitle">My Technical Skills</h2>

      <p class="description">
        I have gained experience working with the following
        technologies through learning and building projects:
      </p>

      <ul class="skills-list">
        <li>HTML</li>
        <li>CSS</li>
        <li>JavaScript</li>
        <li>Vue 3</li>
        <li>Vite</li>
        <li>Git and GitHub</li>
        <li>Responsive Web Design</li>
      </ul>

      <h2 class="subtitle">My Goals</h2>

      <p class="description">
        My goal is to continue developing my programming
        abilities and gain more experience creating websites
        and applications. I want to keep learning new
        technologies, improve my problem-solving skills,
        and eventually build a career where I can use
        technology to create useful solutions.
      </p>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.about-container {
  display: flex;
  justify-content: center;
  padding: 3rem 1.5rem;
  background: #f2f4f7;
}

.about-content {
  max-width: 900px;
  width: 100%;
}

.title {
  font-size: 2.8rem;
  margin-bottom: 1.5rem;
  color: #1e2a38;
}

.subtitle {
  font-size: 1.6rem;
  margin: 1.5rem 0 1rem;
  color: #3a7dff;
}

.description {
  font-size: 1.1rem;
  line-height: 1.6;
  color: #2c2c2c;
  margin-bottom: 1rem;
}

.skills-list {
  margin-left: 2rem;
  margin-bottom: 1.5rem;
  color: #2c2c2c;
  font-size: 1.1rem;
  line-height: 1.8;
}

@media (max-width: 768px) {
  .about-container {
    padding: 2rem 1.5rem;
  }

  .title {
    font-size: 2.3rem;
  }
}
</style>
