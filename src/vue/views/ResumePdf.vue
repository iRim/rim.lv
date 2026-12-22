<script setup>
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import { faGlobe, faLocationDot } from '@fortawesome/free-solid-svg-icons'
import { header, languages, siteContent, socials, workExperience } from '@/config'
import { i18n } from '@/config/i18n'
import { formatDate } from '@/utils/date'

const links = socials.filter(({ name }) => name !== 'Email')
const email = socials.find(({ name }) => name === 'Email')
const jobs = [...workExperience].reverse()

function displayUrl(url) {
  return url.replace(/^https?:\/\/(www\.)?/, '').replace(/\/$/, '')
}

function periodLabel({ from, to }) {
  const month = (date) => formatDate(date, i18n.dateFormat, i18n.locale)
  return `${month(from)} – ${to ? month(to) : i18n.labels.present}`
}
</script>

<template>
  <main class="pdf-page">
    <header>
      <h1>{{ header.title }}</h1>
      <p class="pdf-role">{{ siteContent.role }} <span>{{ siteContent.specialism }}</span></p>
      <p class="pdf-contact">
        <span><FontAwesomeIcon :icon="faLocationDot" aria-hidden="true" />Ivano-Frankivsk region, Ukraine</span>
        <a v-if="email" :href="email.url"><FontAwesomeIcon :icon="email.icon" aria-hidden="true" />{{ email.title }}</a>
        <a href="https://rim.lv" target="_blank" rel="noopener noreferrer"><FontAwesomeIcon :icon="faGlobe" aria-hidden="true" />rim.lv</a>
      </p>
      <p class="pdf-contact">
        <a v-for="link in links" :key="link.name" :href="link.url" target="_blank" rel="noopener noreferrer">
          <FontAwesomeIcon :icon="link.icon" aria-hidden="true" />{{ displayUrl(link.url) }}
        </a>
      </p>
    </header>
    <section>
      <h2>Professional Summary</h2>
      <p>{{ header.description }}</p>
    </section>
    <section>
      <h2>Technical Skills</h2>
      <p v-for="(skills, group) in siteContent.skillGroups" :key="group">
        <strong>{{ group }}:</strong> {{ skills.join(', ') }}
      </p>
    </section>
    <section>
      <h2>Professional Experience</h2>
      <article v-for="job in jobs" :key="job.period.from.getTime()" class="pdf-job">
        <h3>
          {{ job.freelance ? i18n.labels.freelance : job.company }}
          <span>— {{ job.position || siteContent.role }}</span>
        </h3>
        <p class="pdf-period">{{ periodLabel(job.period) }}</p>
        <ul>
          <li v-for="point in job.highlights || [job.description]" :key="point">{{ point }}</li>
        </ul>
        <p class="pdf-stack"><strong>Technologies:</strong> {{ job.technologies.join(', ') }}</p>
      </article>
    </section>
    <section class="pdf-languages">
      <h2>Languages</h2>
      <p>
        <template v-for="(level, language, index) in languages" :key="language">
          <span v-if="index"> · </span><strong>{{ language }}</strong> — {{ level }}
        </template>
      </p>
    </section>
  </main>
</template>
