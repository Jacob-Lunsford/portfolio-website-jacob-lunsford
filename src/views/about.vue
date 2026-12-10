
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
        <li class="skill-chip">HTML</li>
        <li class="skill-chip">CSS</li>
        <li class="skill-chip">JavaScript</li>
        <li class="skill-chip">Vue 3</li>
        <li class="skill-chip">Vite</li>
        <li class="skill-chip">Git and GitHub</li>
        <li class="skill-chip">Responsive Web Design</li>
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
  padding: 4rem 1.5rem;
  background: var(--gray-light);
}

.about-content {
  max-width: 820px;
  width: 100%;
  padding: clamp(1.5rem, 5vw, 3.5rem);
  border: 1px solid var(--border);
  border-radius: 20px;
  background: var(--surface);
  box-shadow: 0 16px 48px rgba(20, 35, 56, 0.06);
}

.title {
  margin-bottom: 1.5rem;
  color: var(--primary-dark);
  font-size: clamp(2.2rem, 5vw, 3rem);
  line-height: 1.15;
  letter-spacing: -0.04em;
}

.subtitle {
  margin: 2rem 0 0.8rem;
  color: var(--primary-blue);
  font-size: 1.35rem;
  font-weight: 650;
}

.description {
  color: var(--text-muted);
  font-size: 1.05rem;
  line-height: 1.8;
  margin-bottom: 1rem;
}

.skills-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-bottom: 1.5rem;
  list-style: none;
}

.skill-chip {
  padding: 0.45rem 0.8rem;
  border: 1px solid #d5e4fa;
  border-radius: 999px;
  color: #2457a5;
  background: #f0f6ff;
  font-size: 0.9rem;
  font-weight: 600;
}

@media (max-width: 768px) {
  .about-container {
    padding: 2.5rem 1.25rem;
  }
}
</style>
