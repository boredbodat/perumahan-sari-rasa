<script lang="ts">
  const currentYear = new Date().getFullYear();

  const links = {
    tipe: [
      { label: "Tipe 36/72", href: "#tipe-rumah" },
      { label: "Tipe 45/84", href: "#tipe-rumah" },
      { label: "Tipe 60/96", href: "#tipe-rumah" },
    ],
    info: [
      { label: "Fasilitas", href: "#fasilitas" },
      { label: "Lokasi", href: "#lokasi" },
      { label: "Kontak", href: "#kontak" },
    ],
  };

  const socials = [
    { icon: "📘", label: "Facebook", href: "#" },
    { icon: "📸", label: "Instagram", href: "#" },
    { icon: "📺", label: "YouTube", href: "#" },
  ];
</script>

<footer class="footer">
  <div class="container">
    <div class="footer-grid">
      <div class="footer-brand">
        <h3 class="brand-name">🏡 Perumahan Sari Rasa</h3>
        <p class="brand-desc">
          Hunian modern minimalis di lokasi strategis Bekasi Selatan. Investasi
          terbaik untuk masa depan keluarga Anda.
        </p>
        <div class="social-links">
          {#each socials as social}
            <a href={social.href} class="social-link" aria-label={social.label}
              >{social.icon}</a
            >
          {/each}
        </div>
      </div>

      <div class="footer-links">
        <h4>Tipe Rumah</h4>
        <ul>
          {#each links.tipe as link}
            <li><a href={link.href}>{link.label}</a></li>
          {/each}
        </ul>
      </div>

      <div class="footer-links">
        <h4>Informasi</h4>
        <ul>
          {#each links.info as link}
            <li><a href={link.href}>{link.label}</a></li>
          {/each}
        </ul>
      </div>

      <div class="footer-contact">
        <h4>Kantor Pemasaran</h4>
        <address>
          <p>📍 Jl. Raya Sari Rasa No. 88</p>
          <p>Bekasi Selatan, 17148</p>
          <p>📞 0812-3456-7890</p>
          <p>✉️ info@sarisasaproperty.id</p>
        </address>
      </div>
    </div>

    <div class="footer-bottom">
      <p>&copy; {currentYear} PT. Sari Rasa Property. All rights reserved.</p>
      <p class="developer-credit">Developed with ❤️ for your dream home</p>
    </div>
  </div>
</footer>

<style>
  .footer {
    background: var(--color-gray-900);
    color: var(--color-gray-300);
    padding: var(--space-16) 0 var(--space-8);
  }
  .footer-grid {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1.5fr;
    gap: var(--space-8);
    margin-bottom: var(--space-12);
  }
  .brand-name {
    font-family: var(--font-display);
    font-size: var(--text-xl);
    color: var(--color-white);
    margin-bottom: var(--space-4);
  }
  .brand-desc {
    font-size: var(--text-sm);
    line-height: 1.7;
    margin-bottom: var(--space-6);
    color: var(--color-gray-400);
  }
  .social-links {
    display: flex;
    gap: var(--space-3);
  }
  .social-link {
    font-size: 1.5rem;
    transition: transform var(--transition-fast);
  }
  .social-link:hover {
    transform: scale(1.2);
  }
  .footer-links h4,
  .footer-contact h4 {
    font-family: var(--font-sans);
    font-size: var(--text-sm);
    font-weight: 600;
    color: var(--color-white);
    text-transform: uppercase;
    letter-spacing: 0.05em;
    margin-bottom: var(--space-4);
  }
  .footer-links ul {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: var(--space-2);
  }
  .footer-links a {
    font-size: var(--text-sm);
    color: var(--color-gray-400);
    transition: color var(--transition-fast);
  }
  .footer-links a:hover {
    color: var(--color-accent);
  }
  .footer-contact address {
    font-style: normal;
    font-size: var(--text-sm);
    color: var(--color-gray-400);
    display: flex;
    flex-direction: column;
    gap: var(--space-2);
  }
  .footer-bottom {
    padding-top: var(--space-8);
    border-top: 1px solid var(--color-gray-700);
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .footer-bottom p {
    font-size: var(--text-sm);
    color: var(--color-gray-500);
    margin: 0;
  }
  .developer-credit {
    color: var(--color-gray-600);
  }
  @media (max-width: 1024px) {
    .footer-grid {
      grid-template-columns: 1fr 1fr;
    }
  }
  @media (max-width: 640px) {
    .footer-grid {
      grid-template-columns: 1fr;
      text-align: center;
    }
    .social-links {
      justify-content: center;
    }
    .footer-bottom {
      flex-direction: column;
      gap: var(--space-2);
      text-align: center;
    }
  }
</style>
