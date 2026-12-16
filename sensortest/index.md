
---
---

<link rel="stylesheet" href="/style.css?v=6">

<div class="site-layout">

<aside class="sidebar" markdown="1">

### Sensortest

- [Sensorübersicht](#sensoren)
- [Sensor testen](#testen)
- [Funktionsweise](#ablauf)
- [Download](#downloads)

**[↗ Startseite](/)**

</aside>

<main class="content" markdown="1">

<a id="startseite"></a>

# Sensortest

## Entdecke die Sensoren deines Smartphones.

Mit der Sensortest-App kannst du überprüfen, welche Sensoren in deinem Smartphone vorhanden sind. Die App zeigt übersichtlich an, welche Sensoren verfügbar sind und welche nicht abgefragt werden können.

<div class="product-image">
  <img src="/ressourcen/sensortest_liste.jpg" alt="Sensortest App mit Sensorübersicht">
</div>

---

<a id="sensoren"></a>

## Alle Sensoren auf einen Blick

Die App listet die erkannten Sensoren übersichtlich untereinander auf. Die farbliche Kennzeichnung zeigt direkt, ob ein Sensor auf dem jeweiligen Smartphone verfügbar ist.

<div class="sensor-status-grid">

  <div class="sensor-status available">
    <span class="status-dot"></span>
    **Grün – verfügbar**
    <p>Der Sensor ist vorhanden und kann getestet werden.</p>
  </div>

  <div class="sensor-status unavailable">
    <span class="status-dot"></span>
    **Rot – nicht verfügbar**
    <p>Der Sensor ist auf dem Gerät nicht verfügbar.</p>
  </div>

  <div class="sensor-status unqueryable">
    <span class="status-dot"></span>
    **Weiß – nicht abfragbar**
    <p>Der Eintrag ist mit einem Stern gekennzeichnet und kann nicht abgefragt werden.</p>
  </div>

</div>

### Angezeigte Sensoren

- Beschleunigungssensor
- Barcode Scanner
- Barometer
- Uhr
- Gyroskopsensor
- Hygrometer
- Lichtsensor
- Ortssensor
- Magnetfeldsensor
- NearField / NFC
- Orientierungssensor
- Pedometer / Schritte
- ProximitySensor
- Temperatursensor

---

<a id="testen"></a>

## Sensoren direkt ausprobieren

Durch Antippen eines verfügbaren Sensors gelangst du zu einer eigenen Testansicht. Dort werden die aktuellen Messwerte des ausgewählten Sensors angezeigt.

<div class="feature-row">
  <div class="feature-image">
    <img src="/ressourcen/sensortest_beschleunigung.jpg" alt="Messwertanzeige des Beschleunigungssensors">
  </div>
  <div class="feature-text">
    <h3>Beschleunigungssensor</h3>
    <p>Die Testansicht zeigt die gemessenen Werte auf den drei Achsen X, Y und Z.</p>
    <p>Zusätzlich wird die Empfindlichkeit des Sensors angezeigt. So kannst du die Messwerte direkt beobachten und die Reaktion des Sensors nachvollziehen.</p>
  </div>
</div>

---

<a id="ablauf"></a>

## So funktioniert es

1. Die App ermittelt die auf dem Smartphone verfügbaren Sensoren.
2. Die Sensoren werden in einer übersichtlichen Liste angezeigt.
3. Die farbliche Markierung zeigt den Verfügbarkeitsstatus.
4. Ein verfügbarer Sensor kann durch Antippen ausgewählt werden.
5. In der Testansicht werden die aktuellen Messwerte angezeigt.

---

<a id="downloads"></a>

## Sensortest herunterladen

<div class="download-area">

<h3>Android-App</h3>

<p><a href="/ressourcen/sensortest.apk" download>Sensortest herunterladen – sensortest.apk</a></p>

</div>

**Sensortest – die Sensoren deines Smartphones erkennen und ihre Messwerte direkt ausprobieren.**

</main>
</div>

<script>
document.addEventListener("DOMContentLoaded", function () {
  const links = document.querySelectorAll(".sidebar a[href^='#']");
  const sections = Array.from(links)
    .map(link => ({
      link: link,
      section: document.getElementById(link.getAttribute("href").substring(1))
    }))
    .filter(item => item.section);

  function updateActiveLink() {
    let current = sections[0];

    for (const item of sections) {
      if (item.section.getBoundingClientRect().top <= 160) {
        current = item;
      }
    }

    links.forEach(link => link.classList.remove("active"));

    if (current) {
      current.link.classList.add("active");
    }
  }

  window.addEventListener("scroll", updateActiveLink, { passive: true });
  window.addEventListener("resize", updateActiveLink);
  updateActiveLink();
});
</script>
