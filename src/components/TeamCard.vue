```vue
<template>
    <div class="card">
        <div class="image-box">
            <img :src="image" :alt="name">
        </div>

        <div class="content">
            <h3>{{ name }}</h3>
            <p>{{ role }}</p>
            <span>Team Member</span>
        </div>
    </div>
</template>

<script setup>
defineProps({
    id: Number,
    name: String,
    role: String,
    image: String
});
</script>

<style scoped>
.card {
    background: white;
    padding: 25px 20px;
    border-radius: 15px;
    text-align: center;
    box-shadow: 0 4px 15px rgba(0,0,0,0.08);
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-7px);
    box-shadow: 0 8px 20px rgba(0,0,0,0.13);
}

.image-box {
    width: 110px;
    height: 110px;
    margin: 0 auto 18px;
    border-radius: 50%;
    overflow: hidden;
    border: 4px solid #eeeeff;
}

.image-box img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.content h3 {
    font-size: 19px;
    color: #333;
    margin-bottom: 7px;
}

.content p {
    color: #5555cc;
    font-weight: bold;
    margin-bottom: 12px;
}

.content span {
    background: #eeeeff;
    color: #5555cc;
    padding: 6px 14px;
    border-radius: 20px;
    font-size: 12px;
}
</style>
```