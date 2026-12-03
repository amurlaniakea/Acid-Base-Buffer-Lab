# Acid-Base-Buffer-Lab 🩸🧪

> **«Tecnósfera al servicio de la Biósfera.» — «La Paz Es El Camino.»**  
> **«Technosphère au service de la Biosphère.» — «La Paix Est Le Chemin.»**  
> **«Technosphere at the service of the Biosphere.» — «Peace Is The Way.»**

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live%20Demo-10b981?style=for-the-badge&logo=github)](https://amurlaniakea.github.io/Acid-Base-Buffer-Lab/)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20(Vanilla%20HTML5%2FJS)-38bdf8?style=for-the-badge)](#)
[![Languages](https://img.shields.io/badge/i18n-ES%20%7C%20FR%20%7C%20EN-a855f7?style=for-the-badge)](#)

---

### 🌐 Demostración en Vivo / Démo en Direct / Live Demo
👉 **[https://amurlaniakea.github.io/Acid-Base-Buffer-Lab/](https://amurlaniakea.github.io/Acid-Base-Buffer-Lab/)**

---

## 🇪🇸 Español — Descripción Académica
Simulador fisiológico y matemático interactivo de nivel universitario del **sistema amortiguador del bicarbonato en sangre arterial** y la **interpretación de gasometrías arteriales (ABG)**. En lugar de memorizar algoritmos rígidos, permite manipular directamente la $P_a\text{CO}_2$, el $[\text{HCO}_3^-]$ o arrastrar el punto de estado clínico sobre el **Diagrama de Davenport** para observar la respuesta matemática y fisiológica en tiempo real.

## 🇫🇷 Français — Description Académique
Simulateur physiologique et mathématique interactif de niveau universitaire du **système tampon bicarbonate dans le sang artériel** et de l'**interprétation des gaz du sang artériel (GDS)**, fondé sur l'équation de Henderson-Hasselbalch et le diagramme de Davenport.

## 🇬🇧 English — Academic Overview
University-level interactive physiological and mathematical simulator of the **arterial blood bicarbonate buffer system** and **arterial blood gas (ABG) interpretation**, built on the Henderson-Hasselbalch equation and an interactive Davenport Diagram.

---

## 🔬 Ecuaciones Implementadas / Equations

1. **Ecuación de Henderson-Hasselbalch ($37\,^\circ\text{C}$):**
   $$\text{pH} = 6.10 + \log_{10}\left(\frac{[\text{HCO}_3^-]}{0.0306 \cdot P_a\text{CO}_2}\right)$$

2. **Ecuación de Kassirer-Bleich:**
   $$[\text{H}^+]\,(\text{nmol/L}) = 24 \cdot \frac{P_a\text{CO}_2}{[\text{HCO}_3^-]}$$

3. **Fórmula de Winter (Compensación respiratoria en acidosis metabólica):**
   $$P_a\text{CO}_2\text{ esperada} = 1.5 \cdot [\text{HCO}_3^-] + 8 \pm 2$$

4. **Brecha Aniónica (Anion Gap) y Cociente $\Delta/\Delta$:**
   $$\text{AG} = [\text{Na}^+] - ([\text{Cl}^-] + [\text{HCO}_3^-]), \qquad \frac{\Delta\text{AG}}{\Delta[\text{HCO}_3^-]} = \frac{\text{AG} - 12}{24 - [\text{HCO}_3^-]}$$

---

## 📁 Estructura del Repositorio

```text
Acid-Base-Buffer-Lab/
├── index.html   # Aplicación web autocontenida (HTML5 + CSS3 + Canvas API, cero dependencias)
└── README.md    # Documentación trilingüe (ES / FR / EN)
```