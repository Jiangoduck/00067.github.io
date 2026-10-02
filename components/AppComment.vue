<template>
  <div class="comment-wrap">
    <h3 class="comment-title">
      <span class="fa fa-comment"></span> 评论
    </h3>
    <div ref="giscusEl" class="giscus"></div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const giscusEl = ref(null)

function isDark() {
  try {
    const saved = localStorage.getItem('dark-mode')
    if (saved !== null) return saved === '1'
  } catch {}
  return window.matchMedia('(prefers-color-scheme: dark)').matches
}

function themeUrl() {
  const base = location.protocol === 'https:' ? location.origin : 'https://jiang00067.top'
  return base + (isDark() ? '/giscus-blue-dark.css' : '/giscus-blue.css')
}

function postTheme() {
  const iframe = document.querySelector('iframe.giscus-frame')
  if (!iframe || !iframe.contentWindow) return false
  iframe.contentWindow.postMessage(
    { giscus: { setConfig: { theme: themeUrl() } } },
    'https://giscus.app'
  )
  return true
}

let media
let onMedia
let retryTimer

function onSiteThemeChange() {
  postTheme()
}

onMounted(() => {
  if (!giscusEl.value) return

  const script = document.createElement('script')
  script.src = 'https://giscus.app/client.js'
  script.setAttribute('data-repo', 'Jiangoduck/00067.github.io')
  script.setAttribute('data-repo-id', 'R_kgDOS2Nr4g')
  script.setAttribute('data-category', 'General')
  script.setAttribute('data-category-id', 'DIC_kwDOS2Nr4s4DB523')
  script.setAttribute('data-mapping', 'pathname')
  script.setAttribute('data-strict', '0')
  script.setAttribute('data-reactions-enabled', '1')
  script.setAttribute('data-emit-metadata', '0')
  script.setAttribute('data-input-position', 'bottom')
  script.setAttribute('data-theme', themeUrl())
  script.setAttribute('data-lang', 'zh-CN')
  script.setAttribute('data-loading', 'lazy')
  script.async = true
  script.crossOrigin = 'anonymous'

  giscusEl.value.appendChild(script)

  window.addEventListener('site-theme-change', onSiteThemeChange)

  media = window.matchMedia('(prefers-color-scheme: dark)')
  onMedia = () => {
    if (localStorage.getItem('dark-mode') === null) postTheme()
  }
  media.addEventListener('change', onMedia)

  let tries = 0
  retryTimer = setInterval(() => {
    if (postTheme() || ++tries > 40) clearInterval(retryTimer)
  }, 500)
})

onBeforeUnmount(() => {
  window.removeEventListener('site-theme-change', onSiteThemeChange)
  if (media && onMedia) media.removeEventListener('change', onMedia)
  if (retryTimer) clearInterval(retryTimer)
})
</script>

<style>
.comment-wrap {
  margin-top: 3em;
  padding-top: 2em;
  border-top: 1px solid #ddd;
}
.comment-title {
  font-size: 1.1em;
  color: #555;
  margin-bottom: 1em;
  font-weight: normal;
}
.comment-title .fa {
  margin-right: 0.3em;
}
.giscus {
  min-height: 300px;
}
</style>
