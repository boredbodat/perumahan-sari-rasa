<script lang="ts">
  import { onMount } from "svelte";
  import { fly, scale } from "svelte/transition";

  let visible = false;
  let sectionEl: HTMLElement;

  const phone = "6281234567890";
  const message = encodeURIComponent(
    "Halo, saya tertarik dengan Perumahan Sari Rasa."
  );
  const waLink = `https://wa.me/${phone}?text=${message}`;

  const benefits = [
    "Konsultasi gratis tanpa komitmen",
    "Info promo dan diskon terbaru",
    "Jadwalkan survey lokasi",
    "Simulasi KPR dan cicilan",
  ];

  onMount(() => {
    const observer = new IntersectionObserver(
      (entries) => {
        if (entries[0].isIntersecting) visible = true;
      },
      { threshold: 0.3 }
    );
    if (sectionEl) observer.observe(sectionEl);
    return () => observer.disconnect();
  });
</script>

<section id="kontak" class="section contact" bind:this={sectionEl}>
  <div class="container">
    {#if visible}
      <div class="contact-card" in:scale={{ duration: 600, start: 0.95 }}>
        <div class="contact-content">
          <div class="contact-text">
            <span class="contact-badge">💬 Respon Cepat</span>
            <h2>
              Siap Mewujudkan <span class="gradient-text">Rumah Impian?</span>
            </h2>
            <p>
              Tim marketing kami siap membantu Anda mendapatkan unit terbaik
              dengan harga terbaik.
            </p>
            <ul class="benefits-list">
              {#each benefits as benefit}
                <li><span class="check">✓</span>{benefit}</li>
              {/each}
            </ul>
          </div>
          <div class="contact-cta">
            <div class="cta-inner">
              <div class="cta-icon">📱</div>
              <h3>Hubungi Kami Sekarang</h3>
              <p>08:00 - 20:00 WIB</p>
              <a
                href={waLink}
                target="_blank"
                rel="noopener"
                class="btn btn-whatsapp btn-lg">Chat WhatsApp</a
              >
              <p class="phone-number">
                atau <a href="tel:+6281234567890">0812-3456-7890</a>
              </p>
            </div>
          </div>
        </div>
      </div>
    {/if}
  </div>
</section>

<a
  href={waLink}
  target="_blank"
  rel="noopener"
  class="floating-wa"
  aria-label="WhatsApp"
>
  <svg width="28" height="28" viewBox="0 0 24 24" fill="currentColor"
    ><path
      d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"
    /></svg
  >
</a>

<style>
  .contact {
    background: linear-gradient(
      180deg,
      var(--color-gray-50) 0%,
      var(--color-white) 100%
    );
  }
  .contact-card {
    background: var(--color-white);
    border-radius: var(--radius-2xl);
    box-shadow: var(--shadow-2xl);
    overflow: hidden;
  }
  .contact-content {
    display: grid;
    grid-template-columns: 1.2fr 1fr;
  }
  .contact-text {
    padding: var(--space-12);
  }
  .contact-badge {
    display: inline-block;
    padding: var(--space-2) var(--space-4);
    background: var(--color-gray-100);
    border-radius: var(--radius-full);
    font-size: var(--text-sm);
    margin-bottom: var(--space-6);
  }
  .contact-text h2 {
    font-size: var(--text-3xl);
    margin-bottom: var(--space-4);
  }
  .contact-text > p {
    color: var(--color-gray-600);
    margin-bottom: var(--space-6);
  }
  .benefits-list {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: var(--space-3);
  }
  .benefits-list li {
    display: flex;
    align-items: center;
    gap: var(--space-3);
  }
  .check {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 24px;
    height: 24px;
    background: var(--color-success);
    color: white;
    border-radius: var(--radius-full);
    font-size: var(--text-xs);
  }
  .contact-cta {
    background: linear-gradient(
      135deg,
      var(--color-primary) 0%,
      var(--color-primary-dark) 100%
    );
    display: flex;
    align-items: center;
    justify-content: center;
    padding: var(--space-8);
  }
  .cta-inner {
    text-align: center;
    color: white;
  }
  .cta-icon {
    font-size: 3rem;
    margin-bottom: var(--space-4);
    animation: pulse 2s infinite;
  }
  .cta-inner h3 {
    color: white;
    font-size: var(--text-xl);
    margin-bottom: var(--space-2);
  }
  .cta-inner > p {
    color: rgba(255, 255, 255, 0.8);
    font-size: var(--text-sm);
    margin-bottom: var(--space-6);
  }
  .phone-number {
    font-size: var(--text-sm);
    color: rgba(255, 255, 255, 0.7);
    margin-top: var(--space-4);
  }
  .phone-number a {
    color: var(--color-accent);
    font-weight: 600;
  }
  .floating-wa {
    position: fixed;
    bottom: var(--space-8);
    right: var(--space-8);
    width: 56px;
    height: 56px;
    background: linear-gradient(135deg, #25d366 0%, #128c7e 100%);
    border-radius: var(--radius-full);
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    box-shadow:
      var(--shadow-xl),
      0 0 30px rgba(37, 211, 102, 0.4);
    z-index: var(--z-fixed);
    transition: all var(--transition-base);
    animation: pulse 2s infinite;
  }
  .floating-wa:hover {
    transform: scale(1.1);
  }
  @media (max-width: 1024px) {
    .contact-content {
      grid-template-columns: 1fr;
    }
  }
  @media (max-width: 640px) {
    .contact-text {
      padding: var(--space-8);
    }
    .contact-text h2 {
      font-size: var(--text-2xl);
    }
    .floating-wa {
      bottom: var(--space-6);
      right: var(--space-6);
    }
  }
</style>
