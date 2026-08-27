<script setup>
import { ref, computed } from 'vue'
import content from './content.json'
import SiteHeader from './components/SiteHeader.vue'

const BASE = import.meta.env.BASE_URL
const publicAsset = (name) => `${BASE}${name}`
const pdfUrl = publicAsset('resume.pdf')

const tab = ref('web') // 'web' | 'pdf'

const onPrint = () => window.print()
</script>

<template>
  <SiteHeader />
  <main class="shell no-print-target reveal">
    <!-- action bar (hidden in print) -->
    <div class="no-print flex items-center justify-between mb-10 gap-4 flex-wrap">
      <div class="flex gap-1 p-1 border border-line rounded-sm">
        <button v-for="t in [{k:'web',l:'网页版'},{k:'pdf',l:'PDF 原生版'}]" :key="t.k"
          @click="tab = t.k"
          :class="['px-4 py-1.5 font-mono text-[0.72rem] uppercase tracking-[0.08em] rounded-sm transition-colors duration-200',
                   tab===t.k ? 'bg-accent text-bg' : 'text-muted hover:text-ink']">
          {{ t.l }}
        </button>
      </div>
      <div class="flex gap-3">
        <button @click="onPrint"
          class="px-4 py-2 border border-line rounded-sm font-mono text-[0.72rem] uppercase tracking-[0.08em] hover:border-accent hover:text-accent transition-colors duration-200">
          Print
        </button>
        <a :href="pdfUrl" download
          class="px-4 py-2 bg-accent text-bg rounded-sm font-mono text-[0.72rem] uppercase tracking-[0.08em] hover:opacity-90 transition-opacity duration-200">
          ↓ Download PDF
        </a>
      </div>
    </div>

    <!-- PDF iframe view -->
    <Transition name="fade" mode="out-in">
      <iframe v-if="tab==='pdf'" :src="pdfUrl"
        key="pdf"
        class="w-full h-[80vh] rounded-lg border border-line" title="Resume PDF"></iframe>

      <!-- web resume view -->
      <article v-else key="web" class="max-w-read mx-auto">
        <header class="resume-head grid gap-10 items-end pb-10 border-b border-line reveal
                        md:grid-cols-[1fr_170px]">
          <div>
            <p class="eyebrow">{{ content.name }}</p>
            <h1 class="font-display font-bold leading-[0.9] tracking-tightest text-[clamp(3rem,7vw,6rem)] m-0">
              {{ content.headline[0] }}<br>
              <em class="not-italic text-accent">{{ content.headline[1] }}</em>
            </h1>
            <p class="lede">{{ content.summary }}</p>
          </div>
          <img :src="publicAsset('portrait.jpg')" alt="肖一招"
            class="w-full grayscale border border-line md:w-[170px]">
        </header>

        <section class="resume-section border-t border-line py-10 reveal" style="animation-delay:.1s">
          <p class="eyebrow">Education</p>
          <h2 class="font-display font-medium text-[1.8rem] my-1">{{ content.education.school }} · {{ content.education.major }}</h2>
          <p class="text-muted leading-relaxed">{{ content.education.degree }}，{{ content.education.period }} · GPA {{ content.education.gpa }}</p>
        </section>

        <section class="resume-section border-t border-line py-10 reveal" style="animation-delay:.18s">
          <p class="eyebrow">Experience</p>
          <article v-for="item in content.experience" :key="item.place"
            class="resume-item grid gap-8 py-6 border-b border-line last:border-b-0
                   md:grid-cols-[11rem_1fr]">
            <time class="font-mono text-[0.68rem] text-accent">{{ item.date }}</time>
            <div>
              <h2 class="font-display font-medium text-[1.8rem] my-1">{{ item.title }}</h2>
              <strong class="text-[0.8rem] text-acid">{{ item.place }}</strong>
              <p class="text-muted leading-relaxed mt-2">{{ item.body }}</p>
            </div>
          </article>
        </section>

        <section class="resume-section border-t border-line py-10 reveal" style="animation-delay:.26s">
          <p class="eyebrow">Selected projects</p>
          <article v-for="item in content.projects" :key="item.title"
            class="resume-item grid gap-8 py-6 border-b border-line last:border-b-0
                   md:grid-cols-[2rem_1fr] items-baseline">
            <span class="text-accent">↗</span>
            <div>
              <h2 class="font-display font-medium text-[1.8rem] my-1">{{ item.title }}</h2>
              <p class="text-muted leading-relaxed">{{ item.body }}</p>
            </div>
          </article>
        </section>

        <section class="columns grid gap-[5vw] border-t border-line pt-8 reveal md:grid-cols-2" style="animation-delay:.34s">
          <div>
            <p class="eyebrow">Toolkit</p>
            <p class="text-muted leading-relaxed">{{ content.toolkit }}</p>
          </div>
          <div>
            <p class="eyebrow">Research &amp; language</p>
            <p v-for="item in content.research" :key="item" class="text-muted leading-relaxed">{{ item }}</p>
          </div>
        </section>
      </article>
    </Transition>
  </main>
</template>

<style scoped>
.fade-enter-active, .fade-leave-active { transition: opacity .15s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>
