# Natal de Sorrisos campaign site

One-page static site for the Casa Aura + Brown Umeed Christmas gift drive. No build step, no server. Everything the team edits lives in `data.js`.

```
index.html     page structure, tree artwork, gift illustrations
styles.css     styling
app.js         logic (languages, live exchange rate, popovers, status updates)
data.js        EDIT THIS: payment handles, form link, status sheet link, gifts
assets/        logos, photos, favicon
.nojekyll      tells GitHub Pages to serve the files as they are
```

## 1. Hosting (GitHub Pages)

The site lives in the repository `mspancho/natal-de-sorrisos` and is served at
`https://mspancho.github.io/natal-de-sorrisos/`.

Deployment is automatic. The workflow in `.github/workflows/pages.yml` runs on every push to `main`, turns Pages on the first time, and publishes the files (everything except this README and the `.github` folder). A push shows up on the live site after about a minute (watch the **Actions** tab if you are curious).

If the first workflow run ever fails with a permissions message, open **Settings → Pages** once, set **Source** to **GitHub Actions**, and re-run the workflow from the Actions tab.

Every later change is the same loop: edit a file (usually `data.js`), commit, push, wait a minute.

## 2. Payments (already filled in)

In `data.js`:

```js
venmo: { username: "brown_umeed" },
zelle: { recipient: "7862662630", display: "786-266-2630", accountName: "Brown Umeed", qrImage: "" },
```

Venmo buttons open `https://venmo.com/brown_umeed?txn=pay&amount=25&note=Natal de Sorrisos #04` with the amount and note filled in. Zelle has no web link, so the Zelle button shows the number and the note with copy buttons. If you export the Zelle QR code from the bank app, save the image as `assets/zelle-qr.png` and set `qrImage: "assets/zelle-qr.png"`.

## 3. The confirmation form (Google Forms)

The form does two jobs: the donor tells you which gift they covered, and chooses whether to stay anonymous or share their details with the family.

### The form (already connected)

The form is "Casa Aura + Brown Umeed Angel Tree" (`https://forms.gle/NzoVJ4om26su7qyo9`). Its questions, in order (the order matters for the formulas below):

1. **Which gift did you cover?** Dropdown, required. The ten options:
   ```
   Mix Ball Dump Truck
   Miyo Baby Doll with Sounds and Accessories
   Classic 1601 Play Kitchen
   Hot Wheels City Garage (HDR28)
   Barbie Fashionistas Doll (HYT88)
   LEGO City Tractor, 204 pieces (60498)
   RX 100 XXVI Futsal Ball
   Bluetooth Headphones (TAH1108BK/55)
   Pitt Hand-Lettering Pen Set, 6 pens
   Jenga Wooden Stacking Game
   ```
2. **Amount Sent (in USD$)** Short answer, required.
3. **Payment Choice** Multiple choice, required: Venmo, Zelle.
4. **Would you like to stay anonymous?** Multiple choice, required.
5. **Your Name (First and Last)** Short answer (optional, used only if they chose to share).
6. **Email** Short answer (optional, for a thank-you and an update after the celebration).
7. **A message for the child or family** Paragraph (optional).

Each gift in `data.js` has a `formLabel` that is an exact copy of its dropdown option. The site uses that label to open the form with the right gift already selected, and the Status sheet below uses the same text to count responses. If you rename an option in the form, change the matching `formLabel` (and the label in the Status tab) to the same text, capitals included.

### Connecting a different form

1. Click **Send**, copy the link, and paste the part before `?` into `form.url` in `data.js` (it ends in `/viewform`).
2. In the form editor, open the three-dot menu → **Get pre-filled link**. Pick any gift in question 1, type any number in question 2, and click **Get link**. The link contains `entry.123456789=Mix+Ball...` and `entry.987654321=26`. Copy the two `entry.` ids into `form.giftEntry` and `form.amountEntry`.

## 4. Lighting up ornaments automatically (Google Sheets)

Donor names and emails must stay private, so the site never reads the responses tab. Instead, a small **Status** tab publishes only two numbers per gift.

1. In the form, open **Responses → Link to Sheets**. A spreadsheet appears with a tab called `Form Responses 1` (question 1 lands in column B).
2. In `Form Responses 1`, type `Verified` in cell **I1** (the first empty column after the seven questions). Anyone can submit the form without paying, so a response only counts once a team member has seen the payment arrive in Venmo or Zelle and typed `yes` in column I of that row.
3. Add a new tab named `Status`. Fill in:

   | A | B | C | D |
   |---|---|---|---|
   | gift_id | claimed | quantity | label |
   | 01 | `=COUNTIFS('Form Responses 1'!$B:$B, D2, 'Form Responses 1'!$I:$I, "yes")` | 1 | Mix Ball Dump Truck |
   | 02 | (drag the formula down) | 1 | Miyo Baby Doll with Sounds and Accessories |
   | … through 10 | | | (the ten dropdown options, in order) |

   Format column A as plain text (**Format → Number → Plain text**) so `01` keeps its zero. `claimed` counts verified confirmations for that gift. `quantity` is how many of that gift Casa Aura would like. An ornament lights up when `claimed >= quantity`. The site reads only the `gift_id`, `claimed`, and `quantity` columns.

   A ready-made copy of this tab can be kept locally as `status-sheet.xlsx` (not in the repository; `*.xlsx` is ignored by git). To use it, open the response spreadsheet and choose **File → Import → Upload → Insert new sheet(s)**.
4. **File → Share → Publish to web**. In the first dropdown choose the `Status` tab (not "Entire document"), in the second choose **Comma-separated values (.csv)**, keep "Automatically republish when changes are made" on, and click **Publish**. Copy the link.
5. Paste the link into `statusCsvUrl` in `data.js`.

The site re-reads the sheet every 60 seconds while the page is open. Google can take up to five minutes to republish after a change, so an ornament may light up a few minutes after you mark a response as verified.

Until `statusCsvUrl` is set, the site uses the `claimed` numbers written in `data.js`, which you can also edit by hand.

## 5. Editing gifts

Each gift in `data.js` has:

```js
{
  id: "04",                                  // used in payment notes: "Natal de Sorrisos #04"
  formLabel: "Hot Wheels City Garage (HDR28)", // exact copy of the gift's option in the form dropdown
  name: { en: "...", pt: "...", es: "..." },
  brand: "Mattel",
  ageMin: 4, ageMax: 8,
  priceBrl: 139.90,                          // price in reais; dollars are computed live
  store: "Ri Happy", url: "https://...",     // link under the gift
  illustration: "garage",                    // truck, doll, kitchen, garage, dress, tractor, ball, headphones, pens, blocks
  image: "",                                 // optional photo, e.g. "assets/gifts/04.jpg" (square works best)
  quantity: 1,
  claimed: 0
}
```

The ten ornament positions on the tree are fixed (rows of 1, 2, 3, and 4). If you add more than ten gifts, the extras share the last position, so keep the list at ten or ask for a bigger tree.

Store photos from the retailers are not included because they belong to the stores. If Casa Aura photographs the gifts, or a retailer gives permission, drop the photo in `assets/gifts/` and set `image`.

## 6. Other settings

- `defaultLanguage`: `"auto"` follows the visitor's browser (English, Portuguese, or Spanish). Use `"en"`, `"pt"`, or `"es"` to force one.
- `fx.brlPerUsd`: fallback exchange rate, used only if the live rate (frankfurter.dev, then open.er-api.com) cannot be fetched. Dollar amounts are rounded up to the next whole dollar.
- `pricesCheckedOn`: date shown in the price notes, written as `YYYY-MM-DD`. The gift count, the age range, the Venmo handle, and the Zelle number in the page text also come from `data.js`.
- `contact` and `casaAura`: emails and links used in the footer and partner cards.

## Checking everything before launch

1. Open the site on a phone and a laptop. Hover (or tap) a few ornaments, click Venmo once to see the amount and note arrive in the app, and cancel.
2. Submit a test response in the form for gift 10 and check that ornament 10 stays unlit. Type `yes` in the Verified column for that row, wait a few minutes, and confirm ornament 10 lights up. Delete the test row from `Form Responses 1` afterwards.
3. Switch between EN, PT, and ES with the buttons in the header.
