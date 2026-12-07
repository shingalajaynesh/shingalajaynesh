<p align="center">
  <img src="assets/header.svg" alt="Jaynesh Shingala: I build the software small businesses run on. 9,700+ couples registered, 8 live products, 4 years of production code." width="100%" />
</p>

<p align="center">
  <a href="https://wa.me/916354657811"><img src="https://img.shields.io/badge/WhatsApp-+91%2063546%2057811-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp +91 63546 57811" /></a>
  <a href="tel:+918320594829"><img src="https://img.shields.io/badge/Call-+91%2083205%2094829-1f6feb?style=for-the-badge&logo=phone&logoColor=white" alt="Call +91 83205 94829" /></a>
  <a href="mailto:shingala.jaynesh@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email shingala.jaynesh@gmail.com" /></a>
  <a href="https://www.linkedin.com/in/jaynesh-shingala-89812b261"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

<br/>

**If you're a founder:** I take an idea to a live product with payments, logins, WhatsApp messages and an admin panel your team can actually use, and I stay around after launch.

**If you're hiring:** four years of production code (two full-time at Yanolja, two part-time at i365), and right now I'm the lead and only engineer on a platform with 9,700+ registered couples.

<br/>

## Ek Duje Ke Liye

<a href="https://www.ekdujekeliye.in"><img src="assets/ekdujekeliye.jpg" alt="Ek Duje Ke Liye home page" width="100%" /></a>

A relationship-seminar series for couples in Gujarat, led by Manish Vaghasiya. I built and run the whole system: from the first registration to the moment a couple's pass is scanned at the gate.

- **9,700+ couples registered** across 11+ seminars, plus a stadium event planned for 3,350 couples across 5 paid tiers.
- **Razorpay** checkout, signed webhooks and a payment ledger, so a webhook that arrives twice never creates two passes.
- **Signed QR passes** and a gate scanner that keeps an encrypted guest list on the phone, so check-in keeps working when stadium Wi-Fi doesn't.
- **WhatsApp on the Meta Cloud API:** confirmations, reminders, a two-way support inbox and broadcasts at about 20 messages a second, with backoff on rate limits.

`Next.js` `Express` `MongoDB` `Razorpay` `Clerk` `Meta WhatsApp Cloud API` `Cloudflare R2` &nbsp;·&nbsp; [ekdujekeliye.in](https://www.ekdujekeliye.in)

<br/>

## More things I've shipped

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://www.thedivinegarbhsanskar.com"><img src="assets/divine.jpg" alt="Divine Garbhsanskar website" /></a>
      <h3>Divine Garbhsanskar</h3>
      Pregnancy-wellness brand. Live website, and now a GraphQL API, an admin panel with authenticator 2FA, and an Expo app for mothers in Gujarati, Hindi and English.
      <br/><br/><code>TypeScript</code> <code>Apollo GraphQL</code> <code>PostgreSQL</code> <code>Expo</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://energybilllab.com"><img src="assets/energybilllab.jpg" alt="Energy Bill Lab website" /></a>
      <h3>Energy Bill Lab</h3>
      U.S. home-energy site: 11 cost calculators and rate pages for all 50 states, refreshed daily from official EIA data by a GitHub Actions job. <a href="https://github.com/shingalajaynesh/EnergyBillLab">Source code</a>.
      <br/><br/><code>Next.js</code> <code>NestJS</code> <code>PostgreSQL</code> <code>Drizzle</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://www.filingby.com"><img src="assets/filingby.jpg" alt="FilingBy.com website" /></a>
      <h3>FilingBy.com</h3>
      Portal for company, GST and trademark registration, with Clerk logins, Razorpay payments, a client dashboard and an admin panel.
      <br/><br/><code>React</code> <code>Express</code> <code>MongoDB</code> <code>Razorpay</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://www.manishvaghasiya.com"><img src="assets/manishvaghasiya.jpg" alt="Manish Vaghasiya website" /></a>
      <h3>manishvaghasiya.com</h3>
      Site for a Gujarati life coach in Gujarati, Hindi and English, with an e-book store.
      <br/><br/><code>React</code> <code>TypeScript</code> <code>Express</code> <code>Razorpay</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://www.amitdobariya.in"><img src="assets/amitdobariya.jpg" alt="Amit Dobariya website" /></a>
      <h3>amitdobariya.in</h3>
      Booking site for a motivational speaker and event host, with WhatsApp enquiries built in.
      <br/><br/><code>Next.js</code> <code>TypeScript</code> <code>Tailwind</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://nayafinnvision.com"><img src="assets/nayafinnvision.jpg" alt="Naya Finnvision website" /></a>
      <h3>nayafinnvision.com</h3>
      Website for an MSME and retail finance consultancy in Surat.
      <br/><br/><code>HTML</code> <code>CSS</code> <code>JavaScript</code>
    </td>
  </tr>
</table>

Also: **[Siphonic Innovations](https://siphonic-innovations.com)** (roof-drainage engineering firm) and **Brighterbee Results**, an offline marks-and-results system for a state-level kids' competition that runs on one laptop and a Wi-Fi router.

Most of this code belongs to clients and is private. I'm happy to walk you through any of it on a call.

<br/>

## Things real users taught me

- **Webhooks arrive twice.** So every payment write is idempotent.
- **Stadium Wi-Fi fails.** So the gate scanner works offline and syncs later.
- **Judges at a competition don't have internet either.** So Brighterbee runs on a laptop, and when two phones edit the same student's marks, it asks which one to keep.
- **Not everyone reads English.** So Ek Duje Ke Liye speaks Gujarati, and the Divine app and manishvaghasiya.com support Hindi as well.
- **The next developer shouldn't have to guess.** So my bigger projects have their own rule book, architecture decisions and a database restore guide.

<br/>

## Where I've worked

| Role | Company | When |
|---|---|---|
| **Lead Software Engineer** | Manas Life Coach | Jun 2026 to now |
| Software Engineer, full-time | Yanolja Cloud Solution (PHP, Laravel, MySQL) | Apr 2024 to May 2026 |
| Software Engineer, part-time | i365 Digital Solutions (Node.js APIs for iAccount365.in and Budyuk Taxi) | Apr 2022 to Apr 2024 |
| B.Tech, Information Technology | Sarvajanik College of Engineering & Technology, CGPA 8.50 | 2022 to 2026 |

## What I build with

<img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,nodejs,express,nestjs,graphql,postgres,mongodb,mysql,php,laravel,tailwind,docker,githubactions,vercel,git&perline=9" alt="TypeScript, JavaScript, React, Next.js, Node.js, Express, NestJS, GraphQL, PostgreSQL, MongoDB, MySQL, PHP, Laravel, Tailwind, Docker, GitHub Actions, Vercel, Git" />

## How often I ship

<img src="https://streak-stats.demolab.com/?user=shingalajaynesh&theme=github-dark-blue&hide_border=true&date_format=M%20j%5B%2C%20Y%5D" alt="GitHub contribution streak for shingalajaynesh" />

<br/>

---

<p align="center">
  <b>Have something to build, or a role to fill?</b><br/>
  WhatsApp <a href="https://wa.me/916354657811">+91 63546 57811</a> &nbsp;·&nbsp; Call <a href="tel:+918320594829">+91 83205 94829</a> &nbsp;·&nbsp; <a href="mailto:shingala.jaynesh@gmail.com">shingala.jaynesh@gmail.com</a>
</p>
