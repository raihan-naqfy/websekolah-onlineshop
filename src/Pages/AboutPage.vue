```vue
<template>
    <main class="container">
        <section class="about">
            <span class="badge">ABOUT US</span>
            <h1>Tentang Kami</h1>
            <p>
                Selamat datang di Lah Online Shop!
                Kami berkomitmen memberikan pengalaman
                belanja terbaik dengan produk berkualitas
                dan pelayanan terpercaya.
            </p>
        </section>

        <section class="team-section">
            <h2>Tim Kami</h2>
            <p class="subtitle">Kenali orang-orang di balik website kami.</p>

            <div class="team">
                <TeamCard
                    v-for="member in teamMembers"
                    :key="member.id"
                    :id="member.id"
                    :name="member.name"
                    :role="member.role"
                    :image="member.image"
                />
            </div>
        </section>
    </main>
</template>

<script setup>
import TeamCard from '../components/TeamCard.vue';

const teamMembers = [
    {
        id: 1,
        name: 'Johan',
        role: 'Developer',
        image: 'https://avatars.githubusercontent.com/u/12345678?v=4'
    },
    {
        id: 2,
        name: 'Jane Tricker',
        role: 'Back-end Developer',
        image: 'https://avatars.githubusercontent.com/u/87654321?v=4'
    },
    {
        id: 3,
        name: 'John Smith',
        role: 'UI/UX Designer',
        image: 'https://avatars.githubusercontent.com/u/56789012?v=4'
    }
];
</script>

<style scoped>
.container {
    padding: 40px 30px;
}

.about {
    text-align: center;
    padding: 45px 20px;
    background: linear-gradient(to right, #5c5cf0, #9292ff);
    color: white;
    border-radius: 16px;
}

.badge {
    background: white;
    color: #5c5cf0;
    padding: 7px 16px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: bold;
}

.about h1 {
    font-size: 32px;
    margin: 20px 0 12px;
}

.about p {
    max-width: 600px;
    margin: auto;
    line-height: 1.7;
}

.team-section {
    text-align: center;
    padding: 45px 0;
}

.team-section h2 {
    font-size: 27px;
    color: #4444cc;
}

.subtitle {
    color: #777;
    margin: 10px 0 30px;
}

.team {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 25px;
    align-items: stretch;
}

@media (max-width: 768px) {
    .team {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 480px) {
    .team {
        grid-template-columns: 1fr;
    }
}
</style>
```