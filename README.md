# starspangames.github.io

The public website of Starspan. It holds the studio landing page and the PeekaBridge privacy policy and support pages. GitHub Pages serves it at <https://starspangames.github.io>.

## Files

| File | What it is | Public URL |
| --- | --- | --- |
| `index.html` | Studio landing page with PeekaBridge and its store links | `https://starspangames.github.io/` |
| `peekabridge/privacy.html` | PeekaBridge privacy policy, effective 2026-12-19 | `https://starspangames.github.io/peekabridge/privacy.html` |
| `peekabridge/support.html` | PeekaBridge support page: contact, rules, questions | `https://starspangames.github.io/peekabridge/support.html` |
| `style.css` | The one stylesheet that every page uses | |
| `mark.svg` | Starspan mark, used as the landing page image and the favicon | |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without a Jekyll build | |
| `README.md` | This file. GitHub Pages publishes it too, so keep nothing private in it. | |

The site follows two rules:

- Links between pages are relative, so the site works unchanged on a custom domain.
- Pages load nothing from other servers: no scripts, fonts, analytics, cookies, or trackers. The privacy policy promises this. Each page has a `Content-Security-Policy` meta tag that blocks outside resources, so a CDN font or script added later fails in the browser instead of loading.

## Placeholders

Replace every placeholder before you publish.

| Placeholder | Where | Replace with |
| --- | --- | --- |
| `{{OWNER_NAME}}` | Footers of all pages, and "Who we are" and "Contact" in the privacy policy | Your legal name, the same name the stores show as the trader |
| `{{CONTACT_EMAIL}}` | All pages | The public contact email, the same address the store listings show |
| `{{PLAY_URL}}` | `index.html` | `https://play.google.com/store/apps/details?id=com.starspangames.peekabridge`. The link works after the app is live. |
| `{{APPSTORE_URL}}` | `index.html` | `https://apps.apple.com/app/id<APPLE_ID>`. The Apple ID is the number on the **App Information** page in App Store Connect. |

To replace one placeholder in every page on macOS, run this command from this folder:

```sh
grep -rl '{{OWNER_NAME}}' --include='*.html' . | xargs sed -i '' 's/{{OWNER_NAME}}/Your Name/g'
```

To list the placeholders that are left, run:

```sh
grep -rn '{{' --include='*.html' .
```

## TODO: add app-ads.txt

AdMob checks `app-ads.txt` to confirm that you are the seller of the ads in your app. Add it when you have your AdMob publisher ID.

1. In AdMob, find your publisher ID. It has the form `pub-1234567890123456`.
2. Create `app-ads.txt` at the root of this folder with this one line, with your ID in place of `{{ADMOB_PUBLISHER_ID}}`:

	```
	google.com, {{ADMOB_PUBLISHER_ID}}, DIRECT, f08c47fec0942fa0
	```

3. Publish, then open `https://starspangames.github.io/app-ads.txt` and check that the line shows.
4. Make sure that the developer website in Google Play Console and App Store Connect is this site. AdMob looks for the file at the root of that domain.

AdMob shows the status of the file on its **app-ads.txt** page.

## Publish on GitHub Pages

An organization site must live in a repository named `<organization>.github.io`. On the GitHub Free plan, the repository must be public.

1. Create the GitHub organization `starspangames`, if it does not exist.
2. In that organization, create a public repository named `starspangames.github.io`. Leave it empty.
3. From this folder, push the site:

	```sh
	git init -b main
	git add .
	git commit -m "Add Starspan website"
	git remote add origin https://github.com/starspangames/starspangames.github.io.git
	git push -u origin main
	```

4. In the repository, open **Settings**, then **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, the branch to `main`, and the folder to `/ (root)`. Click **Save**.
5. Wait until the **pages build and deployment** run on the **Actions** tab finishes. Then open <https://starspangames.github.io/peekabridge/privacy.html>.
6. Enter the URLs in the stores:
	- In Google Play Console, set the privacy policy on the **App content** page to `https://starspangames.github.io/peekabridge/privacy.html`. Set the website in the store listing contact details to `https://starspangames.github.io`.
	- In App Store Connect, set the **Privacy Policy URL** on the **App Privacy** page, and the **Support URL** on the app version page, to the matching pages.

Both stores also require a link to the privacy policy inside the game.

To preview the site before you push, run `python3 -m http.server 8000` in this folder and open <http://localhost:8000/>. Opening the files directly also works, but the links to `../` then show a folder listing.

## Add a custom domain later

Because all links are relative, the pages need no change. These steps assume the domain `starspangames.com`.

1. Verify the domain for the organization first. Open the organization **Settings**, then **Pages**, then **Add a domain**, and add the TXT record that GitHub shows at your DNS provider. Verification stops other GitHub accounts from taking over the domain.
2. At your DNS provider, add these records:
	- For `starspangames.com`, four `A` records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`.
	- For `starspangames.com`, four `AAAA` records: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, and `2606:50c0:8003::153`.
	- For `www.starspangames.com`, a `CNAME` record to `starspangames.github.io`.
3. In the repository, open **Settings**, then **Pages**. Enter `starspangames.com` under **Custom domain** and click **Save**. GitHub commits a `CNAME` file to the repository. Run `git pull` to get it.
4. When the certificate is ready, select **Enforce HTTPS**.
5. Change the store URLs and the developer website to the new domain. GitHub redirects the old `starspangames.github.io` addresses to the custom domain, but AdMob reads `app-ads.txt` from the domain of the developer website in the store listing.
