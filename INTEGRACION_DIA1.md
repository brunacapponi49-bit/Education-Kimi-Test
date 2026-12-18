# 🔧 GUÍA DE INTEGRACIÓN - TEMA NEÓN EDUCATION

## Archivos generados (Día 1)

| Archivo | Descripción |
|---------|-------------|
| `theme-neon.css` | Tema visual completo - reemplaza al verde actual |
| `index-neon.html` | Estructura HTML con todas las vistas |

---

## 📋 PASOS DE INSTALACIÓN

### 1. Copiar archivos a tu repo

```bash
# En tu proyecto Education
cp theme-neon.css backend/public/
cp index-neon.html backend/public/index.html
```

### 2. Copiar imágenes

```bash
mkdir -p backend/public/assets
cp hero-girl.png backend/public/assets/
cp robot-tutor.png backend/public/assets/
cp crystal-ball.png backend/public/assets/
cp bienestar-scene.png backend/public/assets/
cp lumi.png backend/public/assets/
cp avatar.png backend/public/assets/
cp logo.png backend/public/assets/
cp institucional.png backend/public/assets/
cp zona-play.png backend/public/assets/
cp zona-mente-brain.png backend/public/assets/
cp diagnostico.png backend/public/assets/
cp config-gear.png backend/public/assets/
```

### 3. Ajustar `app.js` (NO reemplazar, solo adaptar)

Tu `app.js` actual tiene la lógica de autenticación y estado. Solo necesitas:

**A) Cambiar la función `render()` para usar las nuevas clases:**

```javascript
// ANTES (verde plano):
// $('#content').innerHTML = pages[v]();

// DESPUÉS (neón):
function render(v) {
  view = v;
  document.querySelectorAll('.nav-item').forEach(b => 
    b.classList.toggle('active', b.dataset.view === 'view-' + v)
  );
  document.querySelectorAll('.view').forEach(el => 
    el.classList.remove('active')
  );
  const target = document.getElementById('view-' + v);
  if (target) {
    target.classList.add('active');
    // Inyectar contenido dinámico aquí
    if (pages[v]) target.innerHTML = pages[v]();
  }
  window.scrollTo({top: 0, behavior: 'smooth'});
}
```

**B) Mapeo de vistas antiguas a nuevas:**

| Vista vieja | Vista nueva |
|-------------|-------------|
| `inicio` | `view-inicio` |
| `academica` | `view-vida` |
| `aprendizaje` | `view-aprendizaje` |
| `ia` | `view-tutor` |
| `economia` | `view-finanzas` |
| `alertas` | `view-alertas` |
| `habilidades` | `view-habilidades` |
| `diagnostico` | `view-diagnostico` |

**C) Agregar nuevas vistas al objeto `pages`:**

```javascript
// Agregar al final de tu objeto pages actual:
oraculo: () => `
  <div class="page-head">
    <div class="head-icon g-purple">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-linejoin="round">
        <path d="m12 2 3.1 6.3 6.9 1-5 4.9 1.2 6.8L12 17.8 5.8 21l1.2-6.8-5-4.9 6.9-1z"/>
      </svg>
    </div>
    <div>
      <h2>Oráculo Académico</h2>
      <small>Tu guía en el camino del conocimiento</small>
    </div>
    <span class="pill purple">Conecta con tu futuro ⭐</span>
  </div>
  <div class="grid-2">
    <div class="card" style="min-height:480px;position:relative">
      <img src="assets/crystal-ball.png" style="position:absolute;inset:0;width:100%;height:100%;object-fit:cover;border-radius:20px" alt="Oráculo">
      <div style="position:absolute;left:50%;transform:translateX(-50%);bottom:18px;padding:8px 24px;border-radius:999px;background:rgba(10,5,35,.84);border:1px solid var(--border);font-weight:700">
        ✨ Lumi — Oráculo Académico
      </div>
    </div>
    <div class="card" style="padding:18px 20px;display:flex;flex-direction:column">
      <div style="display:flex;flex-direction:column;gap:11px" id="oracList">
        <button class="fin-btn" data-orac="prediccion" style="flex-direction:row;justify-content:flex-start;padding:15px 18px">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-linejoin="round" style="width:23px;height:23px"><path d="m12 2 9 5-9 5-9-5z"/><path d="m3 12 9 5 9-5"/></svg>
          <div style="text-align:left">
            <b style="display:block">Predicción Académica</b>
            <span style="font-size:.76rem;color:var(--muted)">Conoce tu potencial</span>
          </div>
        </button>
        <!-- más botones... -->
      </div>
      <div id="oracResult" style="display:none;margin-top:14px;padding:16px 18px;border-radius:18px;background:rgba(10,5,35,.72);border:1px solid var(--border)">
        <h4 id="oracTitle" style="margin-bottom:8px"></h4>
        <p id="oracText" style="font-size:.9rem;color:#e5ddff;line-height:1.55"></p>
      </div>
    </div>
  </div>
`,

lumi: () => `
  <div class="page-head">
    <div class="head-icon g-pink">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-linejoin="round">
        <path d="M12 21C7 16.5 3 13 3 8.7 3 5.8 5.2 4 7.5 4c1.7 0 3.2.9 4.5 2.6C13.3 4.9 14.8 4 16.5 4 18.8 4 21 5.8 21 8.7c0 4.3-4 7.8-9 12.3z"/>
      </svg>
    </div>
    <div>
      <h2>Lumi</h2>
      <small>Tu asistente virtual 24/7</small>
    </div>
    <span class="pill pink">Siempre contigo 💜</span>
  </div>
  <div class="grid-2">
    <div class="card" style="min-height:520px;position:relative">
      <img src="assets/lumi.png" style="position:absolute;inset:0;width:100%;height:100%;object-fit:cover;border-radius:20px" alt="Lumi">
      <div style="position:absolute;left:16px;bottom:16px;padding:8px 20px;border-radius:999px;background:rgba(10,5,35,.82);border:1px solid var(--border);font-weight:700;font-size:.88rem">
        💜 Lumi — En línea
      </div>
    </div>
    <div class="card" style="padding:18px 20px;display:flex;flex-direction:column;gap:14px">
      <div id="lumiChat" style="display:flex;flex-direction:column;gap:12px;max-height:400px;overflow-y:auto">
        <div class="lumi-bubble">¡Hola! Soy Lumi 💜<br>Estoy aquí para ayudarte. ¿Qué quieres hacer hoy?</div>
      </div>
      <div style="display:flex;flex-direction:column;gap:9px">
        <button class="fin-btn" data-lumi="dudas" style="flex-direction:row;justify-content:flex-start">
          📚 Resolver dudas académicas
        </button>
        <button class="fin-btn" data-lumi="bienestar" style="flex-direction:row;justify-content:flex-start">
          💜 Mi bienestar
        </button>
        <button class="fin-btn" data-lumi="finanzas" style="flex-direction:row;justify:flex-start">
          💰 Ayuda con Finanzas MAX
        </button>
        <button class="fin-btn" data-lumi="conversar" style="flex-direction:row;justify-content:flex-start">
          💬 Conversar un rato
        </button>
      </div>
      <div class="chat-input">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-linecap="round" style="width:19px;height:19px;color:var(--muted)">
          <rect x="9" y="2" width="6" height="12" rx="3"/><path d="M5 10a7 7 0 0 0 14 0M12 17v5"/>
        </svg>
        <input type="text" id="lumiInput" placeholder="Escribe tu mensaje...">
        <button class="send-btn" id="lumiSend">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="width:17px;height:17px">
            <path d="m22 2-7 20-4-9-9-4z"/><path d="M22 2 11 13"/>
          </svg>
        </button>
      </div>
    </div>
  </div>
`
```

---

## 🧪 TESTING

1. **Servir localmente:**
```bash
cd backend/public
python3 -m http.server 8080
# Abrir http://localhost:8080
```

2. **Verificar:**
- [ ] Sidebar neón con logo brillante
- [ ] Hero con imagen de María y saludo animado
- [ ] Quick actions con 5 botones de colores
- [ ] Cards con glassmorphism y glows
- [ ] Responsive en móvil (sidebar colapsa)

---

## ⚠️ NOTAS IMPORTANTES

1. **NO borres tu `app.js` actual** - Solo adapta la función `render()`
2. **Mantén `theme.css` y `theme.js`** - Son el sistema de temas actual, el neón los complementa
3. **Las imágenes van en `backend/public/assets/`** - No en la raíz
4. **Testea en branch `feature/neon-ui`** antes de mergear a main

---

## 🚀 SIGUIENTE PASO (Día 2)

Cuando confirmes que esto funciona, genero:
- Vista completa de Finanzas MAX con datos reales del backend
- Chat de Tutor IA conectado a `/api/v1/education/ai/*`
- Bienestar con check-ins reales
- Lumi con personalidad intacta pero backend real