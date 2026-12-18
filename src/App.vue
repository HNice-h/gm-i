<script setup>
import { ref } from 'vue'
import emblem from '../Goshen_ass.jpg'
import banner from '../Goshen_asss.jpg'

const menuOpen = ref(false)

const navigation = [
  { label: 'About', href: '#about' },
  { label: 'Ministries', href: '#ministries' },
  { label: 'Sermons', href: '#sermons' },
  { label: 'Events', href: '#events' },
  { label: 'Contacts', href: '#contact' },
]

const services = [
  { name: 'Morning Glory', days: 'Mon – Sun', time: '5:00 AM – 7:00 AM', featured: true },
  { name: 'Lunch Hour Services', days: 'Mon – Fri', time: '12:30 PM – 1:45 PM' },
  { name: 'Sunday Services', days: 'Sun', time: '9:00 AM – 2:00 PM', featured: true },
  { name: 'One on One', days: 'Tue', time: '9:00 AM – 12:30 PM' },
  { name: 'Bible Focus', days: 'Wed', time: '5:00 PM – 6:30 PM' },
  { name: 'Deliverance Service', days: 'Thur', time: '5:00 PM – 6:30 PM' },
  { name: 'Power House', days: 'Fri', time: '5:00 PM – 6:30 PM' },
  { name: 'Overnight / Kesha', days: 'Fri', time: '5:00 PM – 6:30 PM' },
]

const ministries = [
  {
    number: '01',
    title: 'Prayer & worship',
    description: 'Begin the day in prayer and make room for the presence of God.',
    schedule: 'Morning Glory · Mon – Sun',
    symbol: '✳',
  },
  {
    number: '02',
    title: 'Bible teaching',
    description: 'Grow in understanding of the Word through focused teaching.',
    schedule: 'Bible Focus · Wed',
    symbol: '✦',
  },
  {
    number: '03',
    title: 'Deliverance & prayer',
    description: 'A dedicated time for prayer, encouragement, and spiritual renewal.',
    schedule: 'Deliverance Service · Thur',
    symbol: '⌁',
  },
  {
    number: '04',
    title: 'One-on-one ministry',
    description: 'Make time for personal ministry and a conversation about your walk.',
    schedule: 'Tuesday mornings',
    symbol: '♡',
  },
]

const closeMenu = () => {
  menuOpen.value = false
}
</script>

<template>
  <div class="site-shell">
    <div class="welcome-bar">
      <p><span class="welcome-dot"></span> Welcome to the house of generals of faith</p>
      <a href="tel:+254787711992">Call us <span aria-hidden="true">↗</span></a>
    </div>

    <header class="site-header">
      <a class="brand" href="#home" aria-label="Goshen Worldwide Ministries home" @click="closeMenu">
        <img :src="emblem" alt="" class="brand-emblem" />
        <span class="brand-copy">
          <strong>Goshen</strong>
          <span>Worldwide Ministries</span>
          <small>International</small>
        </span>
      </a>

      <button
        class="menu-toggle"
        type="button"
        :aria-expanded="menuOpen"
        aria-controls="primary-navigation"
        :aria-label="menuOpen ? 'Close navigation menu' : 'Open navigation menu'"
        @click="menuOpen = !menuOpen"
      >
        <span></span>
        <span></span>
      </button>

      <nav id="primary-navigation" class="main-nav" :class="{ 'is-open': menuOpen }" aria-label="Main navigation">
        <a v-for="item in navigation" :key="item.href" :href="item.href" @click="closeMenu">
          {{ item.label }}
        </a>
        <a class="nav-visit" href="#services" @click="closeMenu">Plan your visit <span aria-hidden="true">↗</span></a>
      </nav>
    </header>

    <main>
      <section id="home" class="hero">
        <div class="hero-grain" aria-hidden="true"></div>
        <div class="hero-content">
          <p class="eyebrow eyebrow-light"><span></span> The proof of Christ</p>
          <h1>A place to encounter Jesus <em>and grow in faith.</em></h1>
          <p class="hero-intro">
            Come as you are. Find a welcoming church family, discover the Word, and grow in the life God has for you.
          </p>
          <div class="hero-actions">
            <a class="button button-gold" href="#services">Join us this week <span aria-hidden="true">↗</span></a>
            <a class="text-link text-link-light" href="#about">Discover Goshen <span aria-hidden="true">↓</span></a>
          </div>
          <div class="hero-verse">
            <span class="verse-mark" aria-hidden="true">“</span>
            <p>“Behold my hands and my feet, that it is myself.”</p>
            <small>Luke 24:39</small>
          </div>
        </div>

        <div class="hero-art" aria-label="Goshen Worldwide Ministries emblem">
          <div class="art-orbit orbit-one"></div>
          <div class="art-orbit orbit-two"></div>
          <div class="art-glow"></div>
          <div class="hero-emblem-wrap">
            <img :src="emblem" alt="Goshen Worldwide Ministries International emblem" class="hero-emblem" />
          </div>
          <div class="hero-note">
            <span class="note-icon" aria-hidden="true">✦</span>
            <span><strong>Sunday gathering</strong><small>9:00 AM – 2:00 PM</small></span>
            <a href="#services" aria-label="See all service times">↗</a>
          </div>
          <span class="art-caption">Vessel of honor · Luke 24:39</span>
        </div>

        <div class="hero-bottom">
          <span>Christ Arena of Release Mountain Altar</span>
          <span class="hero-bottom-line"></span>
          <span>Goshen Worldwide Ministries International</span>
        </div>
      </section>

      <section class="welcome-strip" aria-label="Our welcome">
        <p><span class="strip-star" aria-hidden="true">✳</span> A house of faith, prayer, and the proof of Christ.</p>
        <a href="#contact">We’d love to meet you <span aria-hidden="true">↗</span></a>
      </section>

      <section id="about" class="section about-section">
        <div class="section-heading">
          <p class="eyebrow"><span></span> Welcome to Goshen</p>
          <h2>Faith grows best<br /><em>in community.</em></h2>
        </div>
        <div class="about-copy">
          <p class="body-lead">
            Goshen Worldwide Ministries International is a church family centered on Jesus Christ, prayer, and the life-giving truth of Scripture.
          </p>
          <p>
            Whether you are exploring faith, returning to church, or looking for a place to grow, there is a seat for you here. Join us for worship, teaching, and time together throughout the week.
          </p>
          <a class="text-link" href="#services">Find a service to join <span aria-hidden="true">↗</span></a>
        </div>
        <div class="about-values">
          <article>
            <span class="value-number">01 /</span>
            <h3>Christ at the centre</h3>
            <p>We look to Jesus and the proof of Christ in all we do.</p>
          </article>
          <article>
            <span class="value-number">02 /</span>
            <h3>A life of prayer</h3>
            <p>We make space to seek God together, every day of the week.</p>
          </article>
          <article>
            <span class="value-number">03 /</span>
            <h3>Room to belong</h3>
            <p>We welcome people at every stage of their faith journey.</p>
          </article>
        </div>
        <aside class="leadership-note">
          <div class="leadership-mark" aria-hidden="true">G</div>
          <div>
            <p class="eyebrow">How we serve</p>
            <p><strong>Pastoral leadership</strong> provides spiritual care and direction. <strong>Ministry teams</strong> serve across prayer, teaching, and church life. Together, we grow as one church family.</p>
          </div>
          <span class="leadership-cross" aria-hidden="true">✳</span>
        </aside>
      </section>

      <section id="ministries" class="section ministries-section">
        <div class="section-heading section-heading-row">
          <div>
            <p class="eyebrow"><span></span> Find your place</p>
            <h2>Ways to <em>grow together.</em></h2>
          </div>
          <p class="heading-aside">Come and be part of what God is doing in our community.</p>
        </div>
        <div class="ministry-grid">
          <article v-for="ministry in ministries" :key="ministry.number" class="ministry-card">
            <div class="ministry-card-top">
              <span class="ministry-number">{{ ministry.number }}</span>
              <span class="ministry-symbol" aria-hidden="true">{{ ministry.symbol }}</span>
            </div>
            <h3>{{ ministry.title }}</h3>
            <p>{{ ministry.description }}</p>
            <span class="ministry-schedule">{{ ministry.schedule }}</span>
          </article>
        </div>
      </section>

      <section id="services" class="section services-section">
        <div class="service-intro">
          <p class="eyebrow eyebrow-light"><span></span> Make time for what matters</p>
          <h2>There’s a place<br />for you <em>this week.</em></h2>
          <p>Join us in person for worship, prayer, and the Word. We look forward to welcoming you.</p>
          <a class="button button-outline" href="tel:+254787711992">Have a question? Call us <span aria-hidden="true">↗</span></a>
          <div class="service-stamp" aria-hidden="true"><span>COME AS<br />YOU ARE</span><b>✳</b></div>
        </div>
        <div class="schedule-wrap">
          <div class="schedule-heading">
            <div>
              <p class="eyebrow eyebrow-light"><span></span> Weekly gatherings</p>
              <h3>Order of service</h3>
            </div>
            <span class="schedule-week">Every week</span>
          </div>
          <div class="schedule-list" role="list">
            <div v-for="service in services" :key="service.name" class="schedule-row" :class="{ 'is-featured': service.featured }" role="listitem">
              <span class="schedule-name">{{ service.name }}</span>
              <span class="schedule-days">{{ service.days }}</span>
              <span class="schedule-time">{{ service.time }}</span>
            </div>
          </div>
          <p class="schedule-footnote">* Overnight / Kesha time shown as printed on the ministry banner.</p>
        </div>
      </section>

      <section id="sermons" class="section sermons-section">
        <div class="sermon-art">
          <div class="sermon-art-ring"></div>
          <img :src="emblem" alt="" />
          <span class="sermon-scripture">The proof<br />of Christ.</span>
        </div>
        <div class="sermon-copy">
          <p class="eyebrow"><span></span> The Word for every season</p>
          <h2>Listen. Learn.<br /><em>Live it out.</em></h2>
          <p class="body-lead">Make space for Scripture, thoughtful teaching, and a faith that carries into everyday life.</p>
          <p>Our sermon and teaching library is being prepared. In the meantime, you are welcome to join one of our weekly services or get in touch with the church.</p>
          <a class="button button-dark" href="mailto:benardotieno80@gmail.com?subject=Goshen%20sermons">Ask about teachings <span aria-hidden="true">↗</span></a>
        </div>
      </section>

      <section id="events" class="section events-section">
        <div class="events-top">
          <div>
            <p class="eyebrow"><span></span> Life at Goshen</p>
            <h2>Gather, grow,<br /><em>go together.</em></h2>
          </div>
          <div class="events-copy">
            <p>Our weekly services are the heart of church life. We’ll share special gatherings and event announcements here as they are confirmed.</p>
            <a class="text-link" href="#services">See this week’s services <span aria-hidden="true">↗</span></a>
          </div>
        </div>
        <div class="event-card">
          <div class="event-day"><span>Every</span><strong>Week</strong></div>
          <div class="event-details">
            <span class="event-tag">You’re invited</span>
            <h3>Join us for a service</h3>
            <p>Prayer, worship, and time in the Word — find a gathering that works for you.</p>
          </div>
          <a href="#services" class="event-arrow" aria-label="View service schedule">↗</a>
          <div class="event-decoration" aria-hidden="true">✳</div>
        </div>
      </section>

      <section class="section future-section" aria-labelledby="future-heading">
        <div class="future-heading">
          <span class="future-icon" aria-hidden="true">✦</span>
          <div>
            <p class="eyebrow">More ways to plan your visit</p>
            <h2 id="future-heading">We’re making room<br /><em>for what’s next.</em></h2>
          </div>
          <p>We’re exploring simple ways to make Sunday visits even easier. These tools are not open for booking yet.</p>
        </div>
        <div class="future-cards">
          <article class="future-card">
            <div class="future-card-icon" aria-hidden="true">⌑</div>
            <div><h3>Seat reservations</h3><p>Choose and reserve seats ahead of a service.</p></div>
            <span class="coming-soon">Coming soon</span>
          </article>
          <article class="future-card">
            <div class="future-card-icon parking-icon" aria-hidden="true">P</div>
            <div><h3>Parking</h3><p>Plan your arrival and reserve a parking space.</p></div>
            <span class="coming-soon">Coming soon</span>
          </article>
        </div>
      </section>

      <section class="banner-section" aria-label="Goshen ministry banner">
        <img :src="banner" alt="Goshen Worldwide Ministries International order of service banner" />
      </section>

      <section id="contact" class="contact-section">
        <div class="contact-inner">
          <div class="contact-main">
            <p class="eyebrow eyebrow-light"><span></span> Your next step starts here</p>
            <h2>We can’t wait<br />to <em>welcome you.</em></h2>
            <p>Have a question, need prayer, or planning your first visit? Reach out — we’d love to hear from you.</p>
            <a class="button button-gold" href="tel:+254787711992">Get in touch <span aria-hidden="true">↗</span></a>
          </div>
          <div class="contact-details">
            <a class="contact-item" href="tel:+254787711992">
              <span class="contact-label">Give us a call</span>
              <strong>+254 787 711 992</strong>
              <span class="contact-arrow" aria-hidden="true">↗</span>
            </a>
            <a class="contact-item" href="mailto:benardotieno80@gmail.com">
              <span class="contact-label">Send us an email</span>
              <strong>benardotieno80@gmail.com</strong>
              <span class="contact-arrow" aria-hidden="true">↗</span>
            </a>
            <div class="contact-item social-item">
              <span class="contact-label">Find us on social</span>
              <div class="social-links" aria-label="Social media links coming soon">
                <span>Facebook</span>
                <span>TikTok</span>
                <span>YouTube</span>
                <span>Instagram</span>
              </div>
              <small>Social links coming soon</small>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <a class="footer-brand" href="#home">
        <img :src="emblem" alt="" />
        <span><strong>Goshen Worldwide Ministries</strong><small>International · The proof of Christ</small></span>
      </a>
      <p>© {{ new Date().getFullYear() }} Goshen Worldwide Ministries International</p>
      <a class="back-top" href="#home">Back to top ↑</a>
    </footer>
  </div>
</template>
