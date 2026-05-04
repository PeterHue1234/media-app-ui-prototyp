<script setup>
import { ref, computed } from 'vue'

const search = ref('')
const roleFilter = ref('Alle Rollen')
const statusFilter = ref('Alle Status')

const showInviteModal = ref(false)
const inviteName = ref('')
const inviteEmail = ref('')
const inviteRole = ref('Administrator')
const inviteStatus = ref('Eingeladen')

const users = ref([
  { name: 'Max Müller', email: 'max@firma.de', role: 'Administrator', status: 'Aktiv', lastLogin: 'Heute' },
  { name: 'Anna Schmidt', email: 'anna@firma.de', role: 'Media Manager', status: 'Aktiv', lastLogin: 'Gestern' },
  { name: 'Peter Weber', email: 'peter@firma.de', role: 'PR Manager', status: 'Eingeladen', lastLogin: 'Noch nie' }
])

const roles = ['Alle Rollen', 'Administrator', 'Media Manager', 'PR Manager']
const statuses = ['Alle Status', 'Aktiv', 'Eingeladen', 'Deaktiviert']

const filteredUsers = computed(() => {
  return users.value.filter(user => {
    const matchesSearch =
      user.name.toLowerCase().includes(search.value.toLowerCase()) ||
      user.email.toLowerCase().includes(search.value.toLowerCase())

    const matchesRole = roleFilter.value === 'Alle Rollen' || user.role === roleFilter.value
    const matchesStatus = statusFilter.value === 'Alle Status' || user.status === statusFilter.value

    return matchesSearch && matchesRole && matchesStatus
  })
})

const statusStyle = (status) => {
  if (status === 'Aktiv') return 'background:#dcfce7;color:#166534;'
  if (status === 'Eingeladen') return 'background:#fef3c7;color:#92400e;'
  return 'background:#e5e7eb;color:#374151;'
}

function openInviteModal() {
  inviteName.value = ''
  inviteEmail.value = ''
  inviteRole.value = 'Administrator'
  inviteStatus.value = 'Eingeladen'
  showInviteModal.value = true
}

function closeInviteModal() {
  showInviteModal.value = false
}

function inviteUser() {
  users.value.push({
    name: inviteName.value,
    email: inviteEmail.value,
    role: inviteRole.value,
    status: inviteStatus.value,
    lastLogin: 'Noch nie'
  })
  closeInviteModal()
}
</script>

<template>
  <div>
    <div>

      <!-- Header -->
      <div class="page-header">
        <h1 class="page-title">Nutzer & Rechte</h1>
        <p class="page-subtitle">
          Verwalte Nutzer, Rollen und Zugriffe für dieses Kundenkonto.
        </p>
      </div>

      <!-- Card -->
      <div class="card">

        <!-- Controls -->
        <div style="display:flex; justify-content:space-between; margin-bottom:20px; flex-wrap:wrap; gap:10px;">
          
          <div style="display:flex; gap:10px; flex-wrap:wrap;">
            <input v-model="search" class="input" placeholder="Nutzer suchen..." />

            <select v-model="roleFilter" class="select">
              <option v-for="role in roles" :key="role">{{ role }}</option>
            </select>

            <select v-model="statusFilter" class="select">
              <option v-for="status in statuses" :key="status">{{ status }}</option>
            </select>
          </div>

          <button @click="openInviteModal" class="button-primary">
            + Nutzer einladen
          </button>

        </div>

        <!-- Table -->
        <table class="table">
          <colgroup>
            <col style="width: 20%">
            <col style="width: 25%">
            <col style="width: 20%">
            <col style="width: 15%">
            <col style="width: 20%">
          </colgroup>

          <thead>
            <tr>
              <th>Name</th>
              <th>E-Mail</th>
              <th>Rolle</th>
              <th>Status</th>
              <th>Letzter Login</th>
            </tr>
          </thead>

          <tbody>
            <tr v-for="user in filteredUsers" :key="user.email">
              <td>{{ user.name }}</td>
              <td style="color:#475569;">{{ user.email }}</td>

              <td>
                <span class="badge badge-role">
                  {{ user.role }}
                </span>
              </td>

              <td>
                <span
                  class="badge"
                  :style="statusStyle(user.status)"
                >
                  {{ user.status }}
                </span>
              </td>

              <td style="color:#475569;">
                {{ user.lastLogin }}
              </td>
            </tr>
          </tbody>
        </table>

        <p style="margin-top:16px; color:#64748b;">
          {{ filteredUsers.length }} Nutzer angezeigt
        </p>

      </div>
    </div>

    <!-- Modal -->
    <div
      v-if="showInviteModal"
      @click.self="closeInviteModal"
      style="position:fixed; inset:0; background:rgba(0,0,0,0.3); display:flex; align-items:center; justify-content:center;"
    >
      <div class="card" style="width:400px;">
        <h2 style="margin-bottom:16px;">Nutzer einladen</h2>

        <form @submit.prevent="inviteUser">
          <div style="margin-bottom:12px;">
            <input v-model="inviteName" class="input" placeholder="Name" required />
          </div>

          <div style="margin-bottom:12px;">
            <input v-model="inviteEmail" class="input" placeholder="E-Mail" required />
          </div>

          <div style="margin-bottom:12px;">
            <select v-model="inviteRole" class="select">
              <option v-for="role in roles.slice(1)" :key="role">{{ role }}</option>
            </select>
          </div>

          <div style="margin-bottom:16px;">
            <select v-model="inviteStatus" class="select">
              <option value="Aktiv">Aktiv</option>
              <option value="Eingeladen">Eingeladen</option>
            </select>
          </div>

          <div style="display:flex; justify-content:flex-end; gap:10px;">
            <button type="button" class="button-secondary" @click="closeInviteModal">
              Abbrechen
            </button>

            <button type="submit" class="button-primary">
              Einladen
            </button>
          </div>
        </form>
      </div>
    </div>

  </div>
</template>