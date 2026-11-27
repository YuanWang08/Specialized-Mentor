<script setup lang="ts">
import { mentorTypes, type MentorTypeId } from '~/data/mentorTypes'
import { outstanding } from '~/data/outstanding'
import { resultsYear } from '~/data/results'
import { useLocalized } from '~/data/i18n'

const { t } = useI18n()
const { t: tc } = useLocalized()
const localePath = useLocalePath()

const year = computed(() => tc(resultsYear))
usePageSeo(() => ({
  title: t('outstanding.title', { year: year.value }),
  description: t('outstanding.lead', { n: outstanding.length }),
}))

const filter = ref<MentorTypeId | 'all'>('all')
const shown = computed(() =>
  filter.value === 'all' ? outstanding : outstanding.filter((m) => m.type === filter.value),
)
const countOf = (id: MentorTypeId) => outstanding.filter((m) => m.type === id).length
const counts = computed(() => Object.fromEntries(mentorTypes.map((m) => [m.id, countOf(m.id)])))
</script>

<template>
  <div class="page">
    <PageHero
      eyebrow="OUTSTANDING MENTORS"
      eyebrow-lang="en"
      :title="t('outstanding.title', { year })"
      :lead="t('outstanding.lead', { n: outstanding.length })"
    >
      <template #aside>
        <div class="award-history">
          <a
            href="https://love.adm.ncu.edu.tw/NCU_counsel/tutor-award-2"
            target="_blank"
            rel="noopener noreferrer"
            class="btn btn--ghost award-history__link"
            aria-describedby="award-history-description"
          >
            <span>{{ t('outstanding.historyLink') }}</span>
            <span class="award-history__window">{{ t('common.newWindow') }}</span>
          </a>
          <p id="award-history-description" class="award-history__description">
            {{ t('outstanding.historyDescription') }}
          </p>
        </div>
      </template>
    </PageHero>

    <section class="section section--white">
      <div class="wrap">
        <FilterTabs
          v-model="filter"
          :counts="counts"
          :total="outstanding.length"
          :label="t('outstanding.filterLabel')"
          :unit="t('units.person')"
        />

        <h2 class="sr-only">{{ t('outstanding.listHeading') }}</h2>
        <ul class="grid-4">
          <li v-for="m in shown" :key="m.id"><MentorCard :mentor="m" /></li>
        </ul>
        <p class="ai-note">{{ t('home.photoAiNote') }}</p>
      </div>
    </section>

    <section class="section section--tint">
      <div class="wrap cta">
        <div>
          <h2>{{ t('outstanding.ctaTitle') }}</h2>
          <p>{{ t('outstanding.ctaBody') }}</p>
        </div>
        <NuxtLink :to="localePath('/voices')" class="btn btn--solid">
          {{ t('outstanding.ctaBtn') }} <AppIcon name="arrow" :size="13" class="btn__arrow" />
        </NuxtLink>
      </div>
    </section>
  </div>
</template>

<style scoped>
.award-history { text-align: right; }
.award-history__link {
  max-width: 100%;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0 4px;
  font-size: 1rem;
}
.award-history__window { font-size: 0.875rem; }
.award-history__description {
  margin: 12px 0 0;
  font-size: 0.875rem;
  line-height: 1.8;
  color: var(--ink-2);
}
@media (max-width: 960px) {
  .award-history { text-align: left; }
}

/* 導師照片為 AI 生成：極小的字、靠右，不搶畫面 */
.ai-note { margin: 10px 0 0; text-align: right; font-size: 11.5px; color: var(--ink-3); }
.grid-4 { list-style: none; display: grid; grid-template-columns: repeat(4, 1fr); gap: 20px; }

.cta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  flex-wrap: wrap;
}
.cta h2 { font-family: var(--serif); font-size: 22px; color: var(--navy-800); }
.cta p { margin: 6px 0 0; font-size: 14.5px; color: var(--ink-2); }

@media (max-width: 1080px) { .grid-4 { grid-template-columns: repeat(3, 1fr); } }
@media (max-width: 640px) { .grid-4 { grid-template-columns: repeat(2, 1fr); gap: 14px; } }
/* 雙欄時項目數為奇數：最後一個置中 */
@media (min-width: 431px) and (max-width: 640px) {
  .grid-4 > li:last-child:nth-child(odd) {
    grid-column: 1 / -1;
    justify-self: center;
    width: calc((100% - 14px) / 2);
  }
}

/* 英文卡片在 2 欄下會過窄，最窄的螢幕改單欄 */
@media (max-width: 430px) {
  .grid-5, .grid-4, .grid-3, .grid-2 { grid-template-columns: 1fr; }
}
</style>
