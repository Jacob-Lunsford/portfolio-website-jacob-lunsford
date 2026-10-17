<template>
  <nav class="navbar">
    <div class="nav-content">
      <h1 class="logo">JL</h1>
      <ul class="nav-links">
        <li><router-link to="/">Home</router-link></li>
        <li><router-link to="/about">About</router-link></li>
        <li><router-link to="/projects">Projects</router-link></li>
        <li><router-link to="/contact">Contact</router-link></li>
      </ul>
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  background: var(--primary-dark);
  padding: 1rem 0;
  color: var(--text-light);
}

.nav-content {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 1.8rem;
  font-weight: 700;
  color: var(--text-light);
}

.nav-links {
  list-style: none;
  display: flex;
  gap: 1.5rem;
}

.nav-links a {
  color: var(--text-light);
  text-decoration: none;
  font-size: 1.1rem;
  transition: 0.2s;
}

.nav-links a:hover {
  color: var(--primary-blue);
}

@media (max-width: 768px) {
  .nav-links {
    gap: 1rem;
  }
}
</style>
