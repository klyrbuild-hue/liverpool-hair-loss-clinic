# Liverpool Hair Loss Clinic — Website Prototype

A premium, fully responsive **static prototype website** for *Liverpool Hair Loss Clinic*, a hair-loss treatment centre in central Liverpool specialising in thinning hair and alopecia.

## 🔗 Live Preview

> _Deploy to GitHub Pages to populate this link:_
> **`https://<your-github-username>.github.io/liverpool-hair-loss-clinic/`**

To preview locally, just open `index.html` in your browser — no build step required.

---

## ✨ Highlights

- **4 pages:** Home, Treatments, About, Contact (with working demo form, FAQ accordion, and embedded map)
- **Design system:** *Accessible & Ethical* healthcare style — medical teal `#0891B2` + health green `#16A34A`
- **Typography:** Figtree (display) + Noto Sans (body), via Google Fonts
- **Accessibility:** WCAG-minded — skip link, focus rings, semantic HTML, `prefers-reduced-motion`, 48px+ touch targets, ARIA labels
- **Responsive:** Tested layouts at 375 / 768 / 1024 / 1440px
- **Zero dependencies:** Semantic HTML5, modern CSS (Grid/Flexbox, custom properties), and ~80 lines of vanilla JS
- **Design intelligence:** Palette, style, and font pairing recommended by the **ui-ux-pro-max** skill

## 📁 Structure

```
liverpool-hair-loss-clinic/
├── index.html        # Hero, services snippet, stats, process, testimonials, CTA
├── services.html     # Detailed treatments + FAQ accordion
├── about.html        # Story, values, stats
├── contact.html      # Consultation form, clinic details, map
├── style.css         # Shared design system (CSS variables)
├── main.js           # Mobile nav, sticky header, FAQ, form, scroll reveal
└── README.md
```

## ⚠️ Placeholder data — replace before going live

This is a **prototype**. The following details are illustrative placeholders and should be confirmed/replaced with the clinic's real information:

| Field | Placeholder value |
|-------|-------------------|
| Phone | `0151 244 5500` |
| Email | `hello@liverpoolhairlossclinic.co.uk` |
| Address | `Rodney Street, Liverpool, Merseyside` |
| Opening hours | Mon–Fri 9–6, Sat 9–4, Sun closed |
| Testimonials & names | Illustrative |

Business facts (35,000+ patients, 31 UK clinics, 40+ years combined experience, treatments from £100, free consultations) are drawn from public listings for the clinic and should be verified.

The contact form is a front-end demo only — it validates and shows a success message but does **not** submit anywhere. Connect it to a form backend (e.g. Formspree, Netlify Forms) before launch.

## 🚀 Deploy to GitHub Pages

```bash
git init && git add . && git commit -m "Liverpool Hair Loss Clinic prototype"
gh repo create liverpool-hair-loss-clinic --public --source=. --push
# then enable Pages (Settings → Pages → deploy from branch: main / root)
gh repo edit --homepage "https://<your-github-username>.github.io/liverpool-hair-loss-clinic"
```

---

*Prototype generated for demonstration purposes. Treatment results vary between individuals.*
