
<template>
  <section class="portfolio-container">
    <div class="portfolio-content">
      <p class="eyebrow">Selected work</p>
      <h1 class="title">Projects</h1>

      <p class="description">
        Explore my public GitHub repositories. This list updates automatically
        from GitHub as I continue learning and building.
      </p>

      <div v-if="loading" class="state-card" role="status" aria-live="polite">
        <span class="loader" aria-hidden="true"></span>
        <span>Loading repositories from GitHub...</span>
      </div>

      <div v-else-if="error" class="state-card error-state" role="alert">
        <div>
          <h2>Repositories aren’t available right now</h2>
          <p>{{ error }}</p>
        </div>
        <button class="retry-button" type="button" @click="getRepositories">
          Try again
        </button>
      </div>

      <div v-else-if="repositories.length === 0" class="state-card">
        <p>No public repositories were found.</p>
      </div>

      <div v-else class="repository-list">
        <article
          v-for="repo in repositories"
          :key="repo.id"
          class="repository-card"
        >
          <div class="card-heading">
            <h2>
              <a
                :href="repo.html_url"
                target="_blank"
                rel="noopener noreferrer"
                :aria-label="`View ${repo.name} on GitHub (opens in a new tab)`"
              >
                {{ repo.name }}
              </a>
            </h2>
            <span class="repo-language">{{ repo.language || 'Repository' }}</span>
          </div>

          <p class="repo-description">
            {{ repo.description || 'No description available.' }}
          </p>

          <div class="repo-details">
            <span>Updated <time :datetime="repo.updated_at">{{ formatDate(repo.updated_at) }}</time></span>
            <span aria-label="Stars">★ {{ repo.stargazers_count }}</span>
          </div>
          <a
            class="repository-link"
            :href="repo.html_url"
            target="_blank"
            rel="noopener noreferrer"
            :aria-label="`Open ${repo.name} on GitHub (opens in a new tab)`"
          >
            View repository <span aria-hidden="true">↗</span>
          </a>
        </article>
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
  loading.value = true
  error.value = ''

  try {
    const response = await fetch(
      `https://api.github.com/users/${githubUsername}/repos?sort=updated&per_page=100`
    )

    if (!response.ok) {
      if (response.status === 403 && response.headers.get('x-ratelimit-remaining') === '0') {
        throw new Error('GitHub API rate limit reached. Please try again in a few minutes.')
      }

      throw new Error(`GitHub returned an error (${response.status}). Please try again.`)
    }

    const data = await response.json()
    if (!Array.isArray(data)) {
      throw new Error('GitHub returned an unexpected response. Please try again.')
    }

    repositories.value = data
  } catch (err) {
    error.value = err instanceof Error
      ? err.message
      : 'Unable to load repositories. Please try again later.'
  } finally {
    loading.value = false
  }
}

const formatDate = (date) => {
  const updatedAt = new Date(date)
  if (Number.isNaN(updatedAt.getTime())) {
    return 'Unknown'
  }

  return updatedAt.toLocaleDateString(undefined, {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
  })
}

onMounted(() => {
  getRepositories()
})
</script>

<style scoped>
.portfolio-container {
  display: flex;
  justify-content: center;
  padding: 4rem 1.5rem;
  background: var(--gray-light);
}

.portfolio-content {
  max-width: 1080px;
  width: 100%;
}

.eyebrow {
  margin-bottom: 0.55rem;
  color: var(--primary-blue);
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

.title {
  margin-bottom: 0.7rem;
  color: var(--primary-dark);
  font-size: clamp(2.3rem, 5vw, 3.2rem);
  line-height: 1.15;
  letter-spacing: -0.04em;
}

.description {
  max-width: 650px;
  margin-bottom: 2rem;
  color: var(--text-muted);
  font-size: 1.05rem;
  line-height: 1.8;
}

.repository-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 300px), 1fr));
  gap: 1.2rem;
}

.repository-card {
  min-width: 0;
  display: flex;
  flex-direction: column;
  padding: 1.5rem;
  border: 1px solid var(--border);
  border-radius: 15px;
  background: var(--surface);
  box-shadow: 0 8px 26px rgba(20, 35, 56, 0.05);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.repository-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 14px 32px rgba(20, 35, 56, 0.1);
}

.card-heading {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 0.75rem;
  margin-bottom: 0.85rem;
}

.repository-card h2 {
  min-width: 0;
  font-size: 1.2rem;
  line-height: 1.35;
}

.repository-card h2 a {
  overflow-wrap: anywhere;
  color: var(--primary-dark);
  text-decoration: none;
}

.repository-card h2 a:hover,
.repository-link:hover {
  color: #245db6;
}

.repo-language {
  flex: 0 0 auto;
  padding: 0.25rem 0.55rem;
  border-radius: 999px;
  color: #2457a5;
  background: #f0f6ff;
  font-size: 0.75rem;
  font-weight: 650;
}

.repo-description {
  flex: 1;
  margin-bottom: 1.2rem;
  color: var(--text-muted);
  font-size: 0.95rem;
  line-height: 1.65;
}

.repo-details {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 0.5rem 1rem;
  margin-bottom: 1rem;
  padding-top: 0.85rem;
  border-top: 1px solid #e0e0e0;
  color: var(--text-muted);
  font-size: 0.82rem;
}

.repo-details time {
  font-weight: 600;
}

.repository-link {
  align-self: flex-start;
  color: var(--primary-blue);
  font-size: 0.9rem;
  font-weight: 650;
  text-decoration: none;
}

.state-card {
  display: flex;
  align-items: center;
  gap: 0.9rem;
  padding: 1.25rem 1.4rem;
  border: 1px solid var(--border);
  border-radius: 12px;
  color: var(--text-muted);
  background: var(--surface);
}

.error-state {
  justify-content: space-between;
  gap: 1.5rem;
  border-color: #f0caca;
  background: #fffafa;
}

.error-state h2 {
  margin-bottom: 0.25rem;
  color: #8c2f35;
  font-size: 1.05rem;
}

.error-state p {
  color: #714c50;
  font-size: 0.92rem;
}

.retry-button {
  flex: 0 0 auto;
  padding: 0.6rem 0.9rem;
  border: 0;
  border-radius: 8px;
  color: var(--text-light);
  background: var(--primary-blue);
  font-weight: 600;
}

.retry-button:hover {
  background: #2867cf;
}

.loader {
  width: 20px;
  height: 20px;
  border: 2px solid #d9e5f4;
  border-top-color: var(--primary-blue);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

@media (max-width: 768px) {
  .portfolio-container {
    padding: 2.75rem 1.25rem;
  }
}

@media (max-width: 480px) {
  .error-state {
    align-items: flex-start;
    flex-direction: column;
  }

  .repository-card {
    padding: 1.2rem;
  }
}
</style>
