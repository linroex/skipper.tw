<template>
  <div>
    <div v-if="school" class="space-y-6">
      <!-- 學校資訊 -->
      <div class="bg-surface rounded-lg border border-line p-6">
        <div class="flex flex-wrap items-center gap-x-3 gap-y-2 mb-4">
          <h1 class="text-2xl font-bold tracking-tight text-ink">{{ school.name }}</h1>
          <span v-if="school.shortName && school.shortName !== school.name" class="whitespace-nowrap text-sm text-ink-soft bg-paper border border-line px-2 py-1 rounded">
            {{ school.shortName }}
          </span>
          <span v-if="organizerTypeLabel" class="whitespace-nowrap text-sm text-paper bg-primary px-2 py-1 rounded">
            {{ organizerTypeLabel }}
          </span>
        </div>
        <div v-if="school.totalCourses > 0 || school.totalActivities > 0" class="flex flex-wrap gap-3 mb-4">
          <span v-if="school.totalCourses > 0" class="bg-primary text-paper text-sm px-3 py-1 rounded-full">
            {{ school.totalCourses }} 課程
          </span>
          <span v-if="school.totalActivities > 0" class="bg-secondary text-paper text-sm px-3 py-1 rounded-full">
            {{ school.totalActivities }} 活動
          </span>
        </div>
        <p class="text-ink-soft mb-4">{{ school.description }}</p>
        <div v-if="school.links.length" class="mb-4 flex flex-wrap gap-x-4 gap-y-1">
          <a
            v-for="link in school.links"
            :key="link.key"
            :href="link.url"
            target="_blank"
            rel="noopener noreferrer"
            class="text-primary hover:underline"
          >
            {{ link.label }} →
          </a>
        </div>
        <div class="flex flex-wrap gap-2">
          <span
            v-for="cert in school.certs"
            :key="cert"
            class="text-xs bg-paper border border-line text-ink-soft px-2 py-1 rounded"
          >
            {{ cert }} 認證
          </span>
        </div>
        <div class="mt-4">
          <h3 class="text-sm font-semibold text-ink-soft mb-2">服務地區:</h3>
          <div class="flex flex-wrap gap-2">
            <span
              v-for="loc in school.locations"
              :key="loc"
              class="text-xs bg-paper border border-line text-primary px-2 py-1 rounded"
            >
              {{ loc }}
            </span>
          </div>
        </div>
      </div>

      <!-- 課程列表 -->
      <div v-if="school.courses.length > 0 || school.pastCourses.length > 0">
        <div class="mb-4">
          <div class="flex items-center justify-between mb-4">
            <h2 class="text-xl font-bold text-ink">相關課程</h2>
          </div>
          
          <!-- 年份：有歷史課程時，以「尚未結束」與各年度分頁，避免歷年課程混在一起 -->
          <div v-if="school.pastCourses.length > 0" class="overflow-x-auto whitespace-nowrap -mx-4 px-4 pb-3">
            <div class="flex gap-2 inline-flex">
              <button
                v-if="school.courses.length > 0"
                @click="selectedCourseView = 'upcoming'"
                :class="[
                  'px-3 py-1.5 rounded-lg text-sm font-medium transition-colors',
                  courseView === 'upcoming' ? 'bg-ink text-paper border border-transparent' : 'bg-surface border border-line text-ink-soft hover:border-ink-faint'
                ]"
              >
                尚未結束（{{ school.courses.length }}）
              </button>
              <button
                v-for="group in pastCourseYears"
                :key="group.year"
                @click="selectedCourseView = group.year"
                :class="[
                  'px-3 py-1.5 rounded-lg text-sm font-medium transition-colors',
                  courseView === group.year ? 'bg-ink text-paper border border-transparent' : 'bg-surface border border-line text-ink-soft hover:border-ink-faint'
                ]"
              >
                {{ group.year }} 年（{{ group.courses.length }}）
              </button>
            </div>
          </div>

          <!-- 課程篩選器 -->
          <div class="space-y-3">
            <!-- 第一列：認證類型篩選 -->
            <div class="overflow-x-auto whitespace-nowrap -mx-4 px-4 pb-2">
              <div class="flex gap-2 inline-flex">
                <button
                  @click="clearCertFilter"
                  :class="[
                    'px-4 py-2 rounded-lg text-sm font-medium transition-colors',
                    !selectedCert ? 'bg-primary text-paper border border-transparent' : 'bg-surface border border-line text-ink-soft hover:border-ink-faint'
                  ]"
                >
                  全部認證
                </button>
                <button
                  v-for="cert in schoolCerts"
                  :key="cert"
                  @click="selectedCert = cert"
                  :class="[
                    'px-4 py-2 rounded-lg text-sm font-medium transition-colors',
                    selectedCert === cert ? 'bg-primary text-paper border border-transparent' : 'bg-surface border border-line text-ink-soft hover:border-ink-faint'
                  ]"
                >
                  {{ cert }}
                </button>
              </div>
            </div>

            <!-- 第二列：課程編號篩選 -->
            <div v-if="selectedCert && currentCourseCodes.length > 0" class="overflow-x-auto whitespace-nowrap -mx-4 px-4 pb-2">
              <div class="flex gap-2 inline-flex">
                <button
                  @click="clearLevelFilter"
                  :class="[
                    'px-4 py-2 rounded-lg text-sm font-medium transition-colors',
                    !selectedLevel ? 'bg-accent text-paper border border-transparent' : 'bg-surface border border-line text-ink-soft hover:border-ink-faint'
                  ]"
                >
                  全部課程
                </button>
                <button
                  v-for="courseCode in currentCourseCodes"
                  :key="courseCode"
                  @click="selectedLevel = courseCode"
                  :class="[
                    'px-4 py-2 rounded-lg text-sm font-medium transition-colors',
                    selectedLevel === courseCode ? 'bg-accent text-paper border border-transparent' : 'bg-surface border border-line text-ink-soft hover:border-ink-faint'
                  ]"
                >
                  {{ courseCode }}
                </button>
              </div>
            </div>
          </div>
        </div>

        <ResponsiveTable
          :items="filteredCourses"
          :headers="[ '日期', '課程名稱', '認證', '地點', '價格', '聯絡' ]"
          :title-key="'title'"
          :header-extra="{
            render: (course) => formatCourseDate(course),
            tagRender: (course) => course.organization,
            tagClass: 'bg-secondary text-paper text-xs px-2 py-1 rounded'
          }"
          :columns="[
            { key: 'organization', label: '認證', render: (course) => course.organization || '-' },
            { key: 'location', label: '地點' },
            { key: 'price', label: '價格', render: (course) => formatCoursePrice(course) },
            { key: 'contact', label: '聯絡' }
          ]"
          empty-message="暫無相關課程"
        />
      </div>

      <!-- 活動列表 -->
      <div v-if="school.activities.length > 0 || school.pastActivities.length > 0">
        <div class="flex items-center justify-between gap-3 mb-2">
          <h2 class="text-xl font-bold text-ink">相關活動</h2>
        </div>
        <!-- 年份：與課程相同，歷史活動以年度分頁 -->
        <div v-if="school.pastActivities.length > 0" class="overflow-x-auto whitespace-nowrap -mx-4 px-4 pb-2">
          <div class="flex gap-2 inline-flex">
            <button
              v-if="school.activities.length > 0"
              @click="selectedActivityView = 'upcoming'"
              :class="[
                'px-3 py-1.5 rounded-lg text-sm font-medium transition-colors',
                activityView === 'upcoming' ? 'bg-ink text-paper border border-transparent' : 'bg-surface border border-line text-ink-soft hover:border-ink-faint'
              ]"
            >
              進行中（{{ school.activities.length }}）
            </button>
            <button
              v-for="group in pastActivityYears"
              :key="group.year"
              @click="selectedActivityView = group.year"
              :class="[
                'px-3 py-1.5 rounded-lg text-sm font-medium transition-colors',
                activityView === group.year ? 'bg-ink text-paper border border-transparent' : 'bg-surface border border-line text-ink-soft hover:border-ink-faint'
              ]"
            >
              {{ group.year }} 年（{{ group.activities.length }}）
            </button>
          </div>
        </div>
        <ul v-if="visibleActivities.length > 0" class="list-none m-0 p-0 max-w-2xl">
          <ActivityRow
            v-for="activity in visibleActivities"
            :key="activity.id"
            :activity="activity"
            :show-year="activityView !== 'upcoming'"
          />
        </ul>
        <p v-else class="py-6 text-sm text-ink-faint">目前沒有進行中的活動</p>
      </div>

      <!-- 練習方案 -->
      <div v-if="practiceOfUnit.length > 0">
        <h2 class="text-xl font-bold text-ink mb-2">練習方案</h2>
        <ul class="list-none m-0 p-0 max-w-2xl">
          <li v-for="item in practiceOfUnit" :key="item.id" class="border-b border-line">
            <router-link to="/practice" class="group flex items-baseline justify-between gap-3 py-3.5 px-0.5">
              <span class="min-w-0">
                <span class="block text-base max-sm:text-[15px] font-bold leading-snug group-hover:text-primary">{{ item.title }}</span>
                <span class="block text-[13px] text-ink-faint mt-0.5">{{ item.placeName }}</span>
              </span>
              <span v-if="item.price" class="flex-none text-right text-[13px] font-bold">{{ item.price }}</span>
            </router-link>
          </li>
        </ul>
      </div>

      <!-- 參加的比賽 -->
      <div v-if="raceParticipation.length > 0">
        <h2 class="text-xl font-bold text-ink mb-2">參加的比賽</h2>
        <ul class="list-none m-0 p-0 max-w-2xl">
          <li v-for="item in raceParticipation" :key="item.race.id" class="border-b border-line">
            <router-link :to="`/races/${item.race.id}`" class="group flex items-baseline justify-between gap-3 py-3.5 px-0.5">
              <span class="min-w-0 text-base max-sm:text-[15px] font-bold leading-snug group-hover:text-primary">{{ item.race.name }}</span>
              <span class="flex-none text-[13px] text-ink-faint tabular-nums">{{ item.text }}</span>
            </router-link>
          </li>
        </ul>
      </div>

      <!-- 沒有資料 -->
      <div v-if="school.courses.length === 0 && allSchoolCourses.length === 0 && school.activities.length === 0 && school.pastActivities.length === 0 && raceParticipation.length === 0 && practiceOfUnit.length === 0" class="text-center py-12 text-ink-faint">
        暫無相關課程或活動
      </div>

      <!-- 返回連結 -->
      <div class="mt-6">
        <router-link to="/schools" class="text-primary hover:underline">
          ← 返回學校列表
        </router-link>
      </div>

    </div>

    <div v-else class="text-center py-12 text-ink-faint">
      學校資料不存在
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useRoute } from 'vue-router'
import { useHead } from '@unhead/vue'
import { getActivities, getCourses, getSchools } from '../utils/data.js'
import { getLocationOrder, getRegionOrder } from '../utils/location.js'
import { formatItemDate, parseLocalDate } from '../utils/format.js'
import { getOrganizerTypeLabel, isUpcomingActivity, isPastActivity, getActivityStartDate, formatCoursePrice } from '../utils/activity.js'
import { getSchoolLinks } from '../utils/schoolLinks.js'
import { getRaces, getPracticePlaces, getPracticeOfferings } from '../utils/data.js'
import { formatPracticePrice } from '../utils/practice.js'
import { getRaceParticipation, formatEditionDate, editionYear } from '../utils/race.js'
import ResponsiveTable from '../components/ResponsiveTable.vue'
import ActivityRow from '../components/ActivityRow.vue'


const route = useRoute()
const courses = ref(getCourses())
const activities = ref(getActivities())
const schools = ref(getSchools())
const schoolDataMap = new Map(schools.value.map(schoolInfo => [schoolInfo.id, schoolInfo]))
const selectedCert = ref('')
const selectedLevel = ref('')

const parseDate = parseLocalDate

const schoolByUnit = computed(() => {
  const map = new Map()
  schools.value.forEach(school => map.set(school.name, school))
  return map
})

const getSchool = (unit) => schoolByUnit.value.get(unit)
const getSchoolName = (unit) => getSchool(unit)?.shortName || unit || '-'
const getSchoolRoute = (unit) => {
  const matchedSchool = getSchool(unit)
  return matchedSchool ? { name: 'School', params: { id: matchedSchool.id } } : { name: 'Schools' }
}

const schoolData = computed(() => {
  const schoolId = decodeURIComponent(route.params.id)
  const today = new Date()
  today.setHours(0, 0, 0, 0)
  
  // 根據學校 ID 找到學校資料
  const schoolInfo = schoolDataMap.get(schoolId)
  if (!schoolInfo) return null
  
  const schoolName = schoolInfo.name
  
  const unitCourses = courses.value.filter(c => c.unit === schoolName) // 只篩選該學校
  const isEnded = (c) => {
    const endDate = parseDate(c.endDate)
    endDate.setHours(0, 0, 0, 0)
    return endDate < today
  }

  // 已結束的課程另外放在 pastCourses，由「顯示過去課程」開關決定是否列出（新到舊）
  const pastCourses = unitCourses
    .filter(isEnded)
    .sort((a, b) => parseDate(b.startDate) - parseDate(a.startDate))

  // 尚未結束的課程，按地區→地點→日期排序
  const schoolCourses = unitCourses
    .filter(c => !isEnded(c))
    .sort((a, b) => {
      const regionDiff = getRegionOrder(a.region) - getRegionOrder(b.region)
      if (regionDiff !== 0) return regionDiff
      const locationDiff = getLocationOrder(a.location) - getLocationOrder(b.location)
      if (locationDiff !== 0) return locationDiff
      return parseDate(a.startDate) - parseDate(b.startDate)
    })
  
  // 該單位的所有活動；進行中的（含揪團區間內）按地區→地點→日期排序，
  // 已結束的另外放在 pastActivities，由「顯示過去活動」開關決定是否列出（新到舊）
  const unitActivities = activities.value.filter(a => a.unit === schoolName)
  const pastActivities = unitActivities
    .filter(isPastActivity)
    .sort((a, b) => (getActivityStartDate(b) ?? 0) - (getActivityStartDate(a) ?? 0))
  const schoolActivities = unitActivities
    .filter(isUpcomingActivity)
    .sort((a, b) => {
      const regionDiff = getRegionOrder(a.region) - getRegionOrder(b.region)
      if (regionDiff !== 0) return regionDiff
      const locationDiff = getLocationOrder(a.location) - getLocationOrder(b.location)
      if (locationDiff !== 0) return locationDiff
      return (getActivityStartDate(a) ?? 0) - (getActivityStartDate(b) ?? 0)
    })

  const certs = schoolInfo.certs || [...new Set(schoolCourses.map(c => c.organization).filter(Boolean))]
  const locations = schoolInfo.locations || [...new Set(schoolCourses.map(c => c.location).filter(Boolean))]

  return {
    id: schoolId,
    name: schoolName,
    shortName: schoolInfo.shortName,
    type: schoolInfo.type,
    courses: schoolCourses,
    pastCourses,
    activities: schoolActivities,
    pastActivities,
    totalCourses: schoolCourses.length,
    totalActivities: schoolActivities.length,
    certs: certs,
    locations: locations,
    links: getSchoolLinks(schoolInfo),
    description: schoolInfo.description || `${schoolName} - 提供多樣化的帆船課程與活動`
  }
})

const school = computed(() => schoolData.value)

// 這個單位提供的練習方案（來自 practice.json）
const practiceOfUnit = computed(() => {
  if (!school.value) return []
  const places = new Map(getPracticePlaces().map(p => [p.id, p]))
  return getPracticeOfferings()
    .filter(o => o.unit === school.value.name)
    .map(o => ({ id: o.id, title: o.title, placeName: places.get(o.placeId)?.name || '', price: formatPracticePrice(o) }))
})

// 這個單位參加過的比賽（來自 races.json 的各校報名資訊）
const raceParticipation = computed(() => {
  if (!school.value) return []
  return getRaceParticipation(getRaces(), school.value.name).map(({ race, editions }) => ({
    race,
    text: Object.entries(
      editions.reduce((acc, e) => {
        const y = editionYear(e)
        ;(acc[y] = acc[y] || []).push(formatEditionDate(e))
        return acc
      }, {})
    ).sort((a, b) => b[0] - a[0]).map(([y, dates]) => `${y} ${dates.join('、')}`).join('　')
  }))
})

// 活動列表以分頁呈現：「進行中」或某一年度的歷史活動（年度內依日期由早到晚）
const pastActivityYears = computed(() => {
  const byYear = new Map()
  ;(school.value?.pastActivities || []).forEach(activity => {
    const year = getActivityStartDate(activity)?.getFullYear()
    if (!year) return
    if (!byYear.has(year)) byYear.set(year, [])
    byYear.get(year).push(activity)
  })
  return [...byYear.entries()]
    .sort((a, b) => b[0] - a[0])
    .map(([year, items]) => ({ year, activities: [...items].sort((a, b) => getActivityStartDate(a) - getActivityStartDate(b)) }))
})

// null 表示尚未選過：有進行中的活動就看進行中，否則直接看最近一年
const selectedActivityView = ref(null)
const activityView = computed(() => {
  const view = selectedActivityView.value
  if (view === 'upcoming' && school.value?.activities.length) return 'upcoming'
  if (pastActivityYears.value.some(group => group.year === view)) return view
  return school.value?.activities.length ? 'upcoming' : (pastActivityYears.value[0]?.year ?? 'upcoming')
})

const visibleActivities = computed(() => {
  if (!school.value) return []
  if (activityView.value === 'upcoming') return school.value.activities
  return pastActivityYears.value.find(group => group.year === activityView.value)?.activities || []
})

useHead(computed(() => {
  const currentSchool = schoolData.value
  const title = currentSchool
    ? `${currentSchool.name} 帆船課程與活動`
    : '帆船學校資料'
  const description = currentSchool
    ? `${currentSchool.name} 提供${currentSchool.certs.length ? ` ${currentSchool.certs.join('、')} 等` : ''}帆船課程與活動，服務地區包含 ${currentSchool.locations.join('、')}。`
    : '查看台灣帆船學校的課程、活動、認證與服務地區資訊。'

  return {
    title,
    meta: [
      { name: 'description', content: description }
    ]
  }
}))

// 學校的認證列表
const schoolCerts = computed(() => {
  return school.value?.certs || []
})

// 提取課程編號的函式
const getCourseCode = (title) => {
  if (!title) return ''
  const match = title.match(/ASA \d{3}|ASA\s*\d{3}|IYT \d{3}|IYT\s*\d{3}|ASA \d{2}|ASA\s*\d{2}/i)
  return match ? match[0].toUpperCase() : ''
}

const selectedSchoolName = computed(() => school.value?.name || '')

const sortCoursesByDateAndLocation = (items) => {
  return [...items].sort((a, b) => {
    const dateDiff = parseDate(a.startDate) - parseDate(b.startDate)
    if (dateDiff !== 0) return dateDiff
    return getLocationOrder(a.location) - getLocationOrder(b.location)
  })
}

const allSchoolCourses = computed(() => {
  if (!selectedSchoolName.value) return []
  return sortCoursesByDateAndLocation(courses.value.filter(course => course.unit === selectedSchoolName.value))
})

const applyCourseFilters = (items) => {
  let filtered = [...items]

  if (selectedCert.value) {
    filtered = filtered.filter(course => course.organization === selectedCert.value)
  }

  if (selectedLevel.value) {
    filtered = filtered.filter(course => getCourseCode(course.title) === selectedLevel.value)
  }

  return filtered
}

// 為每個認證組織提取課程編號
const getCourseCodesForCert = (cert) => {
  if (!school.value) return []
  
  const certCourses = allSchoolCourses.value.filter(course => {
    return course.organization === cert
  })
  
  const codeSet = new Set()
  certCourses.forEach(course => {
    const courseCode = getCourseCode(course.title)
    if (courseCode) {
      codeSet.add(courseCode)
    }
  })
  
  return Array.from(codeSet).sort()
}

// 根據當前選擇的認證，顯示實際有開過的課程編號
const currentCourseCodes = computed(() => {
  if (!selectedCert.value || !school.value) return []
  
  return getCourseCodesForCert(selectedCert.value)
})

// 課程列表以分頁呈現：「尚未結束」或某一年度的歷史課程（年度內依日期由早到晚）
const pastCourseYears = computed(() => {
  const byYear = new Map()
  ;(school.value?.pastCourses || []).forEach(course => {
    const year = parseDate(course.startDate).getFullYear()
    if (!byYear.has(year)) byYear.set(year, [])
    byYear.get(year).push(course)
  })
  return [...byYear.entries()]
    .sort((a, b) => b[0] - a[0])
    .map(([year, items]) => ({ year, courses: [...items].sort((a, b) => parseDate(a.startDate) - parseDate(b.startDate)) }))
})

// null 表示尚未選過：有進行中的課程就看進行中，否則直接看最近一年
const selectedCourseView = ref(null)
const courseView = computed(() => {
  const view = selectedCourseView.value
  if (view === 'upcoming' && school.value?.courses.length) return 'upcoming'
  if (pastCourseYears.value.some(group => group.year === view)) return view
  return school.value?.courses.length ? 'upcoming' : (pastCourseYears.value[0]?.year ?? 'upcoming')
})

// 歷史課程與跨年度課程的日期前面加上年份
const formatCourseDate = (course) => {
  const year = parseDate(course.startDate).getFullYear()
  const text = formatItemDate(course)
  return courseView.value !== 'upcoming' || year !== new Date().getFullYear() ? `${year} ${text}` : text
}

const filteredCourses = computed(() => {
  if (!school.value) return []
  const visible = courseView.value === 'upcoming'
    ? school.value.courses
    : pastCourseYears.value.find(group => group.year === courseView.value)?.courses || []
  return applyCourseFilters(visible)
})

const organizerTypeLabel = computed(() => getOrganizerTypeLabel(school.value?.type))

// 清除篩選的輔助函式
const clearCertFilter = () => { selectedCert.value = ''; selectedLevel.value = '' }
const clearLevelFilter = () => { selectedLevel.value = '' }
</script>
