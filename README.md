# Kazuha

**A private, no-fuss personal finance app that also splits group trip expenses.**

Track your money, credit cards, loans and EMIs, then switch to **Trips** mode to split costs with friends and see exactly who owes whom. It runs in your browser, works offline, and keeps your data on your own device.

**Live app:** `https://akiba-gin.github.io/personal-finance-manager/`

<!-- Add screenshots here, for example:
![Home](docs/home.png)
![Trips](docs/trips.png)
-->

---

## Why Kazuha

- **Your data stays with you.** Everything is stored in your browser. There are no ads, no tracking and no sign-up needed to use it.
- **Works offline.** Open it, add an expense, and it saves instantly.
- **Made for Indian money habits.** Amounts are in ₹ with Indian number formatting, and it understands credit card bill cycles, EMIs, SIPs and the 80C limit.
- **Nothing to install.** It is a single web page. Open it on your phone or laptop, and it adapts to the screen size.

---

## What you can do

### Money

- **Home dashboard:** what you have spent, earned and saved this month, your net worth, what is due soon, and your money health score.
- **Transactions:** add spends and income with a date and time, then search and filter them.
- **Accounts:** bank, cash and wallet balances.
- **Credit cards:** set your bill day and due day, and see what is **billed** and what is still **unbilled**, with an estimated minimum due.
- **Loans and EMIs:** track what you owe and when the next payment is. Add an EMI with a **down payment**, and mark each month as paid.
- **EMI calculator:** check the monthly EMI, total interest and total payable, with a down payment, before you buy something.
- **Investments, goals, lent and borrowed:** keep an eye on holdings, an 80C tracker, savings goals and money you have lent or borrowed.
- **SIP calculator:** see what a monthly SIP could grow to.
- **Charts:** a Spending insights page with a category donut, a 6-month income versus spending chart, and a running comparison with last month. On wide screens, a live panel on the right updates as you add data.

### Trips

Planning a trip with friends? Switch to **Trips** at the top.

- Create a trip, add people (you can add more later) and log expenses.
- Split each expense equally among whoever shared it.
- Record payments between people: advances, loans and settle-ups.
- See the **fewest payments** needed to settle everyone.
- Get a per-person statement that accounts for every rupee, and a text summary you can paste into your group chat.
- Set a trip budget and see how much you are over or under.
- **Security deposits:** rented a bike with a refundable deposit? Add the deposit separately. It is not split while the shop holds it, it is taken off your budget until you get it back, and if the shop keeps some of it, only that part becomes a shared cost.

---

## Try it

Open the live app (link at the top) and start adding transactions. You do not need an account.

### Add it to your phone

Open the live link in your phone's browser and use **Add to Home Screen** from the browser menu. It will open like an app.

---

## Your data and privacy

- Your data is saved in your browser's local storage on **your** device. The app does not send it to any server unless you turn on sync.
- Clearing your browser data erases it. Use the app's **backup** option to export your data now and then, and import it to restore.
- Clicking around the hosted page does not share anything with the author or other visitors.

### About sync

The hosted copy of this app can sync between devices for **its owner only**. If you sign in with Google on the hosted site and you are not the owner, you will be signed out and told that sync is private. Nothing is lost, and you can keep using the app locally.

If you want sync between **your own** devices, you have two options:

1. **Connect your own Firebase project** using the in-app Setup guide. Your config stays in your own browser and your data goes to your own Firebase, not mine.
2. **Host your own copy** (see below).

---

## Run it yourself

There is nothing to build. It is one file, `index.html`.

```bash
git clone [https://github.com/Akiba-Gin/personal-finance-manager.git]
cd kazuha
python -m http.server 5173
```

Then open <http://localhost:5173>.

### Host your own copy on GitHub Pages

1. Fork this repository.
2. In your fork, open **Settings → Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. Your copy will be live at `https://akiba-gin.github.io/personal-finance-manager/`.

### Turn on your own sync (optional)

1. Create a project in the [Firebase console](https://console.firebase.google.com/). Enable **Google** sign-in and create a **Firestore** database.
2. Add a Web app and copy its `firebaseConfig`.
3. In `index.html`, replace the `firebaseConfig` placeholder with yours, and set `OWNER_EMAIL` to your own Google account email.
4. Add your site's domain (for example `YOUR_GITHUB_NAME.github.io`) under **Authentication → Settings → Authorized domains**.
5. In **Firestore → Rules**, allow reads and writes only for your own signed-in user. This step is what actually protects your data, so do not skip it.

---

## Good to know

- **It is a tracker, not a bank.** It cannot see your real balances, bills or statements. Everything comes from what you enter, so always compare with your bank and card statements.
- **Card bills and minimum due are estimates.** Banks add fees, interest, GST and their own rules.
- **Trips are private to one account.** To share a settlement, send the text summary to your friends.
- **Trip splits are equal for now.**
- **Not financial advice.** Kazuha is a personal tool.

---

## Roadmap

Ideas for the future, not built yet:

- Live mutual fund NAV
- Debt payoff planner
- Unequal splits in Trips
- Trips shared between several people
- Installable app (PWA)

Suggestions are welcome.

---

## Contributing

Bug reports and ideas are welcome. Open an **Issue** and describe what you expected and what happened. Please do not post real financial data or screenshots with personal details.

If you send code, please keep these habits:

- Keep it a single `index.html` with plain JavaScript and no build step.
- Run every displayed string through `esc()`.
- Keep money as integer paise.
- Never commit real keys, emails or exported data.

---

## Licence

Add your preferred licence here, for example MIT, as a `LICENSE` file.
