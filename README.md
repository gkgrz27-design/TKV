# TKV
<!DOCTYPE html>
<!--
  Statische Ein-Seiten-Landingpage (reines HTML + eingebettetes CSS)
  Zweck: leichtgewichtiger Import in Figma via „HTML → Figma“-Plugins.
  Hinweise:
  - Keine externen Frameworks, keine Webfonts, keine JS-Abhängigkeiten.
  - Einfaches, klares CSS mit CSS-Variablen für schnelle Anpassung.
  - Bilder sind Platzhalter (SVG/Div). Ersetze sie vor/nach dem Import.
  - Für Figma-Import: Viele Plugins akzeptieren „Paste HTML“ oder Datei-Upload.
-->
<html lang="de">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Meine Website – Landingpage</title>
  <style>
    :root {
      --bg: #ffffff;
      --bg-soft: #f8fafc;
      --text: #0f172a;
      --muted: #475569;
      --border: #e2e8f0;
      --brand: #0f172a;
      --radius: 16px;
      --shadow: 0 6px 20px rgba(2, 6, 23, 0.08);
      --container: 1200px;
    }
    * { box-sizing: border-box; }
    html, body { margin: 0; padding: 0; font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, 'Helvetica Neue', Arial, 'Apple Color Emoji', 'Segoe UI Emoji'; color: var(--text); background: linear-gradient(#f8fafc, #fff); }
    img { max-width: 100%; height: auto; display: block; }
    a { color: inherit; text-decoration: none; }
    .container { max-width: var(--container); margin: 0 auto; padding: 0 20px; }
    .btn { display:inline-block; padding: 12px 18px; border-radius: 12px; border:1px solid var(--border); background:#fff; box-shadow: var(--shadow); font-weight: 600; }
    .btn.primary { background: var(--brand); color:#fff; border-color: var(--brand); }
    .btn.ghost { background:#fff; }
    .badge { display:inline-grid; place-items:center; width:36px; height:36px; border-radius: 10px; background: var(--brand); color:#fff; font-weight:700; }
    .grid { display:grid; gap: 24px; }
    .section { padding: 80px 0; }
    .muted { color: var(--muted); }
    .card { background:#fff; border:1px solid var(--border); border-radius: var(--radius); box-shadow: var(--shadow); padding: 24px; }
    .title-xl { font-size: clamp(32px, 6vw, 56px); line-height: 1.05; margin: 0; }
    .title-lg { font-size: clamp(24px, 4vw, 36px); line-height: 1.15; margin: 0; }
    .title-md { font-size: 20px; margin: 0; }
    .lead { font-size: clamp(16px, 2vw, 20px); margin-top: 12px; }
    header { position: sticky; top:0; backdrop-filter: blur(6px); background: rgba(255,255,255,.7); border-bottom:1px solid var(--border); z-index:100; }
    nav { display:flex; align-items:center; justify-content: space-between; padding: 14px 0; }
    nav .links { display:none; gap: 20px; }
    nav .actions { display:none; }
    @media (min-width: 768px) {
      nav .links { display:flex; }
      nav .actions { display:flex; gap: 10px; }
    }

    /* Hero */
    .hero { position: relative; overflow: hidden; }
    .hero-bg { position:absolute; inset:-30% -10% auto auto; width: 900px; height: 900px; background: radial-gradient(ellipse at center, #e2e8f0 0, #f8fafc 60%, transparent 70%); filter: blur(20px); z-index:-1; border-radius: 50%; }
    .hero-wrap { display:grid; gap:40px; align-items:center; }
    @media (min-width: 900px) { .hero-wrap { grid-template-columns: 1.1fr 1fr; } }
    .hero-media { aspect-ratio: 16/9; background: linear-gradient(#f8fafc, #eef2f7); border: 1px solid var(--border); border-radius: var(--radius); box-shadow: var(--shadow); display:grid; place-items:center; padding: 8px; }

    /* Logos */
    .logos { display:grid; grid-template-columns: repeat(2, 1fr); gap: 16px; opacity: .75; }
    @media (min-width: 900px) { .logos { grid-template-columns: repeat(6, 1fr); } }
    .logo-item { height: 40px; border-radius: 10px; background:#f1f5f9; display:grid; place-items:center; font-size: 14px; }

    /* Features */
    .features { grid-template-columns: 1fr; }
    @media (min-width: 900px) { .features { grid-template-columns: repeat(3, 1fr); } }

    /* Pricing */
    .pricing { background: var(--bg-soft); border-top:1px solid var(--border); border-bottom:1px solid var(--border); }
    .plans { grid-template-columns: 1fr; }
    @media (min-width: 900px) { .plans { grid-template-columns: repeat(3, 1fr); } }

    /* Testimonials */
    .testimonials { grid-template-columns: 1fr; }
    @media (min-width: 900px) { .testimonials { grid-template-columns: repeat(3, 1fr); } }

    /* FAQ */
    details { border-top:1px solid var(--border); padding: 18px 0; }
    details:last-child { border-bottom:1px solid var(--border); }
    summary { cursor: pointer; list-style: none; font-weight: 600; }
    summary::-webkit-details-marker { display: none; }

    /* Footer */
    footer { border-top:1px solid var(--border); padding: 40px 0; }
    .footer-cols { display:grid; gap: 24px; grid-template-columns: repeat(2, 1fr); }
    @media (min-width: 900px) { .footer-cols { grid-template-columns: 1.2fr 1fr 1fr 1fr; } }

    /* FIX für überlappende Badges (statt negativem gap) */
    .overlap { display:flex; }
    .overlap .badge + .badge { margin-left: -8px; }
  </style>
</head>
<body>
  <header>
    <div class="container">
      <nav>
        <div style="display:flex; align-items:center; gap:10px;">
          <div class="badge">&nbsp;</div>
          <strong>Tierkrankenversicherung</strong></div>
        <div class="links">
          <a href="#features">Features</a>
          <a href="#preise">Preise</a>
          <a href="#referenzen">Referenzen</a>
          <a href="#kontakt">Kontakt</a>
        </div>
        <div class="actions">
          <a class="btn primary" href="#kontakt">Anfragen</a>
        </div>
      </nav>
    </div>
  </header>

  <main>
    <!-- Hero -->
    <section class="section hero">
      <div class="hero-bg"></div>
      <div class="container hero-wrap">
        <div>
          <h1>Beste Tierkrankenversicherungfür Ihren Liebling</h1>
          <h1 class="title-xl">&nbsp;</h1>
          <p class="lead muted">Schützen Sie Ihr Haustier vor hohen Tierarztkosten. Umfassender Schutz für Hunde, Katzen und Pferde – ohne versteckte Kosten.</p>
          <div style="display:flex; gap:12px; flex-wrap:wrap; margin-top: 24px;">Tarife vergleichen<a class="btn ghost" href="#features">Leistungen ansehen</a>
          </div>
          <div style="display:flex; align-items:center; gap:16px; margin-top: 20px;" class="muted">
            <div class="overlap">
              <div class="badge" style="width:32px;height:32px;background:#1f2937;">A</div>
              <div class="badge" style="width:32px;height:32px;background:#334155;">B</div>
              <div class="badge" style="width:32px;height:32px;background:#475569;">C</div>
              <div class="badge" style="width:32px;height:32px;background:#64748b;">D</div>
            </div>
            <span>Über 250+ zufriedene Kund:innen</span>
          </div>
        </div>
        <div class="hero-media">
          <div style="text-align:center; max-width: 520px;">
            <div class="muted" style="text-transform:uppercase; letter-spacing: .2em; font-size:12px;">Demo</div>
            <div class="title-md" style="margin-top: 6px; font-weight: 700;">Hier könnte dein Produkt-Screenshot stehen</div>
            <p class="muted" style="margin-top:8px;">Ersetze diesen Platzhalter mit einem Bild oder einer Animation.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Logos -->
    <section class="section" style="padding-top: 20px; padding-bottom: 20px; background:#fff; border-top:1px solid var(--border); border-bottom:1px solid var(--border);">
      <div class="container logos">
        <div class="logo-item">Logo 1</div>
        <div class="logo-item">Logo 2</div>
        <div class="logo-item">Logo 3</div>
        <div class="logo-item">Logo 4</div>
        <div class="logo-item">Logo 5</div>
        <div class="logo-item">Logo 6</div>
      </div>
    </section>

    <!-- Features -->
    <section id="features" class="section">
      <div class="container">
        <h2 class="title-lg">Rund-Um-Sorglos Schutz</h2>
        <p class="muted" style="margin-top:8px; max-width: 60ch;">Unsere Tierkrankenversicherung bietet umfassenden Schutz vor hohen Tierarztkosten – transparent, fair und zuverlässig</p>
        <div class="grid features" style="margin-top: 32px;">
          <!-- Feature cards -->
          <article class="card">
            <div class="badge" aria-hidden="true">1</div>
            <h3 class="title-md" style="margin-top: 12px;">Vollschutz</h3>
            <p class="muted" style="margin-top: 8px;">Operationen, Behandlungen, Medikamente – 100% Kostenübernahme.</p>
          </article>
          <article class="card">
            <div class="badge" aria-hidden="true">2</div>
            <h3 class="title-md" style="margin-top: 12px;">Nachbehandlungen & Folgeleistungen inkludiert</h3>
            <p class="muted" style="margin-top: 8px;">Für bis zu 10–15 Tage nach einer Operation übernimmt die Versicherung die ambulanten oder stationären Folgekosten</p>
          </article>
          <article class="card">
            <div class="badge" aria-hidden="true">3</div>
            <h3 class="title-md" style="margin-top: 12px;">Schnelle Abwicklung</h3>
            <p class="muted" style="margin-top: 8px;">Einfache Rechnungseinreichung per App. Erstattung meist innerhalb von 48 Stunden.</p>
          </article>
          <article class="card">
            <div class="badge" aria-hidden="true">4</div>
            <h3 class="title-md" style="margin-top: 12px;">Freie Tierarztwahl</h3>
            <p class="muted" style="margin-top: 8px;">100% Kostenübernahme bei deinem Tierarzt</p>
          </article>
          <article class="card">
            <div class="badge" aria-hidden="true">5</div>
            <h3 class="title-md" style="margin-top: 12px;">Kein Eintrittsalter</h3>
            <p class="muted" style="margin-top: 8px;">Ob drei Wochen oder sieben Jahre alt, kein Problem.</p>
          </article>
          <article class="card">
            <div class="badge" aria-hidden="true">6</div>
            <h3 class="title-md" style="margin-top: 12px;">Persönlicher Ansprechpartner</h3>
            <p class="muted" style="margin-top: 8px;">Dein Ansprechpartner steht dir zur Seite bei Sorgen und Nöten.</p>
          </article>
        </div>
      </div>
    </section>

    <!-- Pricing -->
    <section id="preise" class="section pricing">
      <div class="container">
        <h2 class="title-lg">Transparente Preise</h2>
        <p class="muted" style="margin-top:8px;">Wähle ein Paket – jederzeit erweiterbar.</p>
        <div class="grid plans" style="margin-top: 32px;">
          <div class="card">
            <div style="display:flex; align-items: baseline; justify-content: space-between;">
              <h3 class="title-md">Starter</h3>
              <div style="font-size: 24px; font-weight: 800;">€0<span class="muted" style="font-weight:400; font-size: 14px;">/einmalig</span></div>
            </div>
            <ul class="muted" style="margin: 12px 0 0 18px; line-height: 1.8;">
              <li>1 Seite</li>
              <li>Einfache Anpassung</li>
              <li>Basis-Support</li>
            </ul>
            <a class="btn primary" style="width:100%; margin-top: 16px; text-align:center;" href="#">Auswählen</a>
          </div>
          <div class="card" style="border-color: var(--brand); box-shadow: 0 0 0 3px rgba(15,23,42,.08), var(--shadow);">
            <div style="display:flex; align-items: baseline; justify-content: space-between;">
              <h3 class="title-md">Pro</h3>
              <div style="font-size: 24px; font-weight: 800;">€79<span class="muted" style="font-weight:400; font-size: 14px;">/einmalig</span></div>
            </div>
            <ul class="muted" style="margin: 12px 0 0 18px; line-height: 1.8;">
              <li>Bis 5 Seiten</li>
              <li>Kontaktformular</li>
              <li>SEO-Grundlagen</li>
            </ul>
            <a class="btn primary" style="width:100%; margin-top: 16px; text-align:center;" href="#">Auswählen</a>
          </div>
          <div class="card">
            <div style="display:flex; align-items: baseline; justify-content: space-between;">
              <h3 class="title-md">Business</h3>
              <div style="font-size: 24px; font-weight: 800;">€249<span class="muted" style="font-weight:400; font-size: 14px;">/einmalig</span></div>
            </div>
            <ul class="muted" style="margin: 12px 0 0 18px; line-height: 1.8;">
              <li>Mehrseitig</li>
              <li>Komponenten-Bibliothek</li>
              <li>Priorisierter Support</li>
            </ul>
            <a class="btn primary" style="width:100%; margin-top: 16px; text-align:center;" href="#">Auswählen</a>
          </div>
        </div>
      </div>
    </section>

    <!-- Testimonials -->
    <section id="referenzen" class="section">
      <div class="container">
        <h2 class="title-lg">Das sagen Kund:innen</h2>
        <div class="grid testimonials" style="margin-top: 32px;">
          <figure class="card">
            <blockquote class="muted">“Extrem schnell umgesetzt und top Ergebnis. Genau was wir brauchten.”</blockquote>
            <figcaption style="display:flex; align-items:center; gap:12px; margin-top: 12px;">
              <div class="badge" style="background:#94a3b8">A</div>
              <div>
                <div style="font-weight:600">Alex Mustermann</div>
                <div class="muted" style="font-size:14px;">CEO, Beispiel GmbH</div>
              </div>
            </figcaption>
          </figure>
          <figure class="card">
            <blockquote class="muted">“Schönes Design, gute Struktur. Wir konnten die Inhalte schnell einpflegen.”</blockquote>
            <figcaption style="display:flex; align-items:center; gap:12px; margin-top: 12px;">
              <div class="badge" style="background:#94a3b8">B</div>
              <div>
                <div style="font-weight:600">Jamie Beispiel</div>
                <div class="muted" style="font-size:14px;">Projektlead</div>
              </div>
            </figcaption>
          </figure>
          <figure class="card">
            <blockquote class="muted">“Sehr flexibel – ideal für Kampagnen und Produktseiten.”</blockquote>
            <figcaption style="display:flex; align-items:center; gap:12px; margin-top: 12px;">
              <div class="badge" style="background:#94a3b8">C</div>
              <div>
                <div style="font-weight:600">Sam Beispiel</div>
                <div class="muted" style="font-size:14px;">Marketing</div>
              </div>
            </figcaption>
          </figure>
        </div>
      </div>
    </section>

    <!-- FAQ -->
    <section class="section" style="background:#fff; border-top:1px solid var(--border); border-bottom:1px solid var(--border);">
      <div class="container">
        <h2 class="title-lg">Häufige Fragen</h2>
        <div style="margin-top: 12px;" class="card">
          <details open>
            <summary>Was bietet diese Vorlage?</summary>
            <p class="muted" style="margin-top:8px;">Eine moderne, responsive Landingpage mit Navigation, Hero, Features, Preisen, Testimonials und Kontaktformular – alles in einer Datei.</p>
          </details>
          <details>
            <summary>Kann ich Farben & Inhalte ändern?</summary>
            <p class="muted" style="margin-top:8px;">Ja! Passe CSS-Variablen und Texte im HTML an. Du kannst Sektionen beliebig hinzufügen/entfernen.</p>
          </details>
          <details>
            <summary>Wie publiziere ich die Seite?</summary>
            <p class="muted" style="margin-top:8px;">Lade die Datei auf einen Hoster hoch oder integriere sie in dein Projekt. Für Prototypen reicht ein lokaler Browser-Preview.</p>
          </details>
        </div>
      </div>
    </section>

    <!-- Kontakt -->
    <section id="kontakt" class="section">
      <div class="container">
        <div class="grid" style="grid-template-columns: 1fr; gap: 40px;">
          <div>
            <div data-id="62ad59b" data-element_type="widget" data-widget_type="heading.default">
              <div>
                <h3><a href="https://safe-insured.de/tiere/#">Jetzt Angebot einholen</a></h3>
              </div>
            </div>
            <div data-id="3c5aac71" data-element_type="widget" data-widget_type="heading.default">
              <div>
                <h2>Sichere dir jetzt das beste Angebot für dein Haustier</h2>
              </div>
            </div>
            <h2 class="title-lg"><!-- =============== Kontaktformular (Forminator-ähnlich, ohne Plugin) =============== -->
<section id="kontakt" class="section">
  <div class="container">
    <form id="kontakt-form" class="forminator-like card" novalidate>
      <!-- Live-Region für Rückmeldungen -->
      <div role="alert" aria-live="polite" class="forminator-response-message" aria-hidden="true"></div>

      <!-- Vorname -->
      <div class="forminator-row">
        <div class="forminator-field forminator-col-12">
          <label for="firstName" class="forminator-label">Vorname *</label>
          <input type="text" id="firstName" name="firstName" class="forminator-input" placeholder="z. B. Max" required />
        </div>
      </div>

      <!-- Nachname -->
      <div class="forminator-row">
        <div class="forminator-field forminator-col-12">
          <label for="lastName" class="forminator-label">Nachname <span class="forminator-required">*</span></label>
          <input type="text" id="lastName" name="lastName" class="forminator-input" placeholder="z. B. Mustermann" required />
        </div>
      </div>

      <!-- Adresse: Straße / Hausnummer -->
      <div class="forminator-row">
        <div class="forminator-field forminator-col-8">
          <label for="street" class="forminator-label">Straße</label>
          <input type="text" id="street" name="street" class="forminator-input" placeholder="z. B. Hauptstraße" />
        </div>
        <div class="forminator-field forminator-col-4">
          <label for="houseNumber" class="forminator-label">Hausnummer</label>
          <input type="text" id="houseNumber" name="houseNumber" class="forminator-input" placeholder="z. B. 12" />
        </div>
      </div>

      <!-- Adresse: PLZ / Stadt -->
      <div class="forminator-row">
        <div class="forminator-field forminator-col-4">
          <label for="zip" class="forminator-label">ZIP / Postleitzahl</label>
          <input type="text" id="zip" name="zip" class="forminator-input" inputmode="numeric" pattern="[0-9]{4,5}" placeholder="z. B. 10115" />
        </div>
        <div class="forminator-field forminator-col-8">
          <label for="city" class="forminator-label">Stadt</label>
          <input type="text" id="city" name="city" class="forminator-input" placeholder="z. B. Berlin" />
        </div>
      </div>

      <!-- Telefon -->
      <div class="forminator-row">
        <div class="forminator-field forminator-col-12">
          <label for="phone" class="forminator-label">Telefonnummer <span class="forminator-required">*</span></label>
          <input type="tel" id="phone" name="phone" class="forminator-input" placeholder="z. B.: +49 123 4567 89" required />
        </div>
      </div>

      <!-- Select: Tierart -->
      <div class="forminator-row">
        <div class="forminator-field forminator-col-12">
          <label for="animal" class="forminator-label">Welches Tier(e) möchtest du versichern?</label>
          <select id="animal" name="animal" class="forminator-select">
            <option value="Hund">Hund(e)</option>
            <option value="Katze">Katze(n)</option>
            <option value="Pferd">Pferd(e)</option>
          </select>
        </div>
      </div>

      <!-- Tiername -->
      <div class="forminator-row">
        <div class="forminator-field forminator-col-12">
          <label for="petName" class="forminator-label">Tiername(n)</label>
          <input type="text" id="petName" name="petName" class="forminator-input" placeholder="z. B. Bello" />
        </div>
      </div>

      <!-- Alter des Tiers -->
      <div class="forminator-row">
        <div class="forminator-field forminator-col-12">
          <label for="petAge" class="forminator-label">Alter deines Tiers</label>
          <select id="petAge" name="petAge" class="forminator-select">
            <option>unter 1 Jahr</option>
            <option>1 Jahr</option><option>2 Jahre</option><option>3 Jahre</option>
            <option>4 Jahre</option><option>5 Jahre</option><option>6 Jahre</option>
            <option>7 Jahre</option><option>8 Jahre</option><option>über 8 Jahre</option>
          </select>
        </div>
      </div>

      <!-- Einwilligung -->
      <div class="forminator-row">
        <div class="forminator-field forminator-col-12">
          <label class="forminator-checkbox">
            <input type="checkbox" id="consent" name="consent" required />
            <span class="forminator-checkbox-box" aria-hidden="true"></span>
            <span class="forminator-checkbox__label">
              Durch das Absenden akzeptiere ich die
              <a href="/datenschutz" target="_blank" rel="noopener">Datenschutzhinweise</a>.
            </span>
          </label>
        </div>
      </div>

      <!-- Absenden -->
      <div class="forminator-row forminator-row-last">
        <div class="forminator-field forminator-col-12">
          <button type="submit" class="forminator-button">Jetzt unverbindliches Angebot anfordern</button>
        </div>
      </div>

      <!-- Optional: Hidden-Felder -->
      <input type="hidden" name="referer_url" value="">
      <input type="hidden" name="form_id" value="kontakt_versicherungen">
    </form>
  </div>
</section>

<style>
  /* --- Look & Feel im Forminator-Geist, neutral gehalten --- */
  .forminator-like { --border:#e2e8f0; --muted:#475569; --brand:#0f172a; --radius:12px; --shadow:0 6px 20px rgba(2,6,23,.06); }
  .forminator-like { padding: 24px; border:1px solid var(--border); border-radius: var(--radius); box-shadow: var(--shadow); background:#fff; }
  .forminator-row { display:grid; grid-template-columns: 1fr; gap: 16px; margin-bottom: 14px; }
  .forminator-col-12 { grid-column: 1 / -1; }
  .forminator-col-8 { grid-column: 1 / -1; }
  .forminator-col-4 { grid-column: 1 / -1; }
  @media (min-width: 720px){
    .forminator-row { grid-template-columns: repeat(12, 1fr); gap: 18px; }
    .forminator-col-12 { grid-column: span 12; }
    .forminator-col-8 { grid-column: span 8; }
    .forminator-col-4 { grid-column: span 4; }
  }

  .forminator-label { display:block; font-weight:600; margin-bottom:6px; }
  .forminator-required { color:#ef4444; }
  .forminator-input, .forminator-select, .forminator-like textarea {
    width:100%; padding:12px 14px; border:1px solid var(--border); border-radius:12px; outline:none;
    background:#fff; font:inherit;
  }
  .forminator-input:focus, .forminator-select:focus, .forminator-like textarea:focus {
    border-color: var(--brand);
    box-shadow: 0 0 0 3px rgba(15,23,42,.08);
  }
  .forminator-checkbox { display:flex; gap:10px; align-items:flex-start; cursor:pointer; user-select:none; }
  .forminator-checkbox input { margin-top:3px; }
  .forminator-checkbox__label { color: var(--muted); }
  .forminator-checkbox__label a { text-decoration: underline; }
  .forminator-button {
    width:100%; padding:12px 16px; border-radius:12px; border:1px solid var(--brand);
    background: var(--brand); color:#fff; font-weight:700; cursor:pointer;
    box-shadow: 0 6px 20px rgba(2,6,23,.08);
  }
  .forminator-button:hover { filter:brightness(0.95); }

  /* Rückmeldungen */
  .forminator-response-message { margin-bottom: 10px; padding: 12px 14px; border-radius: 10px; display:none; }
  .forminator-response-message.error { display:block; background:#fee2e2; border:1px solid #fecaca; color:#7f1d1d; }
  .forminator-response-message.success { display:block; background:#dcfce7; border:1px solid #bbf7d0; color:#064e3b; }
</style>

<script>
  // Kleines Frontend-Handling: Validierung & Demo-Submit
  (function () {
    const form = document.getElementById('kontakt-form');
    const msg = form.querySelector('.forminator-response-message');

    function setMessage(type, text){
      msg.className = 'forminator-response-message ' + type;
      msg.textContent = text;
      msg.removeAttribute('aria-hidden');
    }

    form.addEventListener('submit', async (e) => {
      e.preventDefault();

      // Simple Client-Checks
      const requiredIds = ['firstName','lastName','phone','consent'];
      for (const id of requiredIds) {
        const el = document.getElementById(id);
        if ((el.type === 'checkbox' && !el.checked) || (el.type !== 'checkbox' && !el.value.trim())) {
          setMessage('error', 'Bitte fülle alle Pflichtfelder aus und akzeptiere die Datenschutzhinweise.');
          el.focus();
          return;
        }
      }

      // Optional: weitere Checks (PLZ Länge etc.)
      const zip = document.getElementById('zip').value.trim();
      if (zip && !/^[0-9]{4,5}$/.test(zip)) {
        setMessage('error', 'Bitte gib eine gültige Postleitzahl an (4–5 Ziffern).');
        document.getElementById('zip').focus();
        return;
      }

      // --- DEMO: Erfolgs-Nachricht anzeigen ---
      // Hier würdest du normalerweise an deinen Backend-Endpunkt senden:
      // await fetch('/api/kontakt', { method:'POST', headers:{'Content-Type':'application/json'}, body: JSON.stringify(Object.fromEntries(new FormData(form))) });
      form.reset();
      setMessage('success', 'Danke! Wir melden uns in Kürze bei dir.');
    }, false);
  })();
</script>
<!-- =============== /Kontaktformular =============== -->
&nbsp;</h2>
            <p class="muted" style="margin-top:8px; max-width:60ch;">&nbsp;</p>
          </div>
          <form class="card" onsubmit="return false;">
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-cols">
      <div>
        <div style="display:flex; align-items:center; gap:10px;">
          <div class="badge">W</div>
          <strong>Meine Website</strong>
        </div>
        <p class="muted" style="margin-top:10px; max-width: 40ch;">Professionelle Webauftritte – schnell, klar und überzeugend.</p>
      </div>
      <div>
        <div style="font-weight:600;">Seiten</div>
        <ul class="muted" style="margin-top:8px; line-height: 1.9;">
          <li><a href="#features">Features</a></li>
          <li><a href="#preise">Preise</a></li>
          <li><a href="#referenzen">Referenzen</a></li>
          <li><a href="#kontakt">Kontakt</a></li>
        </ul>
      </div>
      <div>
        <div style="font-weight:600;">Rechtliches</div>
        <ul class="muted" style="margin-top:8px; line-height: 1.9;">
          <li><a href="#">Impressum</a></li>
          <li><a href="#">Datenschutz</a></li>
          <li><a href="#">AGB</a></li>
        </ul>
      </div>
      <div>
        <div style="font-weight:600;">Kontakt</div>
        <ul class="muted" style="margin-top:8px; line-height: 1.9;">
          <li><a href="mailto:hallo@deinedomain.de">hallo@deinedomain.de</a></li>
          <li><a href="#kontakt">Kontaktformular</a></li>
        </ul>
      </div>
    </div>
    <div class="container muted" style="margin-top: 24px; font-size: 13px;">© <span id="y"></span> Deine Firma. Alle Rechte vorbehalten.</div>
  </footer>
  <script>document.getElementById('y').textContent = new Date().getFullYear();</script>
</body>
</html>
