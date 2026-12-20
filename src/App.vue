<script setup lang="ts">
import { ref } from 'vue'

const videoUrl = ref('/videos/bodaLiaRuben.mp4')

const links = {
  location: 'https://www.google.com/maps/place/Restaurante+Barceloneta/@41.3758687,2.1869379,19z/data=!3m1!4b1!4m6!3m5!1s0x12a4a3ab864bf7eb:0x27a94cb1cebcce32!8m2!3d41.3758677!4d2.1875816!16s%2Fg%2F113fbdbx8?entry=ttu&g_ep=EgoyMDI2MTIxNi4wIKXMDSoASAFQAw%3D%3D',

  ruben: 'https://docs.google.com/spreadsheets/d/1KdLL31Np5pGhqoUujigrCqm9S_SykHoIxYVBKS4LakI/edit?gid=0#gid=0',

  lia: 'https://docs.google.com/spreadsheets/d/1KdLL31Np5pGhqoUujigrCqm9S_SykHoIxYVBKS4LakI/edit?gid=440371775#gid=440371775'
}
</script>

<template>
  <main class="invitation">
    <div class="top-rule" aria-hidden="true"></div>

    <header class="hero">
      <p class="eyebrow">NOS CASAMOS</p>
      <h1>Morelia <span class="ampersand">&</span> Rubén</h1>
      <div class="ornament" aria-hidden="true"><span></span><i>✧</i><span></span></div>
      <p class="date-line">Sábado, 3 de abril de 2027</p>
    </header>

    <section class="invitation-section" aria-label="Nuestra invitación">
      <p class="eyebrow section-eyebrow">NUESTRA INVITACIÓN</p>

      <div class="video-card">
        <video
          v-if="videoUrl"
          class="invitation-video"
          :src="videoUrl"
          poster="/videos/bodaLiaRuben-poster.jpg"
          controls
          playsinline
          preload="metadata"
        />
        <div v-else class="video-placeholder">
          <div class="botanical botanical-top-left" aria-hidden="true">❧</div>
          <div class="botanical botanical-top-right" aria-hidden="true">❧</div>
          <div class="envelope" aria-hidden="true">
            <div class="envelope-flap"></div>
            <span class="envelope-names">Morelia <small>&</small> Rubén</span>
            <span class="wax-seal">✧</span>
          </div>
          <div class="botanical botanical-bottom-left" aria-hidden="true">❧</div>
          <div class="botanical botanical-bottom-right" aria-hidden="true">❧</div>
          <p class="video-hint">Aquí irá vuestro vídeo</p>
        </div>
      </div>
      <p class="video-caption">Una invitación hecha con mucho cariño</p>
    </section>

    <section class="details" aria-label="Fecha y hora">
      <div class="detail">
        <p class="eyebrow">FECHA</p>
        <p class="detail-value">3 de abril de 2027</p>
        <span class="detail-note">sábado</span>
      </div>
      <span class="detail-divider" aria-hidden="true"></span>
      <div class="detail">
        <p class="eyebrow">HORA</p>
        <p class="detail-value">14:00 h</p>
        <span class="detail-note">Barcelona</span>
      </div>
    </section>

    <section class="actions" aria-label="Información y confirmación">
      <p class="eyebrow actions-eyebrow">NOS ENCANTARÍA CONTAR CONTIGO</p>

      <a
        class="action-button action-location"
        :href="links.location"
        target="_blank"
        rel="noopener noreferrer"
      >
        <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
          <path d="M20 10.1c0 5.2-8 11.4-8 11.4S4 15.3 4 10.1a8 8 0 1 1 16 0Z" />
          <circle cx="12" cy="10" r="2.6" />
        </svg>
        <span>Cómo llegar</span>
      </a>

      <p class="confirm-intro">Si no lo hiciste ya, confirma tu asistencia por favor</p>
      <div class="confirm-buttons">
        <a
          class="action-button action-confirm"
          :href="links.ruben"
          target="_blank"
          rel="noopener noreferrer"
        >
          <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <path d="M4 6.5h16v12H4z" />
            <path d="m4.5 7 7.5 6 7.5-6" />
            <path d="M8 3.8h8" />
          </svg>
          <span>Invitados de Rubén</span>
        </a>
        <a
          class="action-button action-confirm"
          :href="links.lia"
          target="_blank"
          rel="noopener noreferrer"
        >
          <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <path d="M4 6.5h16v12H4z" />
            <path d="m4.5 7 7.5 6 7.5-6" />
            <path d="M8 3.8h8" />
          </svg>
          <span>Invitados de Morelia</span>
        </a>
      </div>
      <p class="actions-note">Gracias por asistir a este día tan especial.</p>
    </section>

    <footer class="footer">
      <p class="monogram">M <span>&</span> R</p>
      <div class="ornament footer-ornament" aria-hidden="true"><span></span><i>✧</i><span></span></div>
      <p class="footer-date">III · IV · MMXXVII</p>
    </footer>
  </main>
</template>

<style scoped>
.invitation {
  position: relative;
  min-height: 100vh;
  overflow: hidden;
  padding: 58px 24px 44px;
  background:
    radial-gradient(ellipse at 50% 40%, rgba(255,255,255,.55), transparent 58%),
    #f8f5ed;
  color: #766657;
  text-align: center;
}
.top-rule {
  position: absolute;
  top: 7px;
  left: 0;
  width: 100%;
  height: 1px;
  background: rgba(157, 137, 111, .22);
}
.hero { margin: 0 auto; }
.eyebrow {
  margin: 0;
  color: #a99a88;
  font-family: 'Montserrat', sans-serif;
  font-size: 8px;
  font-weight: 500;
  letter-spacing: .34em;
}
.hero h1 {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin: 20px 0 0;
  color: #69594c;
  font-size: clamp(48px, 6vw, 66px);
  font-weight: 300;
  line-height: .83;
  letter-spacing: -.035em;
}
.ampersand {
  margin: 12px 0 13px;
  color: #b7a58d;
  font-size: .43em;
  font-style: italic;
  line-height: 1;
}
.ornament {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 9px;
  margin: 29px auto 22px;
  color: #b6a58e;
}
.ornament span { width: 43px; height: 1px; background: #d9cdbb; }
.ornament i { font-size: 12px; font-style: normal; }
.date-line {
  margin: 0;
  color: #a09180;
  font-size: 15px;
  font-style: italic;
}
.invitation-section { margin: 44px auto 0; }
.section-eyebrow { margin-bottom: 15px; }
.video-card {
  position: relative;
  width: min(100%, 300px);
  margin: 0 auto;
  padding: 7px;
  border: 1px solid #e6ddce;
  background: rgba(255,255,255,.7);
  box-shadow: 0 8px 20px rgba(89, 72, 53, .07);
}
.video-placeholder, .invitation-video {
  display: block;
  width: 100%;
  aspect-ratio: 9 / 16;
  object-fit: cover;
}
.invitation-video:fullscreen,
.invitation-video:-webkit-full-screen {
  width: 100vw;
  height: 100vh;
  aspect-ratio: auto;
  object-fit: contain;
  background: #000;
}
.video-placeholder {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background:
    radial-gradient(ellipse at center, rgba(255,255,255,.9), transparent 65%),
    linear-gradient(145deg, #f3eadb, #fffdf6 48%, #eee4d4);
}
.envelope {
  position: relative;
  display: grid;
  place-items: center;
  width: 76%;
  height: 31%;
  border: 1px solid #cbbba3;
  background: rgba(255, 253, 247, .82);
  box-shadow: 0 8px 16px rgba(104, 81, 56, .08);
}
.envelope::before, .envelope::after {
  position: absolute;
  inset: 0;
  content: '';
  pointer-events: none;
}
.envelope::before {
  background: linear-gradient(145deg, transparent 49.7%, #d2c2aa 50%, transparent 50.7%),
              linear-gradient(35deg, transparent 49.7%, #d2c2aa 50%, transparent 50.7%);
}
.envelope::after {
  top: 0;
  left: 0;
  width: 100%;
  height: 52%;
  border-bottom: 1px solid #d2c2aa;
  clip-path: polygon(0 0, 100% 0, 50% 100%);
  background: rgba(249, 244, 234, .8);
}
.envelope-flap { display: none; }
.envelope-names {
  z-index: 1;
  color: #796957;
  font-size: clamp(15px, 2vw, 20px);
  font-style: italic;
}
.envelope-names small { color: #b49b77; font-size: .75em; }
.wax-seal {
  position: absolute;
  z-index: 2;
  bottom: 34%;
  left: 50%;
  display: grid;
  width: 23px;
  height: 23px;
  place-items: center;
  transform: translateX(-50%);
  border-radius: 50%;
  background: #b58b51;
  color: #fff7e8;
  font-size: 12px;
}
.botanical {
  position: absolute;
  color: #9d8a70;
  font-size: 58px;
  line-height: 1;
  opacity: .7;
}
.botanical-top-left { top: 4px; left: 4px; transform: rotate(-35deg); }
.botanical-top-right { top: 4px; right: 4px; transform: scaleX(-1) rotate(-35deg); }
.botanical-bottom-left { bottom: 4px; left: 4px; transform: rotate(35deg); }
.botanical-bottom-right { right: 4px; bottom: 4px; transform: scaleX(-1) rotate(35deg); }
.video-hint {
  position: absolute;
  bottom: 13px;
  margin: 0;
  color: #aa9a86;
  font-family: 'Montserrat', sans-serif;
  font-size: 8px;
  letter-spacing: .12em;
  text-transform: uppercase;
}
.video-caption {
  margin: 12px 0 0;
  color: #a99a88;
  font-size: 11px;
  font-style: italic;
}
.details {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 35px;
  margin: 53px auto 0;
}
.detail { min-width: 125px; }
.detail-value { margin: 10px 0 1px; color: #78695a; font-size: 17px; }
.detail-note { color: #a99a88; font-size: 12px; font-style: italic; }
.detail-divider { width: 1px; height: 42px; background: #e0d7c9; }
.actions { width: min(100%, 510px); margin: 52px auto 0; }
.actions-eyebrow { margin-bottom: 20px; }
.action-button {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  min-height: 52px;
  padding: 13px 42px;
  border: 1px solid #cbb99f;
  border-radius: 2px;
  color: #75614e;
  background: rgba(255, 253, 248, .58);
  text-decoration: none;
  font-family: 'Montserrat', sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: .13em;
  transition: background .2s ease, border-color .2s ease, transform .2s ease, box-shadow .2s ease;
}
.action-button:hover {
  transform: translateY(-2px);
  border-color: #aa8d68;
  background: #fffdf8;
  box-shadow: 0 7px 18px rgba(100, 79, 56, .08);
}
.action-button:focus-visible { outline: 2px solid #9b7b55; outline-offset: 4px; }
.action-button svg {
  width: 17px;
  height: 17px;
  flex: 0 0 auto;
  stroke: #a98a63;
  stroke-width: 1.45;
  stroke-linecap: round;
  stroke-linejoin: round;
}
.action-location { width: min(100%, 310px); margin: 0 auto 25px; }
.confirm-intro { margin: 0 0 13px; color: #8e7c68; font-size: 16px; font-style: italic; }
.confirm-buttons { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
.action-confirm {
  width: 100%;
  min-width: 0;
  justify-self: stretch;
  padding-inline: 25px;
  font-size: 9px;
  letter-spacing: .09em;
}
.actions-note { margin: 17px 0 0; color: #a99a88; font-size: 12px; font-style: italic; }
.footer { margin: 60px auto 0; }
.monogram { margin: 0; color: #b3a28b; font-size: 15px; font-style: italic; letter-spacing: .35em; }
.monogram span { padding: 0 4px; font-size: 11px; }
.footer-ornament { margin: 13px auto 8px; }
.footer-ornament span { width: 25px; }
.footer-ornament i { font-size: 9px; }
.footer-date { margin: 0; color: #b1a28f; font-family: 'Montserrat', sans-serif; font-size: 7px; letter-spacing: .25em; }

@media (max-width: 520px) {
  .invitation { padding: 42px 19px 34px; }
  .hero h1 { font-size: 54px; }
  .invitation-section { margin-top: 37px; }
  .video-card { width: min(72vw, 270px); }
  .details { gap: 18px; margin-top: 40px; }
  .detail { min-width: 112px; }
  .actions { margin-top: 43px; }
  .confirm-buttons { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 8px; }
  .action-confirm { gap: 6px; padding-inline: 8px; font-size: 8px; letter-spacing: .04em; }
  .action-confirm svg { width: 14px; height: 14px; }
  .footer { margin-top: 45px; }
}
</style>
