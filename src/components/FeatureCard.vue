```vue
<template>
    <div class="card">
        <div class="icon-box">
            <span>{{ icon }}</span>
        </div>

        <h3>{{ title }}</h3>
        <p>{{ description }}</p>
    </div>
</template>

<script setup>
defineProps({
    icon: String,
    title: String,
    description: String
});
</script>

<style scoped>
.card {
    background: white;
    padding: 30px 20px;
    border-radius: 15px;
    text-align: center;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-7px);
    box-shadow: 0 8px 22px rgba(0, 0, 0, 0.13);
}

.icon-box {
    width: 65px;
    height: 65px;
    background: #eeeeff;
    border-radius: 14px;
    display: flex;
    justify-content: center;
    align-items: center;
    margin: 0 auto 18px;
}

.icon-box span {
    font-size: 30px;
}

.card h3 {
    color: #4444cc;
    margin-bottom: 10px;
}

.card p {
    color: #777;
    line-height: 1.6;
}
</style>
```