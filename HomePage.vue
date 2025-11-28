<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>Crypto Data</ion-title> 
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" class="ion-padding">
      
      <div class="refresh-container">
        <ion-button expand="block" color="primary" class="btn-refresh" @click="fetchData">
          Refresh
        </ion-button>
      </div>

      <div v-if="loading" class="loading-container">
        <ion-spinner name="crescent"></ion-spinner>
      </div>

      <ion-list v-else class="custom-list">
        <ion-item v-for="coin in coins" :key="coin.id" lines="none" class="coin-item">
          <ion-grid>
            <ion-row>
              <ion-col size="2" class="col-center">
                <div class="label-small">Rank</div>
                <div class="value-large">{{ coin.rank }}</div>
              </ion-col>

              <ion-col size="5">
                <div class="label-small">{{ coin.name }}</div>
                <div class="value-large">{{ coin.symbol }}</div>
              </ion-col>

              <ion-col size="5" class="col-left">
                <div class="label-small">USD</div>
                <div class="value-large">{{ coin.price_usd }}</div>
              </ion-col>
            </ion-row>
          </ion-grid>
        </ion-item>
      </ion-list>

    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { 
  IonContent, IonHeader, IonPage, IonTitle, IonToolbar, 
  IonList, IonItem, IonButton, IonGrid, IonRow, IonCol, IonSpinner 
} from '@ionic/vue';
import { ref, onMounted } from 'vue';

// Definisi Interface Data
interface Coin {
  id: string;
  symbol: string;
  name: string;
  rank: number;
  price_usd: string;
}

const coins = ref<Coin[]>([]);
const loading = ref<boolean>(false);

const fetchData = async () => {
  loading.value = true;
  try {
    const response = await fetch('https://api.coinlore.net/api/tickers/');
    const json = await response.json();
    if (json && json.data) {
      coins.value = json.data.slice(0,7);
    }
  } catch (error) {
    console.error(error);
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  fetchData();
});
</script>

<style scoped>
/* 1. Styling Tombol Refresh */
.refresh-container {
  margin-bottom: 0px; /* Merapatkan jarak ke list */
  padding: 10px 0;
  background-color: #fff; /* Pastikan background container putih */
}

.btn-refresh {
  --border-radius: 8px; /* Sedikit rounded seperti di gambar [cite: 10] */
  margin: 0 20px;
}

/* 2. Styling List & Item (Kunci Pewarnaan) */
.custom-list {
  padding-top: 0;
  background: transparent;
}

.coin-item {
  /* Mengubah warna background item menjadi Krem/Kekuningan seperti di gambar  */
  --background: #FFF8E1; /* Warna 'Cornsilk' atau kuning sangat muda */
  
  /* Membuat border bawah berwarna oranye/emas */
  border-bottom: 1px solid #E6C15C; 
  
  --padding-start: 0;
  --inner-padding-end: 0;
  margin-bottom: 0; /* Item saling menempel */
}

/* Hapus garis bawaan Ionic agar border custom kita yang tampil */
.coin-item::part(native) {
  border-bottom: none;
}

/* 3. Tipografi */
.label-small {
  font-size: 10px;
  color: #5D4037; /* Coklat tua untuk teks label (Rank, Bitcoin, USD) */
  margin-bottom: 2px;
  font-weight: 500;
}

.value-large {
  font-size: 18px;
  font-weight: 600;
  color: #000000; /* Hitam pekat untuk nilai */
}

.col-center {
  text-align: center;
}

.col-left {
  text-align: left;
}

/* Grid adjustment */
ion-grid {
  padding: 8px 0;
  width: 100%;
}
</style>