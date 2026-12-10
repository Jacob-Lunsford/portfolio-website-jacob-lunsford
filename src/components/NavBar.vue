<template>
  <header class="site-header">
    <nav class="nav-content" aria-label="Main navigation">
      <router-link to="/" class="brand" aria-label="Jacob Lunsford home">
        <span class="brand-mark" aria-hidden="true">JL</span>
        <span class="brand-name">Jacob Lunsford</span>
      </router-link>

      <ul class="nav-links">
        <li><router-link to="/" class="nav-link" exact-active-class="is-active">Home</router-link></li>
        <li><router-link to="/about" class="nav-link" active-class="is-active">About</router-link></li>
        <li><router-link to="/projects" class="nav-link" active-class="is-active">Projects</router-link></li>
      </ul>
    </nav>
  </header>
</template>

<style scoped>
.site-header {
  position: relative;
  z-index: 1;
  background: var(--primary-dark);
  color: var(--text-light);
  box-shadow: 0 4px 18px rgba(20, 35, 56, 0.12);
}

.nav-content {
  max-width: 1160px;
  min-height: 76px;
  margin: 0 auto;
  padding: 0 1.75rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 2rem;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  color: var(--text-light);
  font-weight: 700;
  text-decoration: none;
  white-space: nowrap;
}

.brand-mark {
  width: 40px;
  height: 40px;
  display: grid;
  place-items: center;
  border-radius: 12px;
  color: var(--text-light);
  background: var(--primary-blue);
  letter-spacing: 0.03em;
}

.brand-name {
  font-size: 1.05rem;
  letter-spacing: 0.01em;
}

.nav-links {
  list-style: none;
  display: flex;
  align-items: center;
  gap: 0.4rem;
}

.nav-link {
  display: inline-block;
  padding: 0.6rem 0.9rem;
  border-radius: 8px;
  color: #d9e3f0;
  text-decoration: none;
  font-size: 0.95rem;
  font-weight: 600;
  transition: color 0.2s ease, background-color 0.2s ease;
}

.nav-link:hover,
.nav-link.is-active {
  color: var(--text-light);
  background: rgba(255, 255, 255, 0.12);
}

@media (max-width: 560px) {
  .nav-content {
    min-height: 0;
    padding: 1rem 1.25rem;
    align-items: flex-start;
    flex-direction: column;
    gap: 0.8rem;
  }

  .nav-links {
    width: 100%;
    gap: 0.25rem;
  }

  .nav-link {
    padding: 0.5rem 0.7rem;
    font-size: 0.9rem;
  }
}
</style>
