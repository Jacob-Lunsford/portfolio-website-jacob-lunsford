
<template>
  <section class="portfolio-container">
    <div class="portfolio-content">
      <h1 class="title">My Portfolio</h1>

      <p class="description">
        Here are my GitHub repositories and projects.
        This page automatically retrieves my public
        repositories from GitHub.
      </p>

      <p v-if="loading" class="message">
        Loading repositories...
      </p>

      <p v-if="error" class="error-message">
        {{ error }}
      </p>

      <div v-if="!loading && !error" class="repository-list">
        <div
          v-for="repo in repositories"
          :key="repo.id"
          class="repository-card"
        >
          <h2>
            <a
              :href="repo.html_url"
              target="_blank"
              rel="noopener noreferrer"
            >
              {{ repo.name }}
            </a>
          </h2>

          <p class="repo-description">
            {{ repo.description || 'No description available.' }}
          </p>

          <div class="repo-details">
            <p>
              <strong>Language:</strong>
              {{ repo.language || 'Not specified' }}
            </p>

            <p>
              <strong>Last Updated:</strong>
              {{ formatDate(repo.updated_at) }}
            </p>
          </div>
        </div>

        <p v-if="repositories.length === 0" class="message">
          No public repositories were found.
        </p>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const repositories = ref([])
const loading = ref(true)
const error = ref('')

const githubUsername = 'Jacob-Lunsford'

const getRepositories = async () => {
  try {
    loading.value = true
    error.value = ''

    const response = await fetch(
      `https://api.github.com/users/${githubUsername}/repos?sort=updated&per_page=100`
    )

    if (!response.ok) {
      throw new Error('Unable to load repositories. Please try again later.')
    }

    repositories.value = await response.json()

  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

const formatDate = (date) => {
  return new Date(date).toLocaleDateString()
}

onMounted(() => {
  getRepositories()
})
</script>

<style scoped>
.portfolio-container {
  display: flex;
  justify-content: center;
  padding: 3rem 1.5rem;
  background: #f2f4f7;
}

.portfolio-content {
  max-width: 1000px;
  width: 100%;
}

.title {
  font-size: 2.8rem;
  margin-bottom: 1rem;
  color: #1e2a38;
}

.description {
  font-size: 1.1rem;
  line-height: 1.6;
  color: #2c2c2c;
  margin-bottom: 2rem;
}

.repository-list {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5rem;
}

.repository-card {
  background: #ffffff;
  padding: 1.5rem;
  border-radius: 12px;
  border: 1px solid #d9dee5;
  border-left: 4px solid #3a7dff;
  box-shadow: 0 3px 8px rgba(0, 0, 0, 0.08);
}

.repository-card h2 {
  font-size: 1.4rem;
  margin-bottom: 1rem;
}

.repository-card h2 a {
  color: #1e2a38;
  text-decoration: none;
}

.repository-card h2 a:hover {
  color: #3a7dff;
}

.repo-description {
  font-size: 1rem;
  line-height: 1.5;
  color: #2c2c2c;
  margin-bottom: 1.5rem;
}

.repo-details {
  border-top: 1px solid #e0e0e0;
  padding-top: 1rem;
}

.repo-details p {
  font-size: 0.95rem;
  color: #444444;
  margin-bottom: 0.5rem;
}

.message {
  font-size: 1.1rem;
  color: #1e2a38;
  margin: 1.5rem 0;
}

.error-message {
  font-size: 1.1rem;
  color: #c0392b;
  background: #fceaea;
  padding: 1rem;
  border-radius: 8px;
}

@media (max-width: 768px) {
  .repository-list {
    grid-template-columns: 1fr;
  }

  .title {
    font-size: 2.3rem;
  }

  .portfolio-container {
    padding: 2rem 1.5rem;
  }
}
</style>
