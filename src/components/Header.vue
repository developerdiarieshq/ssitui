<template>
  <header>
    <!-- Top bar: contacts on the left, quick links on the right -->
    <div class="top-utility-bar">
      <div class="container top-bar-inner">
        <div class="top-contacts">
          <span class="mails">
            <i class="fas fa-envelope" aria-hidden="true"></i>
            <a href="mailto:principal@saispurthi.ac.in">principal@saispurthi.ac.in</a>
            <span class="sep d-none d-lg-inline" aria-hidden="true">|</span>
            <a href="mailto:sssit.principal@gmail.com" class="d-none d-lg-inline-flex">sssit.principal@gmail.com</a>
          </span>
          <a href="tel:+919032956083"><i class="fas fa-phone" aria-hidden="true"></i>9032956083</a>
        </div>
        <nav class="top-links" aria-label="Quick links">
          <a href="#">NAAC</a>
          <a href="#">NIRF</a>
          <a href="#">IIQA</a>
          <a href="#">Gallery</a>
          <a href="#">Alumni</a>
          <router-link to="/contact">Contact</router-link>
          <router-link to="/greivence">Greivence</router-link>
        </nav>
      </div>
    </div>

    <!-- College masthead: logo, name and recognitions (follows the college's own letterhead) -->
    <div class="masthead">
      <div class="container masthead-grid">
        <router-link to="/" class="crest" aria-label="Sai Spurthi Institute of Technology, home">
          <img src="@/assets/header/college-logo.webp" alt="Sai Spurthi Institute of Technology logo" width="180" height="180" />
        </router-link>

        <div class="identity">
          <div class="college-name">Sai Spurthi Institute of Technology</div>
          <p class="line approvals">Approved by AICTE · Affiliated to JNTUH · Certified by ISO 9001:2015</p>
          <p class="line naac">
            <span class="naac-badge"><i class="fas fa-award" aria-hidden="true"></i>Accredited by NAAC with <strong>B++</strong></span>
            <span class="code-badge">EAPCET Code: <strong>SAIS</strong></span>
          </p>
        </div>

        <ul class="recognitions" aria-label="Approvals and recognitions">
          <li><img src="@/assets/header/iic.webp" alt="Institution's Innovation Council (Ministry of Education Initiative)" class="wide" /></li>
          <li><img src="@/assets/header/aicte.webp" alt="All India Council for Technical Education (AICTE)" /></li>
          <li><img src="@/assets/header/jntuh.webp" alt="Jawaharlal Nehru Technological University Hyderabad" /></li>
          <li><img src="@/assets/header/ugc.webp" alt="University Grants Commission" class="wide ugc" /></li>
          <li><img src="@/assets/header/iso.webp" alt="ISO 9001:2015 certified" /></li>
        </ul>
      </div>
      <div class="masthead-rule" aria-hidden="true"></div>
    </div>
  </header>
</template>

<script setup>
// Static content
</script>

<style scoped>
header {
  --navy: #1b1f6b;
  --red: #c8161d;
  --gold: #e0a526;
  --orange: #ff7701;
}

/* 🔹 Top bar (navy, matches the crest and the name) */
.top-utility-bar {
  background: var(--navy);
  font-size: 0.82rem;
}
.top-bar-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding-top: 0.3rem;
  padding-bottom: 0.3rem;
}
.top-contacts,
.top-links {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  column-gap: 1.1rem;
  row-gap: 0.15rem;
}
.top-utility-bar a {
  color: #fff;
  text-decoration: none;
  display: inline-flex;
  align-items: center;
}
.top-utility-bar a:hover,
.top-utility-bar a:focus-visible {
  color: #ffb066;
}
.top-contacts a { color: rgba(255, 255, 255, 0.85); }
.top-contacts i { color: var(--orange); margin-right: 0.4rem; font-size: 0.85em; }
.top-contacts .mails { display: inline-flex; align-items: center; }
.top-contacts .sep { margin: 0 0.55rem; color: rgba(255, 255, 255, 0.45); }

/* 🔹 Masthead */
.masthead {
  /* Soft letterhead tint: warm cream by the crest fading to a cool tint, with a faint dot texture */
  background:
    radial-gradient(rgba(27, 31, 107, 0.09) 1px, transparent 1.5px) 0 0 / 16px 16px,
    radial-gradient(ellipse at 6% 50%, rgba(255, 190, 50, 0.22), transparent 32%),
    linear-gradient(100deg, #fff1dc 0%, #fffaf2 35%, #fdfdff 55%, #e8ecf8 100%);
}
.masthead-grid {
  display: grid;
  grid-template-columns: auto 1fr;
  grid-template-areas:
    "crest identity"
    "crest recognitions";
  column-gap: 1.5rem;
  row-gap: 0.5rem;
  align-items: center;
  padding-top: 0.6rem;
  padding-bottom: 0.6rem;
}

.crest { grid-area: crest; display: block; }
.crest img {
  width: 165px;
  height: auto;
  display: block;
}

.identity { grid-area: identity; text-align: center; }
.college-name {
  font-family: 'Oswald', 'Arial Narrow', 'Roboto Condensed', Arial, sans-serif;
  font-weight: 700;
  font-size: clamp(1.6rem, 3.7vw, 3.5rem);
  line-height: 1.05;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  color: var(--navy);
  margin: 0 0 0.3rem;
}
.line {
  margin: 0;
  font-weight: 600;
  line-height: 1.4;
  color: #2a2f45;
  font-size: clamp(0.85rem, 1.2vw, 1.05rem);
}
/* NAAC accreditation: a red ribbon badge with the grade in gold */
.naac {
  margin-top: 0.35rem;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.4rem 0.6rem;
}
.naac-badge {
  position: relative;
  overflow: hidden;
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.28rem 0.55rem 0.28rem 0.95rem;
  border-radius: 999px;
  background: linear-gradient(90deg, #b3131a, #e0441b);
  color: #fff;
  font-weight: 700;
  letter-spacing: 0.02em;
  box-shadow: 0 2px 6px rgba(179, 19, 26, 0.25);
}
.naac-badge i { color: #ffd54a; }
.naac-badge strong {
  background: #ffd54a;
  color: var(--navy);
  padding: 0.05rem 0.5rem;
  border-radius: 999px;
  font-weight: 800;
}
/* EAPCET counselling code: navy outline badge with the code in orange */
.code-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.28rem 0.95rem;
  border-radius: 999px;
  border: 1.5px solid var(--navy);
  background: #fff;
  color: var(--navy);
  font-weight: 700;
  letter-spacing: 0.02em;
}
.code-badge strong { color: var(--orange); font-weight: 800; letter-spacing: 0.06em; }

/* Recognition logos spread across the full width, separated by thin vertical rules */
.recognitions {
  grid-area: recognitions;
  list-style: none;
  margin: 0;
  padding: 0.25rem 0.5rem;
  display: flex;
  align-items: center;
  background: #fff;
  border: 1px solid #eadfce;
  border-radius: 12px;
  box-shadow: 0 1px 3px rgba(27, 31, 107, 0.06);
}
.recognitions li {
  flex: 1 1 auto;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0.2rem 0.75rem;
  min-height: 80px;
}
.recognitions li + li { border-left: 1px solid #d8c3ad; }
.recognitions img {
  height: 76px;
  width: auto;
  max-width: 100%;
  object-fit: contain;
}
.recognitions img.wide { height: 60px; }
.recognitions img.ugc { height: 50px; }

/* Navy and gold double rule under the masthead */
.masthead-rule {
  height: 6px;
  background:
    linear-gradient(var(--navy), var(--navy)) top / 100% 3px no-repeat,
    linear-gradient(var(--gold), var(--gold)) bottom / 100% 2px no-repeat;
}

/* Tablets: smaller crest and logos */
@media (max-width: 991.98px) {
  .crest img { width: 125px; }
  .masthead-grid { column-gap: 1rem; }
  .recognitions li { padding: 0.15rem 0.4rem; min-height: 56px; }
  .recognitions img { height: 52px; }
  .recognitions img.wide { height: 42px; }
  .recognitions img.ugc { height: 34px; }
}

/* Phones: crest beside the name, only what matters, logos in one row underneath */
@media (max-width: 767.98px) {
  .top-contacts { display: none; }
  .top-bar-inner { justify-content: center; }
  .top-links { justify-content: center; column-gap: 0.9rem; }

  .masthead-grid {
    grid-template-columns: auto 1fr;
    grid-template-areas: "crest identity" "recognitions recognitions";
    column-gap: 0.75rem;
    row-gap: 0.5rem;
    padding-top: 0.6rem;
    padding-bottom: 0.6rem;
  }
  .crest img { width: 72px; }
  .identity { text-align: left; }
  .college-name { font-size: 1.3rem; letter-spacing: 0.01em; margin-bottom: 0.2rem; }
  .approvals { display: none; }        /* the logo row below already shows these */
  .naac { font-size: 0.72rem; margin-top: 0.2rem; justify-content: flex-start; gap: 0.3rem; }
  .code-badge { padding: 0.15rem 0.6rem; gap: 0.3rem; }
  .naac-badge { padding: 0.2rem 0.4rem 0.2rem 0.7rem; gap: 0.35rem; }
  .recognitions { padding: 0.3rem 0.25rem; border-radius: 10px; }
  .recognitions li { padding: 0 0.2rem; min-height: 0; }
  .recognitions li + li { border-left: 0; }
  .recognitions img { height: 34px; }
  .recognitions img.wide { height: 28px; }
  .recognitions img.ugc { height: 22px; }
}

/* 🔹 Recognition logos zoom in a little on hover (the college crest stays still) */
.recognitions img { transition: transform 0.25s ease; }
.recognitions li:hover img { transform: scale(1.12); }

@media (prefers-reduced-motion: reduce) {
  .recognitions img { transition: none; }
}
</style>
