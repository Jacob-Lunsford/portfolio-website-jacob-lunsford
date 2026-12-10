<template>
  <section class="home-container">
    <div class="hero">
      <div class="intro">
        <p class="eyebrow">Aspiring Web Developer</p>
        <h1 class="title">Hi, I’m <span>Jacob Lunsford</span></h1>
        <h2 class="subtitle">Building thoughtful, useful web experiences.</h2>

        <p class="description">
          I’ve been curious about technology for as long as I can remember.
          That curiosity led me to teach myself web development, from the
          fundamentals of HTML and CSS to building applications with Vue. I’m
          focused on growing as a developer and creating clean, accessible
          experiences that solve real problems.
        </p>

        <div class="hero-actions">
          <router-link to="/projects" class="button button-primary">Explore my projects</router-link>
          <router-link to="/about" class="button button-secondary">More about me</router-link>
        </div>
      </div>

      <div class="profile-wrap">
        <img
          class="profile-img"
          src="/profile.jpg"
          alt="Professional photo of Jacob Lunsford"
        />
        <span class="profile-caption">Always learning. Always building.</span>
      </div>
    </div>
  </section>
</template>

<style scoped>
.home-container {
  min-height: 620px;
  display: grid;
  place-items: center;
  padding: 5rem 1.5rem;
  background:
    radial-gradient(ellipse at 82% 18%, rgba(55, 120, 229, 0.1), transparent 34%),
    var(--gray-light);
}

.hero {
  width: 100%;
  max-width: 1060px;
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
  gap: clamp(2.5rem, 7vw, 6rem);
}

.intro {
  max-width: 650px;
}

.eyebrow {
  margin-bottom: 0.9rem;
  color: var(--primary-blue);
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

.profile-img {
  width: min(320px, 34vw);
  height: min(360px, 38vw);
  object-fit: cover;
  border-radius: 28px;
  border: 8px solid var(--surface);
  box-shadow: 0 24px 60px rgba(20, 35, 56, 0.17);
}

.profile-wrap {
  flex: 0 0 auto;
  display: flex;
  align-items: center;
  flex-direction: column;
  gap: 0.9rem;
}

.title {
  font-size: clamp(2.4rem, 5vw, 4rem);
  line-height: 1.12;
  letter-spacing: -0.045em;
  color: var(--primary-dark);
}

.title span {
  color: var(--primary-blue);
}

.subtitle {
  margin: 1rem 0 1.2rem;
  color: var(--text-muted);
  font-size: clamp(1.2rem, 2.5vw, 1.65rem);
  font-weight: 500;
  line-height: 1.4;
}

.description {
  max-width: 620px;
  color: var(--text-muted);
  font-size: 1.05rem;
  line-height: 1.8;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem;
  margin-top: 1.8rem;
}

.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 46px;
  padding: 0.7rem 1.15rem;
  border: 1px solid transparent;
  border-radius: 9px;
  font-size: 0.95rem;
  font-weight: 650;
  text-decoration: none;
  transition: transform 0.2s ease, background-color 0.2s ease;
}

.button:hover {
  transform: translateY(-2px);
}

.button-primary {
  color: var(--text-light);
  background: var(--primary-blue);
}

.button-primary:hover {
  background: #2867cf;
}

.button-secondary {
  color: var(--primary-dark);
  background: var(--surface);
  border-color: var(--border);
}

.button-secondary:hover {
  background: #edf3fa;
}

.profile-caption {
  color: var(--text-muted);
  font-size: 0.85rem;
  font-weight: 600;
}

@media (max-width: 768px) {
  .home-container {
    min-height: auto;
    padding: 3.5rem 1.25rem;
  }

  .hero {
    flex-direction: column;
    align-items: flex-start;
    gap: 2.5rem;
  }

  .profile-img {
    width: min(280px, 75vw);
    height: min(320px, 85vw);
  }

  .profile-wrap {
    align-self: center;
  }
}

@media (max-width: 420px) {
  .hero-actions {
    align-items: stretch;
    flex-direction: column;
  }

  .button {
    width: 100%;
  }
}
</style>
