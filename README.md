# Raymond Cua Sabas – Portfolio

Static website (HTML, CSS, JS). Walang kailangang i-install o i-build.

## Laman
- `index.html` – ang buong website
- `assets/` – litrato, resume PDF at favicon
- `og.png` – larawang lalabas kapag ibinahagi ang link (Messenger, LinkedIn)

## Paano i-deploy (GitHub + Vercel)
1. Gumawa ng bagong repository sa GitHub, halimbawa `portfolio`.
2. I-upload ang lahat ng laman ng folder na ito (`index.html`, `og.png`, `assets/`, `README.md`) sa repository.
3. Sa vercel.com, piliin ang **Add New > Project**, i-import ang repository, at pindutin ang **Deploy**. Walang ibang setting na kailangang baguhin.
4. Kapag live na, kopyahin ang address (halimbawa `https://portfolio-raymond.vercel.app`).

## Mga dapat baguhin pagkatapos ng deploy
1. **Preview ng link:** Naka-set na ang `og:image` at `og:url` sa `https://online-portfolio-mauve-ten.vercel.app/`. Kung magpapalit ka ng domain, palitan ang dalawang iyon sa `index.html`.
2. **Contact form na direktang nagpapadala ng email:**
   - Gumawa ng libreng account sa formspree.io at gumawa ng bagong form gamit ang email na `rcsabas.ph@gmail.com`.
   - Kopyahin ang form address (`https://formspree.io/f/xxxxxxxx`).
   - Sa `index.html`, hanapin ang `var FORM_ENDPOINT="";` at ilagay ang address sa pagitan ng mga quotation mark.
   - Hangga't walang laman iyon, magbubukas lang ng email app ang form.
3. **QR code sa resume:** Naka-set na ito sa `https://online-portfolio-mauve-ten.vercel.app/`. Kung magpapalit ka ng domain, ibigay mo sa akin ang bagong address para magawa ko itong muli.
