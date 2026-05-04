<script setup>
import { ref } from 'vue'
import UserTable from './UserTable.vue'
import PlaceholderPage from './PlaceholderPage.vue'

const activePage = ref('users')

const pages = {
  overview: 'Übersicht',
  media: 'Media-Planung',
  pr: 'PR-Planung',
  users: 'Nutzer & Rechte',
  settings: 'Einstellungen',
  billing: 'Abrechnung'
}

function setPage(page) {
  console.log('Navigation geklickt:', page)
  activePage.value = page
}

</script>

<template>
  <div class="app-shell">
    <aside class="sidebar">
      <div class="sidebar-logo">centria</div>

      <div class="sidebar-section">
        <div class="sidebar-label">Dashboard</div>
        <button class="sidebar-link" :class="{ active: activePage === 'overview' }" @click="setPage('overview')">
          Übersicht
        </button>
      </div>

      <div class="sidebar-section">
        <div class="sidebar-label">Apps</div>
        <button class="sidebar-link" :class="{ active: activePage === 'media' }" @click="setPage('media')">
          Media-Planung
        </button>
        <button class="sidebar-link" :class="{ active: activePage === 'pr' }" @click="setPage('pr')">
          PR-Planung
        </button>
      </div>

      <div class="sidebar-section">
        <div class="sidebar-label">Administration</div>
        <button class="sidebar-link" :class="{ active: activePage === 'users' }" @click="setPage('users')">
          Nutzer & Rechte
        </button>
        <button class="sidebar-link" :class="{ active: activePage === 'settings' }" @click="setPage('settings')">
          Einstellungen
        </button>
        <button class="sidebar-link" :class="{ active: activePage === 'billing' }" @click="setPage('billing')">
          Abrechnung
        </button>
      </div>
    </aside>

    <main class="main-area">
      <header class="topbar">
        <div></div>
        <div class="topbar-account">Musterkunde GmbH · Superadmin</div>
      </header>

      <UserTable v-if="activePage === 'users'" />

      <PlaceholderPage
        v-else-if="activePage === 'media'"
        title="Media-Planung"
        subtitle="Plane Kampagnen, Medien, Publisher, Budgets und Buchungen."
        :cards="[
          { title: 'Kampagnen', text: 'Erstelle und verwalte Media-Kampagnen.' },
          { title: 'Publisher & Medien', text: 'Organisiere Medien, Preise und Ansprechpartner.' },
          { title: 'Buchungen', text: 'Plane Schaltungen, Budgets und Zeiträume.' }
        ]"
      />

      <PlaceholderPage
        v-else-if="activePage === 'pr'"
        title="PR-Planung"
        subtitle="Verwalte Pressemeldungen, Presseverteiler und PR-Aktivitäten."
        :cards="[
          { title: 'Pressemeldungen', text: 'Erstelle und plane Presseinformationen.' },
          { title: 'Presseverteiler', text: 'Organisiere Kontakte und Zielgruppen.' },
          { title: 'Versand & Follow-up', text: 'Bereite Aussendungen und Nachfassaktionen vor.' }
        ]"
      />

      <PlaceholderPage
        v-else
        :title="pages[activePage]"
        subtitle="Dieser Bereich ist als Platzhalter für den Prototyp vorbereitet."
        :cards="[
          { title: 'In Vorbereitung', text: 'Hier entsteht später die jeweilige Funktion.' }
        ]"
      />
    </main>
  </div>
</template>