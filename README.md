# 🐾 PetFind: GPS Collar Concept for El Paso Pet Owners

> A product concept and web prototype for a **customizable GPS pet collar**. Owners buy the collar once and subscribe for tracking, which helps lost pets get home instead of ending up in El Paso's overcrowded shelters.

**Type:** School project (product design + web prototype) · **Stack:** Next.js 14, TypeScript, Tailwind CSS

> 🔒 **Overview only.** The source code is private. Screenshots are from the working prototype.

![PetFind landing page](images/petfind-landing.png)

> 🤖 **How this was built:** All of the prototype code was written by AI (Claude). I'm not presenting myself as the programmer. My part was the product concept, brand, pricing model and feature requirements.

---

## The problem
El Paso animal shelters are overcrowded. Many lost pets have no reliable ID, so reuniting them with their owners is slow or impossible.

## The concept
- **Hardware:** a GPS collar in custom colors, with a name tag and tag shape
- **Business model:** hardware bought once, plus a monthly subscription for tracking (the same model as fitness wearables)
  - Basic **$5/mo** · Plus **$10/mo** · Family **$20/mo**
- **Lost mode:** collar → live tracking → lost-pet alert → community help → reunion
- **Unique pet ID:** every pet gets a record number (`PF-2026-XXXXX`) to link the collar, owner and plan

## Screenshots

| Plans | Collar customizer |
|---|---|
| ![Plans](images/petfind-plans.png) | ![Customizer](images/petfind-customize.png) |

| How it works |
|---|
| ![How it works](images/petfind-how-it-works.png) |

## Collar hardware concept

```mermaid
flowchart LR
    GPS[GNSS module] --> MCU[Low-power microcontroller]
    MCU --> RADIO[Cellular / LTE-M radio]
    BAT[LiPo battery + charger] --> MCU
    RADIO --> CLOUD[Tracking server]
    CLOUD --> APP[Owner app<br/>live map + lost mode]
```
*The prototype covers the customer-facing app. The collar electronics above are the next phase.*

## What I learned
- Turning a local problem into a product with a business model
- Brand design (custom color palette and logo) and UX flow
- Building an interactive prototype, including a live collar customizer

---

