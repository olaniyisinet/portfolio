# Olaniyi Olatunji - personal website

Static site: index.html + Olaniyi_Olatunji_CV.pdf. No build step.

## Publish on cPanel (recommended if your domain is already there)
1. Log in to cPanel > File Manager > public_html (or the domain's folder).
2. Upload index.html and Olaniyi_Olatunji_CV.pdf.
3. Visit your domain. Turn on free SSL under cPanel > SSL/TLS Status (AutoSSL) if it isn't already.

## Or publish on GitHub Pages
1. Create a public repo named `<your-github-username>.github.io`.
2. Upload index.html and Olaniyi_Olatunji_CV.pdf to the repo root.
3. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Site goes live at https://<your-github-username>.github.io within a few minutes.

## Custom domain
1. Buy the domain (e.g. Cloudflare Registrar, Porkbun or Namecheap).
2. In the repo: Settings > Pages > Custom domain > enter it (this creates a CNAME file).
3. At your registrar's DNS, add four A records for @ pointing to
   185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   and a CNAME record for www pointing to <your-github-username>.github.io
4. Back in Settings > Pages, tick "Enforce HTTPS" once the certificate is issued.

## Section links for CVs
#leadership  #engineering  #erp  #automation  #fintech  #data  #work  #experience  #contact
