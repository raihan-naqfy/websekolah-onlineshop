```vue
<template>
    <div class="card">
        <img :src="gambar" :alt="nama">

        <div class="card-content">
            <h3>{{ nama }}</h3>
            <p>Rp {{ harga.toLocaleString('id-ID') }}</p>
            <button>Beli Sekarang</button>
        </div>
    </div>
</template>

<script setup>
defineProps({
    nama: String,
    harga: Number,
    gambar: String
});
</script>

<style scoped>
.card {
    background: white;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-5px);
}

.card img {
    width: 100%;
    height: 180px;
    object-fit: contain;
    background: #f5f5f5;
    display: block;
}

.card-content {
    padding: 15px;
}

.card h3 {
    font-size: 18px;
    margin-bottom: 8px;
}

.card p {
    color: #5555cc;
    font-weight: bold;
    margin-bottom: 12px;
}

button {
    width: 100%;
    padding: 10px;
    border: none;
    border-radius: 7px;
    background: #5c5cf0;
    color: white;
    cursor: pointer;
}
</style>
```