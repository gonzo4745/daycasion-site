# daycasion.com

The public DayCasion website (one static page), hosted on GitHub Pages like `import`, `legal`, `export` and `legacy`.

- Copy: the app's approved Welcome page wording; images: the app's logo and family photo.
- Footer links: Support, Privacy, Terms, Subscriptions, Account Deletion (legal.daycasion.com), Desktop Import, Legacy.
- App availability: "Now available" with the official App Store and Google Play badges (`img/badges/`, unmodified
  artwork from Apple's marketing tools and Google Play's badge page), linking to `apps.apple.com/app/id6762521479` and
  `play.google.com/store/apps/details?id=com.daniel.daycasion`. "Coming soon" stays on upcoming products only (eBooks,
  printed keepsakes, DayCasion Keepsakes).

## Go-live (needs DNS approval)

1. In this repo, set the Pages custom domain to `daycasion.com` (adds a `CNAME` file).
2. GoDaddy DNS: replace the `@` A records (Bubble's 104.16.36.105, 104.16.42.105, 104.19.240.93, 104.19.241.93) with
   GitHub Pages' 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153; replace the `www` A records with
   a CNAME to `gonzo4745.github.io`.
3. When GitHub shows the certificate as issued, turn on Enforce HTTPS.
