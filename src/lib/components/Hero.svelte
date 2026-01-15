<script lang="ts">
  import { onMount } from "svelte";
  import { fade, fly } from "svelte/transition";

  let mounted = false;

  const phone = "6281234567890";
  const message = encodeURIComponent(
    "Halo, saya tertarik dengan Perumahan Sari Rasa. Boleh info lebih lanjut?"
  );
  const waLink = `https://wa.me/${phone}?text=${message}`;

  const stats = [
    { value: "120+", label: "Unit Tersedia" },
    { value: "3", label: "Tipe Rumah" },
    { value: "1.2M", label: "Mulai Dari" },
    { value: "24/7", label: "Keamanan" },
  ];

  onMount(() => {
    mounted = true;
  });
</script>

<section class="hero">
  <div class="hero-bg">
    <div class="hero-overlay"></div>
    <div class="hero-pattern"></div>
  </div>

  <div class="container hero-content">
    {#if mounted}
      <div class="hero-badge" in:fly={{ y: -20, duration: 600, delay: 200 }}>
        <span class="badge badge-accent">🏡 Segera Launching 2026</span>
      </div>

      <h1 class="hero-title" in:fly={{ y: 30, duration: 600, delay: 400 }}>
        Hunian Impian<br />
        <span class="gradient-text">Keluarga Anda</span>
      </h1>

      <p class="hero-subtitle" in:fly={{ y: 30, duration: 600, delay: 600 }}>
        Perumahan Sari Rasa hadir dengan konsep modern minimalis di lokasi
        strategis Bekasi Selatan. Investasi terbaik untuk masa depan keluarga
        Anda.
      </p>

      <div class="hero-cta" in:fly={{ y: 30, duration: 600, delay: 800 }}>
        <a
          href={waLink}
          target="_blank"
          rel="noopener"
          class="btn btn-whatsapp btn-lg"
        >
          <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
            <path
              d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"
            />
          </svg>
          Hubungi via WhatsApp
        </a>
        <a href="#tipe-rumah" class="btn btn-outline btn-lg">
          Lihat Tipe Rumah
        </a>
      </div>
    {/if}
  </div>

  {#if mounted}
    <div
      class="hero-stats glass"
      in:fly={{ y: 50, duration: 600, delay: 1000 }}
    >
      <div class="container">
        <div class="stats-grid">
          {#each stats as stat, i}
            <div class="stat-item" in:fade={{ delay: 1200 + i * 100 }}>
              <span class="stat-value">{stat.value}</span>
              <span class="stat-label">{stat.label}</span>
            </div>
          {/each}
        </div>
      </div>
    </div>
  {/if}
</section>

<style>
  .hero {
    position: relative;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding-top: var(--space-20);
  }

  .hero-bg {
    position: absolute;
    inset: 0;
    background: linear-gradient(
      135deg,
      var(--color-primary-dark) 0%,
      var(--color-primary) 50%,
      var(--color-primary-light) 100%
    );
    z-index: -1;
  }

  .hero-overlay {
    position: absolute;
    inset: 0;
    background: radial-gradient(
        ellipse at 70% 20%,
        rgba(201, 162, 39, 0.15) 0%,
        transparent 50%
      ),
      radial-gradient(
        ellipse at 30% 80%,
        rgba(255, 255, 255, 0.1) 0%,
        transparent 40%
      );
  }

  .hero-pattern {
    position: absolute;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
    opacity: 0.5;
  }

  .hero-content {
    text-align: center;
    color: var(--color-white);
    padding: var(--space-12) 0;
  }

  .hero-badge {
    margin-bottom: var(--space-6);
  }

  .hero-title {
    font-size: clamp(2.5rem, 8vw, 4.5rem);
    color: var(--color-white);
    margin-bottom: var(--space-6);
    line-height: 1.1;
  }

  .hero-subtitle {
    font-size: var(--text-lg);
    color: rgba(255, 255, 255, 0.85);
    max-width: 600px;
    margin: 0 auto var(--space-10);
    line-height: 1.7;
  }

  .hero-cta {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-4);
    justify-content: center;
  }

  .hero-cta .btn-outline {
    border-color: var(--color-white);
    color: var(--color-white);
  }

  .hero-cta .btn-outline:hover {
    background: var(--color-white);
    color: var(--color-primary);
  }

  .hero-stats {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border-top: 1px solid rgba(255, 255, 255, 0.2);
    padding: var(--space-8) 0;
  }

  .stats-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: var(--space-6);
    text-align: center;
  }

  .stat-item {
    display: flex;
    flex-direction: column;
    gap: var(--space-1);
  }

  .stat-value {
    font-family: var(--font-display);
    font-size: var(--text-3xl);
    font-weight: 700;
    color: var(--color-accent);
  }

  .stat-label {
    font-size: var(--text-sm);
    color: rgba(255, 255, 255, 0.8);
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  @media (max-width: 768px) {
    .hero {
      padding-top: var(--space-16);
    }

    .hero-subtitle {
      font-size: var(--text-base);
    }

    .hero-cta {
      flex-direction: column;
      align-items: center;
    }

    .stats-grid {
      grid-template-columns: repeat(2, 1fr);
    }

    .stat-value {
      font-size: var(--text-2xl);
    }
  }
</style>
