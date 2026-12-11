```vue
<script setup>
import ProductCard from '../components/ProductCard.vue';

const daftarProduk = [
    {
        id: 1,
        nama: 'Pulpen',
        harga: 110000,
        gambar: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRbsqKBb-Pf1D6ondW1-D6qIBPvpC9pWqErbG1YibUi6g&s=10'
    },
    {
        id: 2,
        nama: 'Baju',
        harga: 210000,
        gambar: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRbsqKBb-Pf1D6ondW1-D6qIBPvpC9pWqErbG1YibUi6g&s=10'
    },
    {
        id: 3,
        nama: 'Jaket',
        harga: 300000,
        gambar: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRbsqKBb-Pf1D6ondW1-D6qIBPvpC9pWqErbG1YibUi6g&s=10'
    },
];
</script>

<template>
    <main class="container">
        <section class="produk">
            <h1>Produk Kami</h1>
            <p>Temukan produk pilihan terbaik kami.</p>
        </section>

        <div class="product-grid">
            <ProductCard
                v-for="produk in daftarProduk"
                :key="produk.id"
                :nama="produk.nama"
                :harga="produk.harga"
                :gambar="produk.gambar"
            />
        </div>
    </main>
</template>

<style scoped>
.container {
    padding: 30px;
}

.produk {
    text-align: center;
    margin-bottom: 30px;
}

.produk h1 {
    font-size: 28px;
    font-weight: bold;
    color: #4444cc;
}

.produk p {
    color: #777;
    margin-top: 8px;
}

.product-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 25px;
    align-items: start;
}

@media (max-width: 768px) {
    .product-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

@media (max-width: 480px) {
    .product-grid {
        grid-template-columns: 1fr;
    }
}
</style>
```