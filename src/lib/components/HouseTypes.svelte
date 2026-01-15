<script lang="ts">
  import { onMount } from "svelte";
  import { fly, fade } from "svelte/transition";

  let visible = false;
  let sectionEl: HTMLElement;

  const houses = [
    {
      type: "Tipe 100/150",
      subtitle: "Smart Living",
      price: "Rp 1.2 Miliar",
      badge: "Best Seller",
      badgeType: "success",
      specs: [
        { label: "Luas Tanah", value: "150 m²" },
        { label: "Luas Bangunan", value: "100 m²" },
        { label: "Kamar Tidur", value: "3" },
        { label: "Kamar Mandi", value: "2" },
      ],
      features: ["Carport 2 Mobil", "Taman Depan", "Dapur", "Ruang Keluarga"],
      image: "🏠",
    },
    {
      type: "Tipe 200/250",
      subtitle: "Family Luxury",
      price: "Rp 2.5 Miliar",
      badge: "Populer",
      badgeType: "accent",
      specs: [
        { label: "Luas Tanah", value: "250 m²" },
        { label: "Luas Bangunan", value: "200 m²" },
        { label: "Kamar Tidur", value: "4" },
        { label: "Kamar Mandi", value: "3" },
      ],
      features: [
        "Garasi 2 Mobil",
        "Taman Luas",
        "Dapur Modern",
        "Ruang Keluarga",
        "Balkon",
      ],
      image: "🏡",
    },
    {
      type: "Tipe 300/400",
      subtitle: "Premium Estate",
      price: "Rp 4.5 Miliar",
      badge: "Limited",
      badgeType: "primary",
      specs: [
        { label: "Luas Tanah", value: "400 m²" },
        { label: "Luas Bangunan", value: "300 m²" },
        { label: "Kamar Tidur", value: "5" },
        { label: "Kamar Mandi", value: "4" },
      ],
      features: [
        "Garasi 3 Mobil",
        "Taman Luas",
        "Kolam Renang",
        "Ruang Kerja",
        "Rooftop",
      ],
      image: "🏘️",
    },
  ];

  const phone = "6281234567890";

  function getWhatsAppLink(houseType: string) {
    const message = encodeURIComponent(
      `Halo, saya tertarik dengan ${houseType} di Perumahan Sari Rasa. Boleh info lebih lanjut?`
    );
    return `https://wa.me/${phone}?text=${message}`;
  }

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

<section id="tipe-rumah" class="section house-types" bind:this={sectionEl}>
  <div class="container">
    <div class="section-header">
      {#if visible}
        <h2 class="section-title" in:fly={{ y: 30, duration: 600 }}>
          Pilih Tipe Rumah Anda
        </h2>
        <p
          class="section-subtitle"
          in:fly={{ y: 30, duration: 600, delay: 200 }}
        >
          Tersedia berbagai pilihan tipe rumah yang sesuai dengan kebutuhan dan
          budget keluarga Anda
        </p>
      {/if}
    </div>

    <div class="houses-grid">
      {#if visible}
        {#each houses as house, i}
          <div
            class="house-card card"
            in:fly={{ y: 50, duration: 600, delay: 300 + i * 150 }}
          >
            <div class="house-image">
              <span class="house-emoji">{house.image}</span>
              <span class="badge badge-{house.badgeType}">{house.badge}</span>
            </div>

            <div class="house-content">
              <div class="house-header">
                <h3 class="house-type">{house.type}</h3>
                <p class="house-subtitle">{house.subtitle}</p>
              </div>

              <div class="house-price">
                <span class="price-label">Mulai dari</span>
                <span class="price-value">{house.price}</span>
              </div>

              <div class="house-specs">
                {#each house.specs as spec}
                  <div class="spec-item">
                    <span class="spec-value">{spec.value}</span>
                    <span class="spec-label">{spec.label}</span>
                  </div>
                {/each}
              </div>

              <div class="house-features">
                {#each house.features as feature}
                  <span class="feature-tag">✓ {feature}</span>
                {/each}
              </div>

              <a
                href={getWhatsAppLink(house.type)}
                target="_blank"
                rel="noopener"
                class="btn btn-primary house-cta"
              >
                Tanya Sekarang
              </a>
            </div>
          </div>
        {/each}
      {/if}
    </div>
  </div>
</section>

<style>
  .house-types {
    background: var(--color-gray-50);
  }

  .houses-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: var(--space-8);
  }

  .house-card {
    display: flex;
    flex-direction: column;
    background: var(--color-white);
    border-radius: var(--radius-2xl);
    overflow: hidden;
  }

  .house-image {
    position: relative;
    height: 200px;
    background: linear-gradient(
      135deg,
      var(--color-primary-light) 0%,
      var(--color-primary) 100%
    );
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .house-emoji {
    font-size: 5rem;
    filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.2));
  }

  .house-image .badge {
    position: absolute;
    top: var(--space-4);
    right: var(--space-4);
  }

  .house-content {
    padding: var(--space-6);
    display: flex;
    flex-direction: column;
    gap: var(--space-4);
    flex: 1;
  }

  .house-header {
    text-align: center;
  }

  .house-type {
    font-size: var(--text-xl);
    color: var(--color-gray-900);
    margin-bottom: var(--space-1);
  }

  .house-subtitle {
    font-size: var(--text-sm);
    color: var(--color-gray-500);
    margin: 0;
  }

  .house-price {
    text-align: center;
    padding: var(--space-4);
    background: var(--color-gray-50);
    border-radius: var(--radius-lg);
  }

  .price-label {
    display: block;
    font-size: var(--text-xs);
    color: var(--color-gray-500);
    text-transform: uppercase;
    letter-spacing: 0.05em;
    margin-bottom: var(--space-1);
  }

  .price-value {
    font-family: var(--font-display);
    font-size: var(--text-2xl);
    font-weight: 700;
    color: var(--color-primary);
  }

  .house-specs {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: var(--space-3);
  }

  .spec-item {
    text-align: center;
    padding: var(--space-2);
    background: var(--color-gray-50);
    border-radius: var(--radius-md);
  }

  .spec-value {
    display: block;
    font-weight: 600;
    color: var(--color-gray-800);
  }

  .spec-label {
    font-size: var(--text-xs);
    color: var(--color-gray-500);
  }

  .house-features {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-2);
  }

  .feature-tag {
    font-size: var(--text-xs);
    color: var(--color-gray-600);
    padding: var(--space-1) var(--space-2);
    background: var(--color-gray-100);
    border-radius: var(--radius-sm);
  }

  .house-cta {
    margin-top: auto;
    width: 100%;
  }

  @media (max-width: 1024px) {
    .houses-grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  @media (max-width: 640px) {
    .houses-grid {
      grid-template-columns: 1fr;
    }

    .house-image {
      height: 160px;
    }
  }
</style>
