<script lang="ts">
  import { onMount } from "svelte";
  import { fly, scale } from "svelte/transition";

  let visible = false;
  let sectionEl: HTMLElement;

  const facilities = [
    {
      icon: "🌳",
      label: "Taman Hijau",
      desc: "Area hijau untuk bersantai bersama keluarga",
    },
    {
      icon: "🛡️",
      label: "Keamanan 24 Jam",
      desc: "Sistem keamanan dengan CCTV dan satpam",
    },
    {
      icon: "🕌",
      label: "Musholla",
      desc: "Tempat ibadah dalam lingkungan perumahan",
    },
    {
      icon: "🛝",
      label: "Playground",
      desc: "Area bermain aman untuk anak-anak",
    },
    {
      icon: "🏊",
      label: "Club House",
      desc: "Fasilitas olahraga dan pertemuan warga",
    },
    {
      icon: "🚗",
      label: "Jalan Lebar",
      desc: "Akses jalan 8 meter untuk kenyamanan",
    },
  ];

  const advantages = [
    { icon: "🚇", label: "5 Menit ke Stasiun LRT", highlight: true },
    { icon: "🛣️", label: "10 Menit ke Tol Bekasi Barat", highlight: false },
    { icon: "🏥", label: "10 Menit ke RS Hermina", highlight: false },
    { icon: "🎓", label: "5 Menit ke Sekolah Negeri", highlight: true },
    { icon: "🛒", label: "3 Menit ke Minimarket", highlight: false },
    { icon: "🏬", label: "15 Menit ke Mall Bekasi", highlight: false },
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

<section id="fasilitas" class="section facilities" bind:this={sectionEl}>
  <div class="container">
    <div class="section-header">
      {#if visible}
        <h2 class="section-title" in:fly={{ y: 30, duration: 600 }}>
          Fasilitas Lengkap
        </h2>
        <p
          class="section-subtitle"
          in:fly={{ y: 30, duration: 600, delay: 200 }}
        >
          Nikmati berbagai fasilitas premium untuk kenyamanan hidup keluarga
          Anda
        </p>
      {/if}
    </div>

    <div class="facilities-grid">
      {#if visible}
        {#each facilities as facility, i}
          <div
            class="facility-item"
            in:scale={{ duration: 400, delay: 300 + i * 100 }}
          >
            <div class="facility-icon">{facility.icon}</div>
            <h4 class="facility-label">{facility.label}</h4>
            <p class="facility-desc">{facility.desc}</p>
          </div>
        {/each}
      {/if}
    </div>

    <div class="advantages-section">
      {#if visible}
        <div
          class="advantages-header"
          in:fly={{ y: 30, duration: 600, delay: 800 }}
        >
          <h3>Keunggulan Lokasi Strategis</h3>
        </div>

        <div class="advantages-grid">
          {#each advantages as adv, i}
            <div
              class="advantage-item"
              class:highlight={adv.highlight}
              in:fly={{
                x: i % 2 === 0 ? -30 : 30,
                duration: 400,
                delay: 900 + i * 100,
              }}
            >
              <span class="adv-icon">{adv.icon}</span>
              <span class="adv-label">{adv.label}</span>
            </div>
          {/each}
        </div>
      {/if}
    </div>
  </div>
</section>

<style>
  .facilities {
    background: var(--color-white);
  }

  .facilities-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: var(--space-6);
    margin-bottom: var(--space-16);
  }

  .facility-item {
    text-align: center;
    padding: var(--space-8);
    background: var(--color-gray-50);
    border-radius: var(--radius-xl);
    transition: all var(--transition-base);
  }

  .facility-item:hover {
    background: var(--color-white);
    box-shadow: var(--shadow-xl);
    transform: translateY(-4px);
  }

  .facility-icon {
    font-size: 3rem;
    margin-bottom: var(--space-4);
    display: block;
  }

  .facility-label {
    font-family: var(--font-sans);
    font-size: var(--text-lg);
    font-weight: 600;
    color: var(--color-gray-800);
    margin-bottom: var(--space-2);
  }

  .facility-desc {
    font-size: var(--text-sm);
    color: var(--color-gray-500);
    margin: 0;
    line-height: 1.5;
  }

  .advantages-section {
    background: linear-gradient(
      135deg,
      var(--color-primary) 0%,
      var(--color-primary-dark) 100%
    );
    border-radius: var(--radius-2xl);
    padding: var(--space-12);
  }

  .advantages-header {
    text-align: center;
    margin-bottom: var(--space-8);
  }

  .advantages-header h3 {
    color: var(--color-white);
    font-size: var(--text-2xl);
  }

  .advantages-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: var(--space-4);
  }

  .advantage-item {
    display: flex;
    align-items: center;
    gap: var(--space-3);
    padding: var(--space-4) var(--space-5);
    background: rgba(255, 255, 255, 0.1);
    border-radius: var(--radius-lg);
    backdrop-filter: blur(10px);
    transition: all var(--transition-base);
  }

  .advantage-item:hover {
    background: rgba(255, 255, 255, 0.2);
    transform: translateX(4px);
  }

  .advantage-item.highlight {
    background: rgba(201, 162, 39, 0.2);
    border: 1px solid rgba(201, 162, 39, 0.3);
  }

  .adv-icon {
    font-size: 1.5rem;
  }

  .adv-label {
    font-size: var(--text-sm);
    color: var(--color-white);
    font-weight: 500;
  }

  @media (max-width: 1024px) {
    .facilities-grid {
      grid-template-columns: repeat(2, 1fr);
    }

    .advantages-grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  @media (max-width: 640px) {
    .facilities-grid {
      grid-template-columns: 1fr;
    }

    .advantages-grid {
      grid-template-columns: 1fr;
    }

    .advantages-section {
      padding: var(--space-8);
    }
  }
</style>
