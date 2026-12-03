# Nairobi Connect

Nairobi Connect is an independent, frontend-only concept for a Nairobi civic portal. All service workflows, listings, events, reports, contact details and county announcements are fictional. Photography illustrates real locations and activities in Nairobi.

## Landing page

![Nairobi Connect landing page](./landing-page.jpg)

The screenshot is available in the local checkout. This repository tracks only the README.

## Run locally

Requires Node.js 20.9 or later.

```bash
npm ci
npm run dev
```

Open http://localhost:3000. To check types, run `npm run check`. Run `npm run build` to generate the static site in `out/`, then `npm start` to preview that export locally. Set `PORT` to preview on a different port.

## Try the demo

- Submit a report with a mock map pin and an optional image. Follow the reference to its status timeline.
- Open **My account → Resident dashboard** to see submitted reports, saved properties, saved events and local listing submissions.
- Open **Administration portal** to assign reports, record officer notes, add resolution evidence and update statuses. Switch to the County officer role to preview narrower navigation.
- Submit a property, event or business, then approve it in the matching admin queue to publish it in the local directory.
- Browse the Events calendar. The sample weekend is 5–6 December 2026.

Changes are stored in the current browser for the current URL origin. Clear site data to reset the demo. The production output is static and uses locally bundled typefaces and images.

## Photography

The demo cards use editorial reference photography. They do not depict the fictional listings, and the photographed locations, organisations and photographers are unaffiliated with this concept.

- [Nairobi skyline from Uhuru Park](https://commons.wikimedia.org/wiki/File:2010-09-14_16-51-48_Kenya_Nairobi_Area_Nairobi.jpg) by Hansueli Krapf, via Wikimedia Commons. Resized for the prototype. See the source page for licensing.
- [Maasai Market, Nairobi](https://commons.wikimedia.org/wiki/File:Masai_Market_Nairobi_01.jpg), by Ninaras, via Wikimedia Commons. Resized and converted to WebP under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- [Nairobi Marathon](https://cdn.radioafrica.digital/image/2024/10/WhatsAppImage2024-10-23at1.52.13PM.jpeg), Radio Africa Group.
- [Blankets & Wine festival](https://www.capitalfm.co.ke/lifestyle/2024/12/23/blankets-wine-delivers-joy-fashion-and-unforgettable-vibes/), Capital Lifestyle.
- Nairobi property reference photography via [Propscout](https://propscout.co.ke/properties/14512/new-luxury2-and-3-bedroom-apartments-ready-for-occupation-for-sale-in-lavington), [Arcs Africa](https://www.arcsafrica.com/project/residential-house-in-karen-ndege-road/) and [City-Dwelling](https://city-dwelling.com/properties/Leo%20Residences-684963990734da43a6028d56).
