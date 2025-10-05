<script setup lang="ts">
import { onMounted } from 'vue'
import ProgressWell from '../components/ProgressWell.vue'
import DonationForm from '../components/DonationForm.vue'
import { ApiClient } from '../services/api/apiClient'
import { NocoDBService } from '../services/nocodb/nocodbService'
import { useDonations } from '../composables/useDonations'

// NocoDB API-Client und Service initialisieren
const apiClient = new ApiClient({
  baseURL: import.meta.env.VITE_NOCODB_API_URL,
  apiKey: import.meta.env.VITE_NOCODB_API_KEY,
})

const nocodbService = new NocoDBService(apiClient)

// Donations Composable verwenden
const { 
  stats, 
  loading, 
  error, 
  message, 
  formatEUR, 
  loadStats, 
  addDonation, 
  initialize 
} = useDonations(nocodbService)

// Datum formatieren
const formatDate = (dateString: string): string => {
  return new Date(dateString).toLocaleString('de-DE', {
    day: '2-digit',
    month: '2-digit',
    year: 'numeric',
    hour: '2-digit',
    minute: '2-digit',
  })
}

// Spende verarbeiten
const handleDonate = async (amount: number, paymentMethod: 'bar' | 'paypal') => {
  try {
    console.log('Verarbeite Spende von:', amount, 'Zahlungsmethode:', paymentMethod)
    console.log('Stats-Objekt:', stats.value)
    console.log('Aktuelles Projekt:', stats.value?.projectName)
    // Projektnamen und Zahlungsmethode an die Spende übergeben
    await addDonation(amount, stats.value?.projectName, paymentMethod)
    // loadStats wird automatisch in addDonation aufgerufen
  } catch (err) {
    console.error('Fehler beim Hinzufügen der Spende:', err)
  }
}

onMounted(() => {
  // Initialisierung mit 15 Sekunden Aktualisierungsintervall
  initialize(15000)
})
</script>

<template>
  <div class="home">
    <div v-if="loading && !stats" class="loading">
      <p>Daten werden geladen...</p>
    </div>

    <div v-else-if="error && !stats" class="error-message">
      <p>{{ error }}</p>
      <button @click="loadStats" class="retry-button">Erneut versuchen</button>
    </div>

    <template v-else-if="stats">
      <ProgressWell
        :progress="stats.progress"
        :total="stats.total_eur"
        :goal="stats.goal_eur"
        :title="stats.projectName || 'Wasserbrunnen Afrika'"
      />

      <DonationForm
        :loading="loading"
        :message="message"
        :error="error"
        :formatEUR="formatEUR"
        @donate="handleDonate"
        @modalClosed="loadStats"
      />
    </template>
    
    <div class="footer-info">
      <p v-if="stats?.last_donation" class="last-donation">
        Letzte Spende: {{ formatEUR(stats.last_donation.amount_eur) }} ({{
          formatDate(stats.last_donation.timestamp)
        }})
      </p>
    </div>
  </div>
</template>

<style scoped>
.home {
  display: flex;
  flex-direction: column;
  gap: 2rem;
  margin-bottom: 2rem;
  min-height: 400px;
}

.loading,
.error-message {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  background-color: #f9f9f9;
  border-radius: 0.75rem;
  text-align: center;
  min-height: 200px;
}

.error-message {
  color: #c62828;
  background-color: #ffebee;
}

.retry-button {
  margin-top: 1rem;
  padding: 0.5rem 1rem;
  background-color: var(--primary-color);
  color: white;
  border: none;
  border-radius: 0.5rem;
  cursor: pointer;
}

.footer-info {
  margin-top: 1rem;
  text-align: center;
}

.last-donation {
  margin-bottom: 0.5rem;
  font-style: italic;
  color: var(--light-text);
}
</style>
