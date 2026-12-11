```vue
<template>
    <main class="container">
        <section class="hero">
            <div class="hero-content">
                <span class="badge">WELCOME TO OUR SHOP</span>
                <h1>Selamat Datang di Lah Online Shop!</h1>
                <p>Belanja gampang, pilihan banyak, harga bersahabat.</p>

                <RouterLink to="/Product">
                    <button>Lihat Produk →</button>
                </RouterLink>
            </div>

            <div class="hero-video">
                <video controls width="480" muted loop>
                    <source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4" />
                    Browser kamu tidak mendukung pemutaran video ini.
                </video>
            </div>
        </section>

        <section class="feature-section">
            <h2>Kenapa Belanja di Sini?</h2>
            <p class="subtitle">Nikmati kemudahan berbelanja bersama kami.</p>

            <div class="features">
                <FeatureCard
                    v-for="feature in features"
                    :key="feature.title"
                    :icon="feature.icon"
                    :title="feature.title"
                    :description="feature.description"
                />
            </div>
        </section>
    </main>
</template>

<script setup>
import FeatureCard from '../components/FeatureCard.vue';

const features = [
    {
        icon: '🛒',
        title: 'Belanja Mudah',
        description: 'Temukan berbagai produk dengan cepat dan mudah.'
    },
    {
        icon: '🚚',
        title: 'Pengiriman Cepat',
        description: 'Pesanan dikirim dengan aman sampai ke tujuan.'
    },
    {
        icon: '💳',
        title: 'Pembayaran Aman',
        description: 'Nikmati proses pembayaran yang praktis dan terpercaya.'
    }
];
</script>

<style scoped>
.container {
    padding: 30px;
}

.hero {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 35px;
    padding: 45px;
    background: linear-gradient(to right, #5c5cf0, #9292ff);
    color: white;
    border-radius: 18px;
}

.hero-content {
    flex: 1;
}

.badge {
    background: white;
    color: #5c5cf0;
    padding: 8px 15px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: bold;
}

.hero h1 {
    font-size: 34px;
    margin: 25px 0 15px;
}

.hero p {
    font-size: 17px;
    margin-bottom: 25px;
}

.hero-video {
    flex: 1;
}

video {
    width: 100%;
    border-radius: 15px;
    display: block;
}

button {
    background: white;
    color: #5c5cf0;
    padding: 13px 25px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: bold;
}

button:hover {
    background: #eeeeff;
}

.feature-section {
    text-align: center;
    padding: 45px 10px;
}

.feature-section h2 {
    color: #333;
    font-size: 27px;
}

.subtitle {
    color: #777;
    margin-bottom: 30px;
}

.features {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
}

@media (max-width: 768px) {
    .hero {
        flex-direction: column;
        padding: 25px;
    }

    .hero h1 {
        font-size: 27px;
    }

    .features {
        grid-template-columns: 1fr;
    }
}
</style>
```