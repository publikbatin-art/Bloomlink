/**
 * TEMAPELKAN URL WEB APP (/exec) DARI GOOGLE APPS SCRIPT ANDA DI SINI:
 */
const GAS_API_URL = 'https://script.google.com/macros/s/AKfycbwCONiGPa9NaL0q7EoUcHqguJ71yM4s88ihW_brPV0Z2lHG51WJK06PG3j3fSxhftL3gA/exec';

const AppState = {
  draftGift: null,
  createdGiftUrl: '',
  activeReceiverGift: null,
  adminToken: '',
  audioCtx: null,
  musicInterval: null,
  isPlayingMusic: false,
  prefersReducedMotion: window.matchMedia('(prefers-reduced-motion: reduce)').matches
};

document.addEventListener('DOMContentLoaded', () => {
  const landingFlower = document.getElementById('landing-flower-preview');
  if (landingFlower) landingFlower.innerHTML = generateFlowerSVG('Rose');

  const msgInput = document.getElementById('message');
  const charCounter = document.getElementById('char-counter');
  if (msgInput && charCounter) {
    msgInput.addEventListener('input', () => {
      charCounter.textContent = `${msgInput.value.length} / 600`;
    });
  }

  const urlParams = new URLSearchParams(window.location.search);
  const initialCode = urlParams.get('gift');
  if (initialCode && initialCode.trim() !== '') {
    loadReceiverGift(initialCode.trim());
  } else {
    navigateTo('landing');
  }
});

function navigateTo(viewName) {
  stopBackgroundMusic();
  document.querySelectorAll('.view').forEach(v => v.classList.add('hidden'));
  const target = document.getElementById(`view-${viewName}`);
  if (target) {
    target.classList.remove('hidden');
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }
  const header = document.getElementById('main-header');
  if (viewName === 'receiver') header.classList.add('hidden');
  else header.classList.remove('hidden');
}

function showLoader(text = 'Memproses...') {
  document.getElementById('loader-text').textContent = text;
  document.getElementById('global-loader').classList.remove('hidden');
}

function hideLoader() {
  document.getElementById('global-loader').classList.add('hidden');
}

function showToast(message) {
  const container = document.getElementById('toast-container');
  const toast = document.createElement('div');
  toast.className = 'toast';
  toast.textContent = message;
  container.appendChild(toast);
  setTimeout(() => toast.remove(), 3200);
}

function generateFlowerSVG(theme) {
  const palettes = {
    Rose: { outer: '#E11D48', inner: '#FB7185', core: '#FFE4E6' },
    Tulip: { outer: '#EC4899', inner: '#F472B6', core: '#FCE7F3' },
    Sunflower: { outer: '#F59E0B', inner: '#FBBF24', core: '#451A03' },
    Sakura: { outer: '#F9A8D4', inner: '#FBCFE8', core: '#BE185D' },
    Peony: { outer: '#DB2777', inner: '#F472B6', core: '#FEF08A' }
  };
  const p = palettes[theme] || palettes.Rose;

  return `
    <svg class="bloom-svg" viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
      <path d="M100 115 Q96 155 100 190" stroke="#4A7C59" stroke-width="5" fill="none" stroke-linecap="round"/>
      <path d="M100 155 Q72 140 65 158 Q82 170 100 158" fill="#5C946E"/>
      <path d="M100 142 Q128 127 135 145 Q118 157 100 145" fill="#4A7C59"/>
      <g class="bloom-petals-group">
        <circle cx="100" cy="65" r="26" fill="${p.outer}" opacity="0.9"/>
        <circle cx="132" cy="88" r="26" fill="${p.outer}" opacity="0.9"/>
        <circle cx="120" cy="124" r="26" fill="${p.outer}" opacity="0.9"/>
        <circle cx="80" cy="124" r="26" fill="${p.outer}" opacity="0.9"/>
        <circle cx="68" cy="88" r="26" fill="${p.outer}" opacity="0.9"/>
        <circle cx="100" cy="78" r="20" fill="${p.inner}"/>
        <circle cx="120" cy="94" r="20" fill="${p.inner}"/>
        <circle cx="112" cy="116" r="20" fill="${p.inner}"/>
        <circle cx="88" cy="116" r="20" fill="${p.inner}"/>
        <circle cx="80" cy="94" r="20" fill="${p.inner}"/>
        <circle cx="100" cy="98" r="14" fill="${p.core}"/>
      </g>
    </svg>
  `;
}

function handlePreviewSubmit(event) {
  event.preventDefault();
  const formData = new FormData(event.target);
  const senderName = (formData.get('senderName') || '').trim();
  const recipientName = (formData.get('recipientName') || '').trim();
  const message = (formData.get('message') || '').trim();

  if (!senderName || !recipientName || !message) {
    showToast('Mohon lengkapi nama pengirim, penerima, dan pesan.');
    return;
  }

  AppState.draftGift = {
    category: formData.get('category') || 'Flower Gift',
    flowerTheme: formData.get('flowerTheme') || 'Rose',
    senderName,
    recipientName,
    message,
    animation: formData.get('animation') || 'bloom_petals',
    musicEnabled: document.getElementById('musicEnabled').checked
  };

  renderPreviewStage(AppState.draftGift);
  navigateTo('preview');
}

function renderPreviewStage(gift) {
  const stage = document.getElementById('preview-stage');
  stage.innerHTML = `
    <div class="gift-top-controls">
      <span class="pill">✨ ${escapeHTML(gift.category)}</span>
      <span class="pill">${gift.musicEnabled ? '🎵 Musik Aktif' : '🔇 Tanpa Musik'}</span>
    </div>
    <div class="flower-bloom-container">${generateFlowerSVG(gift.flowerTheme)}</div>
    <div class="letter-content">
      <p class="letter-greeting">Untuk <strong>${escapeHTML(gift.recipientName)}</strong>,</p>
      <div class="letter-body">${escapeHTML(gift.message)}</div>
      <p class="letter-signoff">Dengan hangat,<br><strong>${escapeHTML(gift.senderName)}</strong></p>
    </div>
  `;
  startParticles(gift.animation === 'birthday_confetti' ? 'confetti' : 'petals', gift.flowerTheme);
}

async function submitGiftToServer() {
  if (!AppState.draftGift) return;
  showLoader('Menyimpan hadiah & membuat tautan unik...');

  try {
    const response = await fetch(GAS_API_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'text/plain;charset=utf-8' },
      body: JSON.stringify({ action: 'create', data: AppState.draftGift })
    });
    const res = await response.json();
    hideLoader();

    if (res && res.success) {
      const baseUrl = window.location.origin + window.location.pathname;
      const shareUrl = `${baseUrl}?gift=${encodeURIComponent(res.data.giftCode)}`;
      AppState.createdGiftUrl = shareUrl;

      document.getElementById('success-recipient').textContent = AppState.draftGift.recipientName;
      document.getElementById('generated-link').value = shareUrl;

      const waText = `Halo ${AppState.draftGift.recipientName}! 🌸 Ada hadiah digital spesial dari ${AppState.draftGift.senderName} untukmu. Buka di sini ya:\n${shareUrl}`;
      document.getElementById('whatsapp-share-btn').href = `https://api.whatsapp.com/send?text=${encodeURIComponent(waText)}`;

      navigateTo('success');
      showToast('Hadiah berhasil dibuat!');
    } else {
      showToast((res && res.error) || 'Gagal menyimpan hadiah.');
    }
  } catch (err) {
    hideLoader();
    showToast('Gagal terhubung ke server: ' + err.message);
  }
}

async function loadReceiverGift(code) {
  showLoader('Membuka kejutan spesial...');
  try {
    const url = `${GAS_API_URL}?action=get&code=${encodeURIComponent(code)}`;
    const response = await fetch(url);
    const res = await response.json();
    hideLoader();

    if (res && res.success && res.data) {
      AppState.activeReceiverGift = res.data;
      prepareReceiverEnvelope(res.data);
      navigateTo('receiver');
    } else {
      document.getElementById('nf-reason').textContent = (res && res.error) || 'Kode hadiah tidak ditemukan atau sudah tidak aktif.';
      navigateTo('not-found');
    }
  } catch (err) {
    hideLoader();
    navigateTo('not-found');
  }
}

async function refreshAdminGifts() {
  showLoader('Memverifikasi akses & memuat data...');
  try {
    const url = `${GAS_API_URL}?action=list&token=${encodeURIComponent(AppState.adminToken)}`;
    const response = await fetch(url);
    const res = await response.json();
    hideLoader();

    if (res && res.success) {
      document.getElementById('admin-login-box').classList.add('hidden');
      document.getElementById('admin-dashboard-content').classList.remove('hidden');
      renderAdminTable(res.data || []);
    } else {
      AppState.adminToken = '';
      showToast((res && res.error) || 'Token tidak valid.');
    }
  } catch (err) {
    hideLoader();
    showToast('Gagal terhubung ke server: ' + err.message);
  }
}

async function confirmDeleteGift(code) {
  if (!confirm(`Yakin ingin menghapus hadiah berkode ${code}?`)) return;
  showLoader('Menghapus hadiah...');

  try {
    const response = await fetch(GAS_API_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'text/plain;charset=utf-8' },
      body: JSON.stringify({ action: 'delete', token: AppState.adminToken, code: code })
    });
    const res = await response.json();
    hideLoader();

    if (res && res.success) {
      showToast('Hadiah berhasil dihapus.');
      refreshAdminGifts();
    } else {
      showToast((res && res.error) || 'Gagal menghapus hadiah.');
    }
  } catch (err) {
    hideLoader();
    showToast('Error: ' + err.message);
  }
}

function copyGiftLink() {
  const input = document.getElementById('generated-link');
  input.select();
  input.setSelectionRange(0, 99999);
  navigator.clipboard.writeText(input.value)
    .then(() => showToast('Tautan berhasil disalin!'))
    .catch(() => { document.execCommand('copy'); showToast('Tautan disalin!'); });
}

function openCreatedGift() {
  if (AppState.createdGiftUrl) {
    const code = AppState.createdGiftUrl.split('?gift=')[1];
    window.history.pushState({}, '', `?gift=${code}`);
    loadReceiverGift(code);
  }
}

function resetCreatorAndGo() {
  document.getElementById('gift-form').reset();
  document.getElementById('char-counter').textContent = '0 / 600';
  AppState.draftGift = null;
  window.history.pushState({}, '', window.location.pathname);
  navigateTo('creator');
}

function openDemoGift() {
  AppState.activeReceiverGift = {
    giftCode: 'DEMO',
    senderName: 'Tim BloomLink',
    recipientName: 'Sahabat Spesial',
    category: 'Flower Gift',
    flowerTheme: 'Sakura',
    message: 'Selamat datang di BloomLink! Ini adalah contoh bagaimana hadiah digitalmu akan mekar di layar penerima. Kamu bisa menulis pesan menyentuh, memilih bunga favorit, dan mengirimkannya lewat WhatsApp.',
    animation: 'bloom_petals',
    musicEnabled: true
  };
  prepareReceiverEnvelope(AppState.activeReceiverGift);
  navigateTo('receiver');
}

function prepareReceiverEnvelope(gift) {
  document.getElementById('receiver-envelope-stage').classList.remove('hidden');
  document.getElementById('receiver-gift-stage').classList.add('hidden');
  document.getElementById('env-recipient-name').textContent = gift.recipientName;
}

function openGiftExperience() {
  const gift = AppState.activeReceiverGift;
  if (!gift) return;

  document.getElementById('receiver-envelope-stage').classList.add('hidden');
  document.getElementById('receiver-gift-stage').classList.remove('hidden');

  document.getElementById('rec-category-badge').textContent = `✨ ${gift.category}`;
  document.getElementById('rec-flower-container').innerHTML = generateFlowerSVG(gift.flowerTheme);
  document.getElementById('rec-recipient').textContent = gift.recipientName;
  document.getElementById('rec-message').textContent = gift.message;
  document.getElementById('rec-sender').textContent = gift.senderName;

  const mode = gift.animation === 'birthday_confetti' ? 'confetti' : 'petals';
  startParticles(mode, gift.flowerTheme);

  const audioBtn = document.getElementById('audio-toggle-btn');
  if (gift.musicEnabled) {
    audioBtn.classList.remove('hidden');
    startBackgroundMusic();
  } else {
    audioBtn.classList.add('hidden');
  }
}

function triggerPetalShower() {
  const gift = AppState.activeReceiverGift;
  if (!gift) return;
  startParticles(gift.animation === 'birthday_confetti' ? 'confetti' : 'petals', gift.flowerTheme);
  showToast('🌸 Kelopak kebahagiaan ditaburkan!');
}

function replyWithGift() {
  const prevSender = AppState.activeReceiverGift ? AppState.activeReceiverGift.senderName : '';
  window.history.pushState({}, '', window.location.pathname);
  navigateTo('creator');
  if (prevSender && prevSender !== 'Tim BloomLink') {
    document.getElementById('recipientName').value = prevSender;
  }
}

function startBackgroundMusic() {
  if (AppState.isPlayingMusic) return;
  try {
    const AudioContext = window.AudioContext || window.webkitAudioContext;
    if (!AppState.audioCtx) AppState.audioCtx = new AudioContext();
    if (AppState.audioCtx.state === 'suspended') AppState.audioCtx.resume();

    const notes = [523.25, 659.25, 783.99, 987.77, 880.00, 783.99, 659.25, 587.33];
    let step = 0;

    const playNote = (freq) => {
      if (!AppState.isPlayingMusic) return;
      const osc = AppState.audioCtx.createOscillator();
      const gain = AppState.audioCtx.createGain();
      osc.type = 'sine';
      osc.frequency.setValueAtTime(freq, AppState.audioCtx.currentTime);
      gain.gain.setValueAtTime(0.001, AppState.audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.04, AppState.audioCtx.currentTime + 0.08);
      gain.gain.exponentialRampToValueAtTime(0.0001, AppState.audioCtx.currentTime + 1.4);
      osc.connect(gain);
      gain.connect(AppState.audioCtx.destination);
      osc.start();
      osc.stop(AppState.audioCtx.currentTime + 1.5);
    };

    AppState.isPlayingMusic = true;
    updateAudioButtonUI();
    playNote(notes[0]);
    step = 1;
    AppState.musicInterval = setInterval(() => { playNote(notes[step % notes.length]); step++; }, 950);
  } catch (e) {}
}

function stopBackgroundMusic() {
  AppState.isPlayingMusic = false;
  if (AppState.musicInterval) { clearInterval(AppState.musicInterval); AppState.musicInterval = null; }
  updateAudioButtonUI();
}

function toggleBackgroundMusic() {
  if (AppState.isPlayingMusic) stopBackgroundMusic();
  else startBackgroundMusic();
}

function updateAudioButtonUI() {
  const btn = document.getElementById('audio-toggle-btn');
  if (btn) btn.textContent = AppState.isPlayingMusic ? '🔊 Musik Aktif' : '🔇 Musik Jeda';
}

let particleAnimId = null;
function startParticles(mode = 'petals', theme = 'Rose') {
  if (AppState.prefersReducedMotion) return;
  const canvas = document.getElementById('particle-canvas');
  const ctx = canvas.getContext('2d');
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
  if (particleAnimId) cancelAnimationFrame(particleAnimId);

  const themeColors = {
    Rose: ['#FB7185', '#F43F5E', '#FDA4AF'],
    Tulip: ['#F472B6', '#EC4899', '#FBCFE8'],
    Sunflower: ['#FBBF24', '#F59E0B', '#FEF08A'],
    Sakura: ['#FBCFE8', '#F9A8D4', '#FFF1F2'],
    Peony: ['#F472B6', '#DB2777', '#FDE047']
  };
  const colors = mode === 'confetti' ? ['#F43F5E', '#FBBF24', '#34D399', '#60A5FA', '#A78BFA'] : (themeColors[theme] || themeColors.Rose);
  const count = Math.min(28, Math.floor(window.innerWidth / 18));
  const particles = Array.from({ length: count }, () => ({
    x: Math.random() * canvas.width,
    y: Math.random() * canvas.height - canvas.height,
    size: Math.random() * 7 + 5,
    speedY: Math.random() * 1.4 + 0.8,
    speedX: Math.random() * 1 - 0.5,
    angle: Math.random() * 360,
    spin: Math.random() * 2 - 1,
    color: colors[Math.floor(Math.random() * colors.length)]
  }));

  let frames = 0;
  const maxFrames = 420;
  function render() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    frames++;
    particles.forEach(p => {
      p.y += p.speedY;
      p.x += p.speedX + Math.sin(p.angle * 0.03) * 0.5;
      p.angle += p.spin;
      ctx.save();
      ctx.translate(p.x, p.y);
      ctx.rotate((p.angle * Math.PI) / 180);
      ctx.fillStyle = p.color;
      if (mode === 'confetti') ctx.fillRect(-p.size / 2, -p.size / 4, p.size, p.size / 2);
      else { ctx.beginPath(); ctx.ellipse(0, 0, p.size, p.size * 0.55, 0, 0, Math.PI * 2); ctx.fill(); }
      ctx.restore();
      if (p.y > canvas.height && frames < maxFrames - 100) { p.y = -10; p.x = Math.random() * canvas.width; }
    });
    if (frames < maxFrames) particleAnimId = requestAnimationFrame(render);
    else ctx.clearRect(0, 0, canvas.width, canvas.height);
  }
  render();
}

function handleAdminLogin(event) {
  event.preventDefault();
  const token = document.getElementById('adminTokenInput').value.trim();
  if (!token) return;
  AppState.adminToken = token;
  refreshAdminGifts();
}

function renderAdminTable(gifts) {
  document.getElementById('admin-total-count').textContent = gifts.length;
  const tbody = document.getElementById('admin-gifts-tbody');
  if (gifts.length === 0) {
    tbody.innerHTML = '<tr><td colspan="5" style="text-align:center;">Belum ada hadiah yang tersimpan.</td></tr>';
    return;
  }
  tbody.innerHTML = gifts.map(g => `
    <tr>
      <td>${escapeHTML(g.createdAt)}</td>
      <td><strong>${escapeHTML(g.giftCode)}</strong></td>
      <td>${escapeHTML(g.senderName)} → <strong>${escapeHTML(g.recipientName)}</strong></td>
      <td>${escapeHTML(g.category)} (${escapeHTML(g.flowerTheme)})</td>
      <td><button type="button" class="btn-danger-sm" onclick="confirmDeleteGift('${escapeHTML(g.giftCode)}')">Hapus</button></td>
    </tr>
  `).join('');
}

function logoutAdmin() {
  AppState.adminToken = '';
  document.getElementById('adminTokenInput').value = '';
  document.getElementById('admin-dashboard-content').classList.add('hidden');
  document.getElementById('admin-login-box').classList.remove('hidden');
}

function escapeHTML(str) {
  if (str === null || str === undefined) return '';
  return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;').replace(/'/g, '&#039;');
}
