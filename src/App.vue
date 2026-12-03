<script setup>
import { onMounted, onUnmounted, ref, watch } from 'vue';
import {
  createUserWithEmailAndPassword,
  onAuthStateChanged,
  signInWithEmailAndPassword,
  signOut
} from 'firebase/auth';
import {
  collection,
  doc,
  getDoc,
  onSnapshot,
  runTransaction,
  serverTimestamp
} from 'firebase/firestore';
import { auth, db, firebaseConfigured, universityEmailDomain } from './firebase';

const currentUser = ref(null);
const authLoading = ref(true);
const submitting = ref(false);
const mode = ref('login');
const email = ref('');
const password = ref('');
const events = ref([]);
const eventsLoading = ref(false);
const authError = ref('');
const eventError = ref('');
const notice = ref('');

let unsubscribeAuth;

const isUniversityStudent = (user) =>
  user?.email?.toLowerCase().endsWith(`@${universityEmailDomain}`) ?? false;

function messageFor(error) {
  const messages = {
    'auth/email-already-in-use': 'Cette adresse e-mail possède déjà un compte.',
    'auth/invalid-credential': 'Adresse e-mail ou mot de passe incorrect.',
    'auth/invalid-email': 'Veuillez saisir une adresse e-mail valide.',
    'auth/weak-password': 'Le mot de passe doit contenir au moins 6 caractères.',
    'auth/too-many-requests': 'Trop de tentatives. Veuillez réessayer plus tard.',
    'auth/network-request-failed': 'Connexion impossible. Vérifiez votre réseau.'
  };
  return messages[error?.code] || error?.message || 'Une erreur est survenue. Veuillez réessayer.';
}

function formatDate(value) {
  if (!value) return 'Date à confirmer';
  const date = typeof value.toDate === 'function' ? value.toDate() : new Date(value);
  if (Number.isNaN(date.getTime())) return 'Date à confirmer';
  return new Intl.DateTimeFormat('fr-FR', {
    day: 'numeric',
    month: 'long',
    year: 'numeric'
  }).format(date);
}

watch(
  currentUser,
  (user, _previousUser, onCleanup) => {
    events.value = [];
    eventError.value = '';
    if (!db || !isUniversityStudent(user)) {
      eventsLoading.value = false;
      return;
    }

    eventsLoading.value = true;
    let active = true;
    const unsubscribe = onSnapshot(
      collection(db, 'events'),
      (snapshot) => {
        const eventRows = snapshot.docs.map((eventDoc) => ({
          id: eventDoc.id,
          ...eventDoc.data(),
          myVote: null
        }));
        events.value = eventRows;
        eventsLoading.value = false;

        Promise.all(
          eventRows.map(async (event) => {
            const voteSnapshot = await getDoc(doc(db, 'events', event.id, 'votes', user.uid));
            return [event.id, voteSnapshot.exists() ? voteSnapshot.data().vote : null];
          })
        )
          .then((votes) => {
            if (!active) return;
            const voteByEvent = new Map(votes);
            events.value = events.value.map((event) => ({
              ...event,
              myVote: voteByEvent.get(event.id) || null
            }));
          })
          .catch((error) => {
            if (active) eventError.value = messageFor(error);
          });
      },
      (error) => {
        eventsLoading.value = false;
        eventError.value = messageFor(error);
      }
    );

    onCleanup(() => {
      active = false;
      unsubscribe();
    });
  },
  { immediate: true }
);

onMounted(() => {
  if (!auth) {
    authLoading.value = false;
    return;
  }
  unsubscribeAuth = onAuthStateChanged(
    auth,
    (user) => {
      currentUser.value = user;
      authLoading.value = false;
      authError.value = '';
    },
    (error) => {
      authLoading.value = false;
      authError.value = messageFor(error);
    }
  );
});

onUnmounted(() => unsubscribeAuth?.());

async function submitAuth() {
  authError.value = '';
  notice.value = '';
  const normalizedEmail = email.value.trim().toLowerCase();
  if (!normalizedEmail.endsWith(`@${universityEmailDomain}`)) {
    authError.value = `Utilisez votre adresse e-mail universitaire (@${universityEmailDomain}).`;
    return;
  }

  submitting.value = true;
  try {
    if (mode.value === 'signup') {
      await createUserWithEmailAndPassword(auth, normalizedEmail, password.value);
      notice.value = 'Compte créé. Bienvenue dans la communauté !';
    } else {
      await signInWithEmailAndPassword(auth, normalizedEmail, password.value);
    }
  } catch (error) {
    authError.value = messageFor(error);
  } finally {
    submitting.value = false;
  }
}

async function handleSignOut() {
  authError.value = '';
  try {
    await signOut(auth);
  } catch (error) {
    authError.value = messageFor(error);
  }
}

async function castVote(event, choice) {
  if (!currentUser.value || event.myVote || !db) return;
  eventError.value = '';
  try {
    await runTransaction(db, async (transaction) => {
      const eventRef = doc(db, 'events', event.id);
      const voteRef = doc(db, 'events', event.id, 'votes', currentUser.value.uid);
      const [eventSnapshot, voteSnapshot] = await Promise.all([
        transaction.get(eventRef),
        transaction.get(voteRef)
      ]);
      if (!eventSnapshot.exists()) throw new Error('Cet événement n’est plus disponible.');
      if (voteSnapshot.exists()) throw new Error('Vous avez déjà voté pour cet événement.');

      const field = choice === 'yes' ? 'yesVotes' : 'noVotes';
      transaction.set(voteRef, {
        eventId: event.id,
        userId: currentUser.value.uid,
        vote: choice,
        createdAt: serverTimestamp()
      });
      transaction.update(eventRef, {
        [field]: (eventSnapshot.data()[field] || 0) + 1
      });
    });
  } catch (error) {
    eventError.value = messageFor(error);
  }
}

const totalVotes = (event) => (event.yesVotes || 0) + (event.noVotes || 0);
</script>

<template>
  <div class="page-shell">
    <header class="topbar">
      <a class="brand" href="#" aria-label="UM6P Voix, accueil">
        <span class="brand-mark" aria-hidden="true">U</span>
        <span>UM6P<span class="brand-light">VOIX</span></span>
      </a>
      <div v-if="currentUser && isUniversityStudent(currentUser)" class="account">
        <span class="account-avatar" aria-hidden="true">{{ currentUser.email?.[0]?.toUpperCase() }}</span>
        <span class="account-email">{{ currentUser.email }}</span>
        <button class="signout-button" type="button" @click="handleSignOut">Déconnexion</button>
      </div>
      <span v-else class="campus-label"><span class="online-dot"></span> Communauté étudiante</span>
    </header>

    <main>
      <section class="hero">
        <div class="hero-copy">
          <p class="eyebrow"><span class="eyebrow-line"></span> LA VIE DU CAMPUS, ENSEMBLE</p>
          <h1>Votre voix fait<br />bouger <span>le campus.</span></h1>
          <p class="hero-description">
            Participez aux décisions qui comptent. Découvrez les prochains événements et faites entendre votre choix.
          </p>
          <div class="hero-note">
            <span class="note-icon" aria-hidden="true">✳</span>
            <span>Un étudiant, une voix pour chaque événement.</span>
          </div>
        </div>
        <div class="hero-visual" aria-hidden="true">
          <div class="visual-orbit orbit-one"></div>
          <div class="visual-orbit orbit-two"></div>
          <div class="visual-ballot">
            <span class="ballot-check">✓</span>
            <span class="ballot-line ballot-line-one"></span>
            <span class="ballot-line ballot-line-two"></span>
            <span class="ballot-line ballot-line-three"></span>
          </div>
          <span class="visual-spark spark-one">✦</span>
          <span class="visual-spark spark-two">✳</span>
          <span class="visual-pill">YOUR VOICE MATTERS</span>
        </div>
      </section>

      <section v-if="!firebaseConfigured" class="setup-panel" role="status">
        <span class="setup-icon" aria-hidden="true">i</span>
        <div>
          <h2>Firebase n’est pas encore configuré</h2>
          <p>Copiez <code>.env.example</code> vers <code>.env</code>, puis ajoutez les clés de votre projet Firebase. Consultez le README pour les étapes de configuration et de déploiement.</p>
        </div>
      </section>

      <section v-else-if="authLoading" class="state-panel" aria-live="polite">
        <span class="spinner" aria-hidden="true"></span>
        <p>Connexion à votre espace étudiant…</p>
      </section>

      <section v-else-if="!currentUser || !isUniversityStudent(currentUser)" class="auth-layout">
        <div class="auth-intro">
          <p class="eyebrow">VOTRE CAMPUS, VOTRE CHOIX</p>
          <h2>Bienvenue dans la conversation.</h2>
          <p>Connectez-vous avec votre adresse universitaire pour consulter les événements et voter.</p>
          <div class="trust-note"><span aria-hidden="true">✓</span> Réservé aux étudiants de l’UM6P</div>
        </div>

        <div class="auth-card">
          <div class="auth-tabs" role="tablist" aria-label="Connexion ou inscription">
            <button
              type="button"
              role="tab"
              :aria-selected="mode === 'login'"
              :class="{ active: mode === 'login' }"
              @click="mode = 'login'; authError = ''; notice = ''"
            >Connexion</button>
            <button
              type="button"
              role="tab"
              :aria-selected="mode === 'signup'"
              :class="{ active: mode === 'signup' }"
              @click="mode = 'signup'; authError = ''; notice = ''"
            >Créer un compte</button>
          </div>
          <h2>{{ mode === 'login' ? 'Content de vous revoir.' : 'Rejoignez la communauté.' }}</h2>
          <p class="auth-hint">{{ mode === 'login' ? 'Connectez-vous pour retrouver les votes en cours.' : 'Créez votre compte étudiant en quelques secondes.' }}</p>
          <form class="auth-form" @submit.prevent="submitAuth">
            <label for="email">Adresse e-mail universitaire</label>
            <div class="input-wrap">
              <span aria-hidden="true">@</span>
              <input id="email" v-model="email" autocomplete="email" type="email" :placeholder="`prenom.nom@${universityEmailDomain}`" required />
            </div>
            <label for="password">Mot de passe</label>
            <input id="password" v-model="password" :autocomplete="mode === 'signup' ? 'new-password' : 'current-password'" type="password" minlength="6" placeholder="6 caractères minimum" required />
            <p v-if="authError" class="feedback error" role="alert">{{ authError }}</p>
            <p v-if="notice" class="feedback success" role="status">{{ notice }}</p>
            <button class="primary-button full-button" type="submit" :disabled="submitting">
              {{ submitting ? 'Patientez…' : mode === 'login' ? 'Se connecter' : 'Créer mon compte' }}
              <span v-if="!submitting" aria-hidden="true">→</span>
            </button>
          </form>
          <p class="domain-note">Accès réservé aux adresses <strong>@{{ universityEmailDomain }}</strong></p>
        </div>
      </section>

      <section v-else class="events-section" aria-labelledby="events-title">
        <p v-if="notice" class="feedback success" role="status">{{ notice }}</p>
        <div class="section-heading">
          <div>
            <p class="eyebrow">À VOUS DE CHOISIR</p>
            <h2 id="events-title">Les prochains rendez-vous<span class="heading-period">.</span></h2>
            <p class="section-description">Chaque vote compte. Le vôtre aussi.</p>
          </div>
          <div class="live-badge"><span class="online-dot"></span> Votes en direct</div>
        </div>

        <p v-if="eventError" class="feedback error event-feedback" role="alert">{{ eventError }}</p>
        <div v-if="eventsLoading" class="state-panel events-loading" aria-live="polite">
          <span class="spinner" aria-hidden="true"></span><p>Chargement des événements…</p>
        </div>
        <div v-else-if="events.length" class="event-grid">
          <article v-for="(event, index) in events" :key="event.id" class="event-card" :class="`event-card-${index % 3}`">
            <img v-if="event.img" class="event-image" :src="event.img" alt="" loading="lazy" decoding="async" />
            <div class="event-card-top">
              <span class="event-category"><span class="category-dot"></span> ÉVÉNEMENT CAMPUS</span>
              <span class="event-date"><span aria-hidden="true">▦</span> {{ formatDate(event.date) }}</span>
            </div>
            <h3>{{ event.title || 'Événement sans titre' }}</h3>
            <p class="event-description">{{ event.description || 'Les détails de cet événement seront bientôt disponibles.' }}</p>
            <span v-if="event.isFree !== undefined" class="event-price">
              {{ event.isFree ? 'Entrée gratuite' : event.Price != null ? `${event.Price} DH` : 'Entrée payante' }}
            </span>

            <div class="vote-results" :aria-label="`${event.yesVotes || 0} votes Yes, ${event.noVotes || 0} votes No`">
              <div class="results-label"><span>RÉSULTATS</span><span>{{ totalVotes(event) }} vote{{ totalVotes(event) === 1 ? '' : 's' }}</span></div>
              <div class="result-bar" aria-hidden="true">
                <span class="yes-bar" :style="{ width: `${totalVotes(event) ? (event.yesVotes || 0) / totalVotes(event) * 100 : 50}%` }"></span>
                <span class="no-bar" :style="{ width: `${totalVotes(event) ? (event.noVotes || 0) / totalVotes(event) * 100 : 50}%` }"></span>
              </div>
              <div class="result-counts">
                <span><i class="result-dot yes-dot"></i><strong>Yes</strong> {{ event.yesVotes || 0 }}</span>
                <span><i class="result-dot no-dot"></i><strong>No</strong> {{ event.noVotes || 0 }}</span>
              </div>
            </div>

            <div v-if="event.myVote" class="voted-state" role="status">
              <span aria-hidden="true">✓</span> Votre choix : <strong>{{ event.myVote === 'yes' ? 'Yes' : 'No' }}</strong>
            </div>
            <div v-else class="vote-actions" :aria-label="`Voter pour ${event.title}`">
              <button class="vote-button vote-yes" type="button" @click="castVote(event, 'yes')">
                Yes <span aria-hidden="true">↗</span>
              </button>
              <button class="vote-button vote-no" type="button" @click="castVote(event, 'no')">
                No <span aria-hidden="true">↗</span>
              </button>
            </div>
          </article>
        </div>
        <div v-else class="empty-state">
          <span class="empty-icon" aria-hidden="true">✳</span>
          <h3>La suite s’écrit bientôt.</h3>
          <p>Aucun événement à voter pour le moment. Revenez bientôt découvrir les prochaines propositions.</p>
        </div>
      </section>
    </main>

    <footer class="footer">
      <a class="footer-brand" href="#" aria-label="UM6P Voix, accueil"><span class="brand-mark small-mark">U</span> UM6P VOIX</a>
      <span>Fait pour la communauté, avec la communauté.</span>
      <span class="footer-year">© UM6P</span>
    </footer>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap');

:root {
  font-family: 'DM Sans', sans-serif;
  color: #172f32;
  background: #f5f8f6;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-weight: 400;
  font-optical-sizing: auto;
  font-size: 15px;
  font-feature-settings: 'ss01' on;
}

* { box-sizing: border-box; }
body { min-width: 320px; min-height: 100vh; margin: 0; background: #f5f8f6; }
button, input { font: inherit; }
button { cursor: pointer; }
button:focus-visible, a:focus-visible, input:focus-visible { outline: 3px solid #eea64a; outline-offset: 3px; }
.page-shell { width: min(1120px, calc(100% - 64px)); margin: 0 auto; }
.topbar { height: 82px; display: flex; align-items: center; justify-content: space-between; border-bottom: 1px solid #e6ece8; }
.brand, .footer-brand { display: inline-flex; align-items: center; gap: 10px; color: #193436; font-family: Manrope, sans-serif; font-size: 1.05rem; font-weight: 800; letter-spacing: -.055em; text-decoration: none; }
.brand-light { margin-left: 4px; color: #55816d; font-weight: 500; letter-spacing: .12em; }
.brand-mark { width: 31px; height: 31px; display: grid; place-items: center; border-radius: 10px 10px 10px 3px; background: #1d4944; color: #f6c26c; font-family: Manrope, sans-serif; font-size: 1.05rem; font-weight: 800; }
.campus-label, .account { display: flex; align-items: center; gap: 9px; color: #637674; font-size: .79rem; }
.online-dot { width: 7px; height: 7px; flex: 0 0 7px; border-radius: 50%; background: #54a981; box-shadow: 0 0 0 3px #e1f0e7; }
.account { gap: 11px; }
.account-avatar { width: 31px; height: 31px; display: grid; place-items: center; border-radius: 50%; background: #dcece3; color: #23614b; font-weight: 700; }
.account-email { max-width: 230px; overflow: hidden; color: #48605d; text-overflow: ellipsis; white-space: nowrap; }
.signout-button, .text-button { padding: 8px 10px; border: 0; background: transparent; color: #477364; font-size: .8rem; font-weight: 700; }
.signout-button:hover, .text-button:hover { color: #153f36; text-decoration: underline; }
.hero { position: relative; min-height: 351px; display: flex; align-items: center; justify-content: space-between; overflow: hidden; margin-top: 29px; padding: 46px 65px; border-radius: 22px; background: #173c38; color: white; }
.hero::before { position: absolute; inset: 0; background: radial-gradient(ellipse at 75% 20%, rgba(147, 177, 119, .16), transparent 34%), radial-gradient(ellipse at 0% 100%, rgba(58, 112, 93, .3), transparent 55%); content: ''; pointer-events: none; }
.hero-copy { position: relative; z-index: 1; width: min(570px, 67%); }
.eyebrow { margin: 0 0 12px; color: #729881; font-size: .66rem; font-weight: 700; letter-spacing: .17em; }
.hero .eyebrow { display: flex; align-items: center; gap: 10px; margin-bottom: 17px; color: #c4d6c1; }
.eyebrow-line { width: 19px; height: 1px; background: #e7bd72; }
h1, h2, h3, p { margin-top: 0; }
.hero h1 { margin-bottom: 15px; font-family: Manrope, sans-serif; font-size: clamp(2.5rem, 5vw, 3.75rem); font-weight: 700; letter-spacing: -.065em; line-height: 1.06; }
.hero h1 span { color: #e4bb72; }
.hero-description { max-width: 460px; margin-bottom: 20px; color: #d0ded8; font-size: .91rem; line-height: 1.65; }
.hero-note { display: inline-flex; align-items: center; gap: 9px; padding: 9px 12px; border: 1px solid rgba(222, 237, 221, .17); border-radius: 8px; background: rgba(235, 248, 231, .07); color: #e7ede5; font-size: .72rem; }
.note-icon { color: #e7bd72; font-size: 1rem; }
.hero-visual { position: relative; width: 285px; height: 247px; flex: 0 0 285px; margin-right: 13px; }
.visual-orbit { position: absolute; top: 16px; left: 18px; width: 222px; height: 197px; border: 1px solid rgba(199, 222, 190, .16); border-radius: 50%; transform: rotate(-24deg); }
.orbit-two { top: 37px; left: 2px; width: 255px; height: 158px; border-color: rgba(199, 222, 190, .11); transform: rotate(38deg); }
.visual-ballot { position: absolute; top: 48px; left: 76px; width: 115px; height: 147px; padding: 19px 15px; border: 1px solid rgba(255,255,255,.55); border-radius: 13px; background: linear-gradient(145deg, #f8f5e9, #e6eddb); box-shadow: 16px 21px 35px rgba(8, 24, 21, .3); transform: rotate(8deg); }
.visual-ballot::before { position: absolute; top: -12px; left: 38px; width: 39px; height: 14px; border: 1px solid rgba(255,255,255,.52); border-radius: 5px 5px 0 0; background: #b6c8ae; content: ''; }
.ballot-check { width: 42px; height: 42px; display: grid; place-items: center; margin: 0 auto 15px; border: 1px solid #c8d6bc; border-radius: 50%; background: #e0ead9; color: #32745c; font-size: 1.5rem; font-weight: 700; }
.ballot-line { height: 5px; display: block; margin: 0 0 8px; border-radius: 8px; background: #cad5c5; }
.ballot-line-one { width: 72%; }
.ballot-line-two { width: 91%; }
.ballot-line-three { width: 58%; }
.visual-spark { position: absolute; color: #e8c67d; }
.spark-one { top: 29px; right: 36px; font-size: 1.3rem; }
.spark-two { bottom: 30px; left: 27px; color: #c7d7b6; font-size: 1.1rem; }
.visual-pill { position: absolute; right: -10px; bottom: 19px; padding: 8px 11px; border: 1px solid rgba(234, 239, 218, .24); border-radius: 99px; background: #34594c; color: #e6e9d8; font-size: .52rem; font-weight: 700; letter-spacing: .12em; transform: rotate(-5deg); }
.setup-panel, .state-panel { display: flex; align-items: center; gap: 16px; margin: 30px 0; padding: 23px 25px; border: 1px solid #e1e9e3; border-radius: 14px; background: #fff; }
.setup-icon { width: 28px; height: 28px; flex: 0 0 28px; display: grid; place-items: center; border-radius: 50%; background: #edf3ee; color: #477364; font-family: Georgia, serif; font-weight: 700; }
.setup-panel h2 { margin: 0 0 5px; font-size: 1rem; }
.setup-panel p, .state-panel p { margin: 0; color: #667976; font-size: .83rem; line-height: 1.6; }
.setup-panel code { padding: 2px 5px; border-radius: 4px; background: #eef4ef; color: #365b4c; font-size: .78rem; }
.state-panel { min-height: 84px; justify-content: center; color: #637674; }
.spinner { width: 19px; height: 19px; border: 2px solid #dfe9e2; border-top-color: #34745d; border-radius: 50%; animation: spin .75s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }
.auth-layout { display: grid; grid-template-columns: minmax(0, 1fr) minmax(320px, .75fr); align-items: center; gap: 72px; padding: 60px 75px 65px; }
.auth-intro { max-width: 410px; }
.auth-intro h2 { margin-bottom: 13px; font-family: Manrope, sans-serif; font-size: 2rem; letter-spacing: -.055em; line-height: 1.2; }
.auth-intro > p:not(.eyebrow) { color: #687b77; font-size: .9rem; line-height: 1.7; }
.auth-intro strong { color: #344f48; }
.trust-note { display: flex; align-items: center; gap: 9px; margin-top: 26px; color: #648277; font-size: .79rem; }
.trust-note span { width: 21px; height: 21px; display: grid; place-items: center; border-radius: 50%; background: #e1eee4; color: #34775d; font-weight: 700; }
.auth-card { padding: 27px 28px 23px; border: 1px solid #e5ebe6; border-radius: 15px; background: #fff; box-shadow: 0 9px 30px rgba(34, 62, 49, .055); }
.auth-card-icon { width: 38px; height: 38px; display: grid; place-items: center; margin-bottom: 19px; border-radius: 11px; background: #eff5ef; color: #39765c; font-size: 1.2rem; }
.auth-tabs { display: flex; gap: 18px; margin: -4px 0 23px; border-bottom: 1px solid #e8ede9; }
.auth-tabs button { padding: 10px 0; border: 0; border-bottom: 2px solid transparent; background: transparent; color: #82908c; font-size: .8rem; }
.auth-tabs button.active { border-bottom-color: #32735b; color: #285d48; font-weight: 700; }
.auth-card h2 { margin: 0 0 5px; font-family: Manrope, sans-serif; font-size: 1.35rem; letter-spacing: -.04em; }
.auth-hint { margin: 0 0 19px; color: #7a8984; font-size: .78rem; line-height: 1.55; }
.auth-form { display: grid; gap: 9px; }
.auth-form label { margin-top: 4px; color: #455b54; font-size: .73rem; font-weight: 700; }
.auth-form input { width: 100%; min-height: 43px; padding: 0 12px; border: 1px solid #dfe7e1; border-radius: 8px; background: #fcfdfc; color: #25413a; font-size: .8rem; }
.auth-form input:focus { border-color: #60967d; outline: 3px solid rgba(86, 145, 114, .13); }
.input-wrap { position: relative; }
.input-wrap > span { position: absolute; top: 11px; left: 12px; color: #6f8a7c; font-size: .86rem; }
.input-wrap input { padding-left: 30px; }
.primary-button { min-height: 43px; display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 0 15px; border: 0; border-radius: 8px; background: #245c49; color: white; font-size: .79rem; font-weight: 700; transition: background .16s ease, transform .16s ease; }
.primary-button:hover:not(:disabled) { transform: translateY(-1px); background: #194b3a; }
.primary-button:disabled { cursor: wait; opacity: .7; }
.full-button { width: 100%; margin-top: 7px; }
.text-button.full-button { justify-content: center; color: #628073; }
.domain-note { margin: 15px 0 0; color: #92a09b; font-size: .67rem; text-align: center; }
.domain-note strong { color: #678476; font-weight: 600; }
.feedback { margin: 5px 0 3px; font-size: .77rem; line-height: 1.5; }
.feedback.error { color: #a4473d; }
.feedback.success { color: #32765a; }
.events-section { padding: 48px 0 62px; }
.section-heading { display: flex; align-items: flex-end; justify-content: space-between; gap: 20px; margin-bottom: 24px; }
.section-heading .eyebrow { margin-bottom: 8px; }
.section-heading h2 { margin: 0 0 5px; font-family: Manrope, sans-serif; font-size: clamp(1.6rem, 3vw, 2rem); letter-spacing: -.055em; }
.heading-period { color: #c79c54; }
.section-description { margin: 0; color: #83908c; font-size: .82rem; }
.live-badge { display: flex; align-items: center; gap: 9px; margin-bottom: 4px; padding: 8px 11px; border: 1px solid #e1eae3; border-radius: 99px; background: #fff; color: #5e7770; font-size: .69rem; }
.event-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 17px; }
.event-card { min-width: 0; display: flex; flex-direction: column; padding: 19px 19px 17px; border: 1px solid #e3ebe5; border-radius: 13px; background: #fff; box-shadow: 0 5px 17px rgba(35, 62, 49, .035); transition: transform .18s ease, box-shadow .18s ease; }
.event-card:hover { transform: translateY(-3px); box-shadow: 0 11px 26px rgba(35, 62, 49, .075); }
.event-image { width: 100%; height: 142px; margin: -1px 0 15px; border-radius: 8px; background: #edf3ee; object-fit: cover; }
.event-card-top { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 9px; margin-bottom: 15px; }
.event-category, .event-date { display: inline-flex; align-items: center; gap: 6px; color: #7e8d86; font-size: .6rem; }
.event-category { color: #587d68; font-size: .57rem; font-weight: 700; letter-spacing: .08em; }
.category-dot { width: 6px; height: 6px; border-radius: 50%; background: #87ae81; }
.event-date { color: #788882; font-size: .66rem; }
.event-card h3 { margin: 0 0 7px; font-family: Manrope, sans-serif; font-size: 1.08rem; font-weight: 700; letter-spacing: -.035em; line-height: 1.35; }
.event-description { min-height: 55px; margin: 0 0 18px; color: #7a8984; font-size: .75rem; line-height: 1.55; }
.event-price { align-self: flex-start; margin: -7px 0 12px; padding: 5px 8px; border-radius: 5px; background: #f0f5ef; color: #4a775c; font-size: .65rem; font-weight: 700; }
.vote-results { margin-top: auto; padding: 13px 0 12px; border-top: 1px solid #edf1ed; }
.results-label, .result-counts { display: flex; align-items: center; justify-content: space-between; }
.results-label { margin-bottom: 8px; color: #899790; font-size: .59rem; letter-spacing: .07em; }
.results-label span:last-child { letter-spacing: 0; }
.result-bar { height: 6px; display: flex; overflow: hidden; gap: 3px; border-radius: 99px; background: #edf1ed; }
.yes-bar, .no-bar { min-width: 0; border-radius: inherit; transition: width .3s ease; }
.yes-bar { background: #609d79; }
.no-bar { background: #d4a36a; }
.result-counts { margin-top: 9px; color: #7b8984; font-size: .67rem; }
.result-counts > span { display: inline-flex; align-items: center; gap: 5px; }
.result-counts strong { color: #425b51; font-weight: 700; }
.result-dot { width: 7px; height: 7px; border-radius: 50%; }
.yes-dot { background: #609d79; }
.no-dot { background: #d4a36a; }
.vote-actions { display: grid; grid-template-columns: 1fr 1fr; gap: 9px; }
.vote-button { min-height: 38px; display: flex; align-items: center; justify-content: space-between; padding: 0 11px; border: 1px solid #dce9df; border-radius: 7px; background: #f4f8f4; color: #397250; font-size: .75rem; font-weight: 700; transition: background .16s ease, border-color .16s ease; }
.vote-button:hover { border-color: #9dc3a6; background: #eaf3eb; }
.vote-no { border-color: #eee5d9; background: #fbf8f3; color: #946c3e; }
.vote-no:hover { border-color: #dfc5a1; background: #f7f0e6; }
.voted-state { min-height: 38px; display: flex; align-items: center; gap: 5px; padding: 0 10px; border-radius: 7px; background: #edf5ee; color: #537662; font-size: .72rem; }
.voted-state > span { margin-right: 2px; color: #377c59; font-weight: 700; }
.voted-state strong { color: #335f47; }
.event-feedback { margin: 0 0 15px; }
.events-loading { margin: 15px 0; }
.empty-state { padding: 44px 20px; border: 1px dashed #d5e2d8; border-radius: 14px; background: rgba(255,255,255,.6); text-align: center; }
.empty-icon { width: 39px; height: 39px; display: grid; place-items: center; margin: 0 auto 13px; border-radius: 12px; background: #eaf2eb; color: #628b6b; font-size: 1.2rem; }
.empty-state h3 { margin: 0 0 7px; font-family: Manrope, sans-serif; font-size: 1rem; }
.empty-state p { max-width: 350px; margin: 0 auto; color: #82918b; font-size: .79rem; line-height: 1.6; }
.footer { min-height: 64px; display: flex; align-items: center; justify-content: space-between; gap: 15px; border-top: 1px solid #e4ebe6; color: #8b9992; font-size: .68rem; }
.footer-brand { gap: 7px; color: #5b776a; font-size: .7rem; letter-spacing: .04em; }
.small-mark { width: 23px; height: 23px; border-radius: 7px 7px 7px 2px; font-size: .8rem; }
.footer-year { color: #788a80; }

@media (max-width: 850px) {
  .page-shell { width: min(100% - 42px, 700px); }
  .hero { min-height: 330px; padding: 39px 38px; }
  .hero-copy { width: 68%; }
  .hero-visual { width: 210px; height: 220px; flex-basis: 210px; margin-right: -6px; transform: scale(.85); transform-origin: center right; }
  .event-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .auth-layout { gap: 35px; padding: 50px 35px; }
}
@media (max-width: 580px) {
  .page-shell { width: calc(100% - 30px); }
  .topbar { height: 67px; }
  .brand { font-size: .94rem; }
  .brand-mark { width: 29px; height: 29px; }
  .campus-label { font-size: .68rem; }
  .account { gap: 7px; }
  .account-email { display: none; }
  .signout-button { padding-right: 0; font-size: .72rem; }
  .hero { min-height: 320px; align-items: flex-start; margin-top: 17px; padding: 33px 25px; border-radius: 17px; }
  .hero-copy { width: 100%; }
  .hero h1 { max-width: 320px; font-size: clamp(2.4rem, 11vw, 3.15rem); }
  .hero-description { max-width: 330px; font-size: .82rem; }
  .hero-note { max-width: 100%; font-size: .66rem; }
  .hero-visual { position: absolute; right: -31px; bottom: -50px; opacity: .23; transform: scale(.79); transform-origin: bottom right; }
  .auth-layout { grid-template-columns: 1fr; gap: 25px; padding: 40px 5px; }
  .auth-intro h2 { max-width: 310px; font-size: 1.75rem; }
  .auth-intro > p:not(.eyebrow) { margin-bottom: 10px; font-size: .83rem; }
  .trust-note { margin-top: 15px; }
  .auth-card { padding: 23px 20px 19px; }
  .events-section { padding: 39px 0 42px; }
  .section-heading { align-items: flex-start; flex-direction: column; gap: 14px; }
  .section-heading h2 { max-width: 320px; font-size: 1.65rem; }
  .event-grid { grid-template-columns: 1fr; gap: 12px; }
  .event-description { min-height: auto; }
  .footer { min-height: 60px; flex-wrap: wrap; justify-content: space-between; gap: 8px; font-size: .62rem; }
  .footer > span:nth-child(2) { order: 3; width: 100%; padding-bottom: 10px; text-align: center; }
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { scroll-behavior: auto !important; animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; }
}
</style>
