# Restaurant reserveringssysteem

_Started 2026-05-08 08:09 UTC_

---

## User

https://www.lunchcafezusenzo.nl/ / https://www.guestplan.com/ / zie ook de reserveringsmogelijk op: https://stadskloosterdordt.nl/restaurant/

## Assistant

_[tool: update_todos]_

Ik ga voor je aan de slag. Eén belangrijk punt vooraf: ik recreëer niet 1-op-1 het visuele ontwerp van lunchcafezusenzo.nl of de GuestPlan-widget — die zijn beschermd. Wat ik wél doe is een **origineel ontwerp** maken dat in dezelfde sfeer zit (warm, vintage Nederlands lunchcafé) met een **eigen reserveringsflow** die de UX-doelen van zo'n widget oplevert. Voor de echte implementatie kun je later met je klant en/of GuestPlan afstemmen wat exact mag.

Ik maak één HTML-bestand zoals gevraagd: landingspagina + 5-staps reserveringsmodule, vanilla JS + React inline, responsive.

Mijn keuzes voor het ontwerp:
- **Sfeer:** warm/vintage, crème basis, burgundy + caramel als accenten (eigen palet, niet hun paars/zwart)
- **Type:** Cormorant Garamond (display, vintage serif) + Work Sans (body)
- **Imagery:** echte foto-URL's van vrij beschikbare bronnen voor hi-fi look + duidelijke "image-slot" placeholders waar de klant eigen foto's plakt
- **Reserveringsmodule:** modal met progress indicator, 5 stappen, soepele transities, responsive

_[tool: write_file]_

_[tool: done]_

_[tool: fork_verifier_agent]_

Klaar. **Lunchcafe Demo.html** bevat de complete landingspagina + interactieve 5-staps reserveringswidget.

**Wat erin zit:**
- Topbar, sticky header met logo, navigatie (Home / Menu / Over ons / Reserveren / Contact) + mobiele drawer
- Hero met sfeerbeeld, dubbele CTA, "nu open" badge, openingstijden + ratings strip
- Over ons (met testimonial-kaartje en stats)
- Menukaarten: Lunch · High Tea · Taarten
- Reserve-banner met grote CTA
- Openingstijden (vandaag automatisch gemarkeerd) + "kaart" met locatie-pin
- Footer met socials en contact

**Reserveringswidget (modal):**
1. Aantal personen (1–8 + 9+ groep)
2. Kalender, vandaag t/m 3 maanden vooruit, maandagen gesloten, sommige dagen "vol"
3. Tijdslots gegroepeerd in lunch + vrijdagavond diner, met "vol" = doorgestreept
4. Formulier met live validatie (naam, e-mail, telefoon, opmerkingen, nieuwsbrief)
5. Bevestiging met overzicht + reserveringscode

**Vervolgstappen die je waarschijnlijk wilt:**
- Eigen foto's van Zus & Zo erin (nu staan er stockafbeeldingen als plaatshouders)
- Kleurpalet aanpassen richting hun paars/zwart als je dichter bij hun huidige identiteit wilt blijven
- Echte openingstijden, adres, telefoon en menu-prijzen invullen
- Voor de echte WordPress-implementatie: deze flow vertalen naar een GuestPlan-integratie of een WP-plugin

_[tool: snip]_

Ending turn.

## User

is het mogelijk om alleen t reserveermogelijk te zien zodat ik dit naar de klant kan sturen de rest van de site gaat t namelijk nniet om

## Assistant

_[tool: write_file]_

Ja, prima idee. Ik maak een aparte pagina met alleen de reserveringswidget — embedded in beeld zodat de klant gelijk de flow ziet zonder eerst te moeten klikken.

_[tool: snip]_

_[tool: done]_

**Reserveringswidget.html** is klaar — alleen de widget, ingebed op een schone pagina met korte uitleg ernaast voor de klant. Knop "Opnieuw beginnen" zodat ze de flow vaker kunnen doorlopen.

## User

Save this design as a PDF: Reserveringswidget.html

