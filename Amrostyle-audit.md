# WCAG audit van [Amrostyle](https://www.amrostyle.nl/)

<img width="455" alt="lighthouse score amrostyle" src="https://github.com/user-attachments/assets/22bee3b3-91d5-4e67-86f2-e719d7727d5f">

---
## Hoe kan de [a11y](https://www.a11yproject.com/checklist/) verbeteren op deze website?
### Buttons do not have an accessible name
Buttons een aria-label geven zodat deze te differentiëren zijn van elkaar. Dit helpt namelijk bij het uitlezen op screenreaders
### Image elements do not have `[alt]` attributes
Alt teksten toevoegen op images om plaatjes te beschrijven voor slecht/niet-zienden 
### Links do not have discernible names
Links hebben geen labels/naam dus voeg een aria-label toe.
### Background and foreground colors do not have a sufficient color contrast ratio.
Er bestaat weinig contrast op de pagina dus het is belangrijk om de kleuren aan te passen van de website.
---
## Handmatig
### Interactive keyboard controls
Werken wel...
### Tab order
De volgorde van selectie is incorrect.
### Interactive elements indicate their purpose
Op hover word er aangegeven dat er interactie mogelijk is en verder dan dat gaat het niet.
### Visual order on the page follows DOM order
Nee, een groot deel van de elementen staat op rare volgordes en is vervolgens met css 'goed gezet'
### User focus is not accidentally trapped in a region
Er is een bepaalde slider waar je in vast kan komen te zitten voor een lange tijd.
### The user's focus is directed to new content added to the page
Ja, als de burger menu uitgeklapt is, dan kun je erdoorheen tabben
### Offscreen content is hidden from assistive technology
Zie bovenste stuk
### Custom controls have associated labels
Voor sommige stukken wel, maar grotendeels zijn het er vrij weinig.
### Custom controls have aria roles
Staan er niet in.