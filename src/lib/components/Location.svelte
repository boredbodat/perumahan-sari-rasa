<script lang="ts">
  import { onMount } from "svelte";
  import { fly } from "svelte/transition";

  let visible = false;
  let sectionEl: HTMLElement;

  const landmarks = [
    { name: "Stasiun LRT Bekasi", distance: "5 menit", icon: "🚇" },
    { name: "Tol Bekasi Barat", distance: "10 menit", icon: "🛣️" },
    { name: "RS Hermina Bekasi", distance: "10 menit", icon: "🏥" },
    { name: "Mall Metropolitan", distance: "15 menit", icon: "🏬" },
    { name: "SD/SMP Negeri", distance: "5 menit", icon: "🎓" },
  ];

  onMount(() => {
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            visible = true;
          }
        });
      },
      { threshold: 0.2 }
    );

    if (sectionEl) {
      observer.observe(sectionEl);
    }

    return () => observer.disconnect();
  });
</script>

<section id="lokasi" class="section location" bind:this={sectionEl}>
  <div class="container">
    <div class="section-header">
      {#if visible}
        <h2 class="section-title" in:fly={{ y: 30, duration: 600 }}>
          Lokasi Strategis
        </h2>
        <p
          class="section-subtitle"
          in:fly={{ y: 30, duration: 600, delay: 200 }}
        >
          Jl. Raya Sari Rasa No. 88, Bekasi Selatan — mudah dijangkau dari
          berbagai arah
        </p>
      {/if}
    </div>

    <div class="location-content">
      {#if visible}
        <div class="map-wrapper" in:fly={{ x: -50, duration: 600, delay: 400 }}>
          <div class="map-container">
            <iframe
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d126920.29018456498!2d106.9104117!3d-6.2382699!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2e698c71e262df01%3A0x4c1b41bf267aba00!2sBekasi%2C%20Bekasi%20City%2C%20West%20Java!5e0!3m2!1sen!2sid!4v1705300000000!5m2!1sen!2sid"
              width="100%"
              height="100%"
              style="border:0;"
              allowfullscreen
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              title="Lokasi Perumahan Sari Rasa"
            ></iframe>
          </div>
          <div class="map-overlay">
            <div class="pin-marker animate-float">📍</div>
            <span class="pin-label">Perumahan Sari Rasa</span>
          </div>
        </div>

        <div
          class="landmarks-wrapper"
          in:fly={{ x: 50, duration: 600, delay: 600 }}
        >
          <h3 class="landmarks-title">Jarak ke Lokasi Penting</h3>

          <div class="landmarks-list">
            {#each landmarks as landmark, i}
              <div
                class="landmark-item"
                in:fly={{ x: 30, duration: 400, delay: 800 + i * 100 }}
              >
                <span class="landmark-icon">{landmark.icon}</span>
                <div class="landmark-info">
                  <span class="landmark-name">{landmark.name}</span>
                  <span class="landmark-distance">{landmark.distance}</span>
                </div>
              </div>
            {/each}
          </div>

          <div class="cta-box">
            <p>Ingin survey lokasi langsung?</p>
            <a
              href="https://wa.me/6281234567890?text=Halo%2C%20saya%20ingin%20jadwalkan%20survey%20lokasi%20Perumahan%20Sari%20Rasa"
              target="_blank"
              rel="noopener"
              class="btn btn-accent"
            >
              Jadwalkan Survey Gratis
            </a>
          </div>
        </div>
      {/if}
    </div>
  </div>
</section>

<style>
  .location {
    background: var(--color-gray-50);
  }

  .location-content {
    display: grid;
    grid-template-columns: 1.2fr 1fr;
    gap: var(--space-8);
    align-items: stretch;
  }

  .map-wrapper {
    position: relative;
    border-radius: var(--radius-2xl);
    overflow: hidden;
    box-shadow: var(--shadow-xl);
  }

  .map-container {
    height: 450px;
  }

  .map-container iframe {
    display: block;
  }

  .map-overlay {
    position: absolute;
    bottom: var(--space-6);
    left: 50%;
    transform: translateX(-50%);
    background: var(--color-white);
    padding: var(--space-3) var(--space-5);
    border-radius: var(--radius-full);
    box-shadow: var(--shadow-lg);
    display: flex;
    align-items: center;
    gap: var(--space-2);
  }

  .pin-marker {
    font-size: 1.5rem;
  }

  .pin-label {
    font-weight: 600;
    color: var(--color-primary);
    white-space: nowrap;
  }

  .landmarks-wrapper {
    background: var(--color-white);
    border-radius: var(--radius-2xl);
    padding: var(--space-8);
    box-shadow: var(--shadow-lg);
    display: flex;
    flex-direction: column;
  }

  .landmarks-title {
    font-family: var(--font-sans);
    font-size: var(--text-xl);
    font-weight: 600;
    color: var(--color-gray-800);
    margin-bottom: var(--space-6);
  }

  .landmarks-list {
    display: flex;
    flex-direction: column;
    gap: var(--space-3);
    flex: 1;
  }

  .landmark-item {
    display: flex;
    align-items: center;
    gap: var(--space-4);
    padding: var(--space-4);
    background: var(--color-gray-50);
    border-radius: var(--radius-lg);
    transition: all var(--transition-base);
  }

  .landmark-item:hover {
    background: var(--color-gray-100);
    transform: translateX(4px);
  }

  .landmark-icon {
    font-size: 1.5rem;
    width: 40px;
    text-align: center;
  }

  .landmark-info {
    display: flex;
    flex-direction: column;
    flex: 1;
  }

  .landmark-name {
    font-weight: 500;
    color: var(--color-gray-800);
  }

  .landmark-distance {
    font-size: var(--text-sm);
    color: var(--color-primary);
    font-weight: 600;
  }

  .cta-box {
    margin-top: var(--space-6);
    padding: var(--space-6);
    background: linear-gradient(
      135deg,
      var(--color-primary-light) 0%,
      var(--color-primary) 100%
    );
    border-radius: var(--radius-xl);
    text-align: center;
  }

  .cta-box p {
    color: var(--color-white);
    margin-bottom: var(--space-4);
    font-size: var(--text-sm);
  }

  .cta-box .btn {
    width: 100%;
  }

  @media (max-width: 1024px) {
    .location-content {
      grid-template-columns: 1fr;
    }

    .map-container {
      height: 350px;
    }
  }

  @media (max-width: 640px) {
    .map-container {
      height: 280px;
    }

    .landmarks-wrapper {
      padding: var(--space-6);
    }
  }
</style>
