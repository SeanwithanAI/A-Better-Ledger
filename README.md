<div align="center">

# A Better Ledger

**Budget and Planner: a private, single-file replacement for Monarch and Actual Budget**

![Version](https://img.shields.io/badge/version-2026--12--26%20mk2-15803D)
![Single file](https://img.shields.io/badge/single%20file-HTML-0B3D2E)
![No account needed](https://img.shields.io/badge/no%20sign--up-required-334155)
![PageVault ready](https://img.shields.io/badge/PageVault-ready-2563eb)

**[▶ Open it online](https://seanwithanai.github.io/A-Better-Ledger/)** · nothing to install · your data stays on your device

*by SeanwithanAI*

</div>

![Overview: income, spending, net and savings rate for the month, with top categories, recent transactions and account balances](docs/screenshots/overview.png)

---

## Overview

A Better Ledger tracks your accounts, transactions and monthly budget, and plans for retirement, future pay, your tax refund and groceries. Everything is in one HTML file: there's nothing to install, no subscription, and no third party ever holds your financial data.

It can bring in your history from **Actual Budget**, and export a file Actual can read back, so you're never locked in.

## Features

### Budgeting
| | |
|---|---|
| **Overview** | Income, spending, net and savings rate for the month, compared with last month. Includes a running spending chart, top categories, recent transactions and account balances. |
| **Transactions** | Every transaction in one list, with categories, notes and attachments (receipts, PDFs, photos). **Split** one purchase across categories ($50 at a store: $20 movies, $30 groceries); it still counts as one charge when checking against your bank, including ones bank sync added for you. |
| **Cash flow** | Money in against money out, month by month. |
| **Spending** | Spending by category or group for the year, with monthly trends and a year-over-year comparison. |
| **Budget** | Monthly amounts per category, grouped (Bills, Everyday…). Save up for irregular bills. |
| **Within your means** | A counter on the Budget page measures your budget against 50/30/20 (needs, wants, savings) of your take-home pay, says if you're over your means or saving too little, and lets you edit the percentages and what each category counts as. |
| **Auto-budget** | Builds a budget from your last 3, 6 or 12 months of spending with a minimum savings rate (20% to start). Needs and bills are kept and wants are trimmed to fit. If your history isn't typical, base it on just the selected month or the amounts you've already budgeted, and apply it to that month only. Fill only empty categories or redo them all, with a preview first and an undo after. |
| **Recurring** | Scheduled transactions (rent, subscriptions, paychecks) added automatically when they come due. Annual and twice-a-year bills can be **saved up for every month** (the yearly total ÷ 12), and monthly bills in the same category added in, plus an optional **extra each month** (for costs without a set bill, like car repairs), to set the category's budget, with a check that the money will be there in time. |
| **Safe to move to savings** | On Recurring: what can leave checking now and after each payday without coming up short for bills like the mortgage on the 1st. |
| **Accounts** | Checking, savings, credit cards with payment tracking, and off-budget accounts such as investments and loans. Tick a credit card and its next payment shows as **pending** on the account you pay from (Checking by default): under its balance on Accounts and Overview, and as pending rows at the top of its transactions, with the balance after. **Savings goals** set a balance to reach for an account and show when you'd get there, on your budget and at your recent pace. |

### Sharing with a partner
| | |
|---|---|
| **Split bills** | Mark any budget category (the mortgage, utilities…) as split with a partner and set your share. You enter the whole bill; your budget, spending and the amount left for savings count your share, and the whole bill shows beside it. Works with or without a household. |
| **Household** | Share joint accounts, their transactions and a household budget with your partner, while each of you keeps your own accounts private. Everything shared is marked with a purple **Shared** tag and a purple edge, so it never looks like one of your own cards. A switch at the top of each page shows **Everything**, **Just mine** or **Shared**, and Budget switches between **My budget** and **Household budget**. |
| **Split by take-home pay** | Split shared costs by each person's share of your combined take-home pay (from each person's income budget), or set your own percentages. |
| **Bills in one person's name** | Mark personal categories like the mortgage and utilities as household bills, and pick the category you use for money you send your partner. Both count toward what each of you has paid, and the Ledger shows how much one of you should send the other each month. |
| **Who's put in what** | Each person's agreed share of shared costs, what each of you has put into shared accounts or paid toward household bills, and who's behind by how much. The household budget shows what each person's share comes to every month. Transactions show who added them. |
| **Live or by file** | In PageVault, each of you signs in with your own account and changes show up for both of you within seconds. In a plain HTML file, you share by swapping a share file: download yours, and your partner loads it (the newest change to each item wins). |
| **Bank sync** | In PageVault, bring in transactions from your banks and credit cards automatically, read-only, through [SimpleFIN Bridge](https://bridge.simplefin.org) ($15 a year). The bank key stays on your PageVault server. Link a bank account to one you already keep and pick the date to start from (today by default), so your existing history isn't touched. When you've filed a payee the same way before, new transactions are added automatically with that category and your own name for the payee (you can turn this off); new payees, transfers and possible duplicates wait in an inbox for you to OK, and the choices you make there are remembered for next time. Charges still pending at your bank show at the top of Transactions (not counted until they post); name or categorize one there and it keeps your choices when it posts, even if the amount changes. Accounts also show whether the bank's balance matches the Ledger, allowing for payments the bank hasn't posted yet and what's still owed on a card's pay over time plans. In a plain file, import your bank's CSV instead. |

### Planning
| | |
|---|---|
| **Life plan** | Your monthly budget for each of the next 5 years with a spouse, kids, a new house and new cars. It starts from your own budget and your take-home pay from Future pay, then adds a spouse's pay and costs, each child's everyday costs and child care (daycare, grandparents, or a parent at home), a new house's mortgage, tax, insurance and extra utilities (selling your current home ends its budget lines and goes toward the down payment), and car loans. Shows each year at a glance, what's left each month and the tightest year, and checks the plan against the usual guidelines for your income: housing up to 30% of take-home pay, and car costs (payments, insurance, gas and upkeep) up to 10% of take-home, with 20% down and a 4-year loan, with the most house and car that fit. |
| **Retirement** | Projects your savings to retirement age and tells you whether you're on track, and roughly how much more to invest if you're not. |
| **Groceries** | A monthly shopping list built from the meals you make. Add what you buy (pack size and price) and each meal's ingredients and how often you eat it (meals for guests included); it works out how much of each item you need a month, how many packs to buy, and what it all costs a month, week and day. Change a price and everything updates. Set a grocery budget, see if you're over or under, and copy the total into your budget category in one tap. Plans can be shared as a file, and the shopping list exported as a spreadsheet (.csv). |
| **Future pay** | Plans upcoming paychecks and take-home pay for any US state (federal W-4, state income tax, paid leave, local tax, any retirement plan), and can feed expected income into the budget. Projects your pay all the way to the year you retire and averages your last 5 years for the Retirement calculator. |
| **Tax refund** | Estimates your federal and state refund (or what you'd owe) for this year and the next two. Each paycheck comes from Future pay, adding up what's withheld, and the tax you'd owe is worked out on the year's total. Enter your latest paystub's year-to-date totals, another job's pay, other income, deductions and credits to make it closer. It also suggests W-4 or W-4MN changes that would bring the refund near $0. You can type in new brackets, standard deductions, filing status or state when they change. |

### Also included
- **Ask AI about your data.** Tap **Ask AI**, pick an example question or write your own (like "What will my savings be in June if I stick to my budget?" or "Can I afford a $500 purchase this month?"), and copy it with a short summary to paste into any AI chat. Account names, single transactions, who you paid and notes stay out; accounts and bills become codes like "Bill A"; and amounts are rounded. The month-by-month forecast is worked out by the app, so the AI reads it instead of doing the math. You see the exact text first, and the app never sends it anywhere. Paste the answer back to see your real names again.
- **Import from Actual Budget**, and **export** a file Actual can import.
- **Backup and restore** to a single JSON file.
- **Day, Dark and Auto** themes. Works on phones, tablets and desktops.
- **Download app + data.** In **Data → Back up**, one click downloads a .zip with this version of the app, a backup of your data, and a short note on how to restore it. Open the HTML anywhere and restore the backup to pick up where you left off. In PageVault it's the exact file that's installed.

## Screenshots

| Spending by category | Overview |
|---|---|
| ![Spending by category for the year, with Rent highlighted and a monthly chart](docs/screenshots/spending.png) | ![Monthly overview](docs/screenshots/overview.png) |

![Groceries: the monthly cost, cost a day and week, and a shopping list with prices you can edit and how much of each item to buy](docs/screenshots/groceries.png)

<sub>Screenshots use made-up example data.</sub>

## Future pay and taxes

Future pay shows how your salary moves through your employer's pay ranges, and what each paycheck will actually be after taxes and deductions. Everything is set under **Future pay → Paycheck details**.

| Setting | What you can enter |
|---|---|
| **Performance ratings** | Turn on **My raise depends on a performance rating** under the pay ranges and enter your employer's chart: the raise % for each rating in each stage (Exceptional, Achiever, Fully Successful, Area of Improvement and Unsatisfactory to start; rename, add or remove ratings). Pick the rating you usually get, and change it for any year's raise in the raise table. Each raise then uses the rate for your stage and that year's rating. |
| **Paydays** | Under **Your pay**: one of your paydays (every 2 weeks or weekly), the two days of the month (twice a month) or the day (monthly), and whether a payday on a weekend or bank holiday is paid that day, the business day before or the business day after. The next four paydays are shown. |
| **Match your paystub** | Type in the taxes from a regular paycheck (federal, state, Social Security, Medicare, paid leave) and each one is adjusted to match. The adjustment is kept as a percentage, so it stays matched as your pay changes, and it flows into expected income on the Budget page and the tax refund estimate. **Stop matching** goes back to the calculated amounts. |
| **Federal (W-4)** | Filing status (Single, Married filing jointly, Head of household), the Step 2 "two jobs" box, Step 3 dependent credits, Step 4(a) other income, Step 4(b) deductions and Step 4(c) extra withholding. |
| **Social Security and Medicare** | Social Security stops at the yearly wage limit ($184,500 in 2026), and the extra 0.9% Medicare starts above $200,000. A switch turns off Social Security for jobs that don't pay into it (some teachers, police, firefighters and government jobs). |
| **State** | Any of the 50 states or DC, with your state filing status, dependents and extra state withholding. States with no income tax on wages are marked. |
| **Paid leave / disability** | Your state's employee rate fills in when you pick the state (for example California SDI 1.3%, New York paid family leave 0.432%, Paid Leave Oregon 0.6%). You can change it to match your paystub. |
| **Local income tax** | A % for city, county or school-district wage taxes. A note points it out for states where these are common (Maryland, Ohio, Pennsylvania, Michigan, New York City and others). |
| **Retirement** | Any plan you name (401(k), 403(b), 457, a pension…), the % you put in, and whether it's **pre-tax** or **Roth**. Extra 401(k), 457 or HSA amounts can also be added as deductions. |
| **Pay and deductions** | Extra pay items (taxed, not taxed, or taxable benefits) and deductions (pre-tax health, pre-tax retirement, after-tax), on every paycheck or only the last one of the month. |

**At retirement.** Enter your age and retirement age (shared with the Retirement page) to see your retirement date, your salary when you retire, and the average of your last 5 years, year by year. The chart and raise table can run all the way to retirement (**To retire**). Every amount also shows what it's worth in today's money. **Use in retirement calculator** makes the pension use that average, and it stays in sync when your pay settings change. Turn off *Use my Future pay projection* on the Retirement page to go back to a flat raise %.

**How accurate it is**
- **Federal** follows the IRS's 2026 payroll tables (Publication 15-T) and should match your paystub.
- **Minnesota** uses the state's own payroll formula and matches the state's withholding to the cent.
- **Other states** are estimated from each state's 2026 tax brackets, standard deduction and exemptions, applied to a year of pay. They're usually within a few dollars a paycheck of what your employer withholds, but they don't use each state's own payroll formula. Pennsylvania's tax on retirement contributions and Oregon's federal-tax subtraction are included.
- **Future years** raise the tax brackets by the % you choose (2.5% by default). Withholding is not your final tax bill.

## Tax refund

**Planning → Tax refund** estimates your federal and state refund, or what you'd owe, for this year and the next two. It needs **Future pay** set up, because it works from your paychecks.

1. **Withholding.** Every payday in the year is built from Future pay: your salary on that date, your W-4, retirement and other deductions, and your state settings. What's withheld from each one is added up. Years with an extra payday (27 instead of 26) are called out.
2. **What you'd owe.** The tax is worked out on the year's total, the way your return does it: taxable wages plus other income, minus the standard deduction and any other deductions, run through the brackets, minus credits.
3. **The refund** is what was withheld minus what you'd owe, for federal and your state. If it's far from $0, it suggests a W-4 (or W-4MN) change that would bring it closer. That's optional; some people like a refund.

**Make this year accurate.** Enter your latest paystub's date and year-to-date taxable wages and withholding. Only the paychecks after that date are projected. If you changed jobs during the year, add the old job's wages and withholding too.

**Deductions.** Enter your mortgage interest, property taxes, donations, out-of-pocket medical costs and overtime pay once a year. Each year it works out whether itemizing beats the standard deduction, separately for federal and your state, and uses the bigger one:
- Federal itemizing adds your state income tax for the year (from the withholding it already estimates) to your property taxes, capped at $40,000 for 2025–2029 (growing 1% a year, lower above $500,000 of income, $10,000 after). Medical costs count above 7.5% of income, and from 2026 donations count above 0.5% of income.
- Taking the standard deduction from 2026 on, up to $1,000 of donations ($2,000 married) is still deducted.
- The overtime deduction (2025–2028) takes the extra half-pay part of your overtime, up to $12,500 ($25,000 married), phasing out above $150,000 ($300,000).
- Minnesota itemizing leaves out state income tax, and if you take Minnesota's standard deduction, half of your donations over $500 is subtracted.
- Other adjustments (IRA or HSA contributions you made yourself, student loan interest) lower both federal and state income.

**Other income and credits.** Add interest or side income (it shows your interest from the last 12 months), and federal and state credits. Minnesota's Homestead Credit Refund (M1PR) is a separate refund and isn't included.

**Tax rules.** Built in are the 2026 federal brackets and standard deduction, Minnesota's 2026 brackets and standard deduction, and other states' 2026 rules, grown each later year by the inflation rate in Future pay. Tap **Tax rules** to:
- type in new brackets or standard deductions when they're announced, federal or state,
- change your filing status on the return, or
- pick a different state for the return (withholding still follows the state in Future pay, so change it there too if you move).
- say whether you lived in the state all year, part of the year (you moved) or not at all (you only worked there). Part-year residents and nonresidents pay the state's tax on all their income times the share earned there, the way Minnesota's Schedule M1NR works.

A year you save is used for the years after it as well, grown for inflation, until you save a later year. **Undo** goes back to the built-in rules for that year. The page shows which rules each year is using.

It's an estimate to plan with, not tax advice. It leaves out credits you haven't entered, local income taxes and a spouse's income.

## Groceries

**Planning → Groceries** turns the meals you eat into a monthly shopping list and a grocery budget. It works for any store and any diet; nothing is built in except an example plan you can load to see how it works.

1. **Add what you buy.** For each item, enter what a pack is (a bag, a 12-pack…), how much is in it and what it's measured in (6.5 lb, 12 each, 135 tbsp…), and the price. Use **Extra a month** for things you use but don't cook with, like coffee or snacks.
2. **Add your meals.** Pick the items one serving uses and how much of each, and how many times a month you eat it (shortcuts for every day, workdays, weekends or once a week).
3. **Read the list.** For every item you see how much you need a month, how many packs that is and how many to buy, or how long one pack lasts for things like rice and oil. Totals show the cost a month, a week and a day.
4. **Keep prices current.** Type a new price straight into the list after a shopping trip and every total updates.
5. **Fit it in your budget.** Enter a monthly grocery budget to see if you're over or under. Pick your groceries category and add anything else paid from it each month (toilet paper, cleaning supplies). Turn on **Fill in this category's budget from this plan** and choose the month it starts: the category's budget becomes the grocery total plus what you added, and it follows along whenever you change a price or meal. Months before that keep their own budget, and turning it off keeps the last amount. The Budget page marks the category **from Groceries**.

**Recipes and your week's meals live in A Better Health Tracker.** The recipe steps, calories and protein, and the This week plan of what to make each day moved to [A Better Health Tracker](https://github.com/SeanwithanAI/A-Better-Food-Tracker) on 2026-12-01, next to your food diary, where a planned meal logs in one tap. Here each meal is what it uses and how often, which is all the shopping list and budget need. To bring an existing plan over, import your ledger backup or a plan file (**Import / export → Download plan**) in the Health Tracker.

**Meals for guests.** Tick **For guests** on a meal (pizza or snacks for when people come over) and its cost counts in your groceries; the Health Tracker leaves it out of your own week.

**What a meal costs.** Tap any meal to see its ingredients for one serving and what it costs a serving and a month. **Edit meal** changes them. The **A meal** total shows the average cost of a meal across your plan.

**Sharing a plan.** **Import / export** downloads your plan as a file someone else can import (add it to their plan, or replace theirs), or the shopping list as a .csv for a spreadsheet. Your plan is also saved with the rest of your ledger and included in every backup.

## Getting started

**Option 1: open the file.** Download the newest `A_Better_Ledger_<date>_by_SeanwithanAI.html` (or `…_<date>_mkN_by_…` for a later release that day) and open it in any modern browser. Click **Import from Actual Budget** or **Start with an empty account**.

**Option 2: host it on PageVault (recommended).** Install it as an app in [PageVault](#hosting-on-pagevault) on your own server. Your ledger is then saved on your server, follows you to any device, and each family member gets their own private ledger.

## Opening the file on your devices

**Easiest: the web link.** Open **[seanwithanai.github.io/A-Better-Ledger](https://seanwithanai.github.io/A-Better-Ledger/)** on any phone, tablet or computer. It's this same app, served by GitHub, and it always has the newest version. Nothing is sent anywhere: your data is saved in that browser on that device, just like the downloaded file. On iPhone or iPad, open it in Safari, tap **Share** (on iOS 26 and later, tap **•••** first), then **Add to Home Screen** to keep it like an app. On Android, use Chrome's **⋮ → Add to Home screen**.

Prefer to keep your own copy of the file? The steps below cover that.

The app is one self-contained `.html` file: no install, no account, nothing else to download. Download `A_Better_Ledger_<date>_by_SeanwithanAI.html`: open it in the file list above, then use the **Download raw file** button (↓) at the top right of the file view.

**Desktop (Windows, macOS, Linux)**
1. Download the file and move it somewhere permanent, like Documents.
2. Double-click it. It opens in your default browser (Chrome, Edge, Firefox, Safari and Brave all work).
3. Bookmark it, and always open it the same way: same file, same place, same browser. Your data is saved in that browser for that file, so a copy in another folder or another browser starts empty.

**iPhone and iPad**
**Because of iOS, an HTML file saved on your iPhone or iPad can't be opened in Safari.** iOS doesn't offer Safari as a way to open it, and tapping the file in the Files app only shows a preview with the buttons turned off. Use one of these instead:
- **The web link (recommended).** See above.
- **PageVault.** Open the app's PageVault link in **Safari**, then tap **Share** (on iOS 26, tap **•••** first, then **Share**). Scroll down the list and tap **Add to Home Screen**. If it isn't there, tap **Edit Actions** at the bottom of the list and add it. It then opens like a regular app, and your data is saved on your server and syncs with your other devices.
- **Microsoft Edge (may work).** Save the file to the Files app, then try opening it with Edge (in Files, open the file, tap **Share** and choose **Edge**). Keep backups: data saved this way can be lost if Edge clears its storage.

**Android**
1. Download the file in Chrome.
2. Open it from Chrome: **⋮ → Downloads** and tap the file (or from the Files app, **Open with → Chrome**).
3. Open it from Chrome's Downloads each time. A home-screen shortcut to a downloaded file may stop working after Chrome restarts.
4. Turn on backups (the app reminds you every 7 days), or use **PageVault** and **⋮ → Add to Home screen** so your data lives on your server instead.

**Moving to another device:** download a backup in the app, open the same version on the new device, and restore the backup there. With PageVault there's nothing to move.

## Where your data is stored

| Opened from… | Saved to | Status shown in the app |
|---|---|---|
| **PageVault** | Your own server, separately for each signed-in person. Nothing is kept in the browser. | *Saved to your server* |
| **Shared with a partner** | In PageVault, a shared space on your server that both of you use. In a local file, this browser plus the share file you swap. Shared items aren't in your own backups, since they belong to the household. | *Up to date* (at the top of each page) |
| **A local file** | This browser only. Saved in the browser's large storage, along with attachments, with room for years of data; the app asks the browser to keep it rather than clear it to free up space. | *Saved on this device only* |

When data lives in only one browser, the app reminds you every 7 days to download a backup.

**Conflict protection (PageVault):** if the ledger is open on two devices, an out-of-date screen can't overwrite newer data. It asks you to reload instead.

## Hosting on PageVault

PageVault watches this repository and installs new versions automatically (or with one tap). Each update keeps the app's link and everyone's saved data. Releasing a new version is just adding the new file here; see **Versioning** below.

## Versioning

Only the newest release is kept in the repo: `A_Better_Ledger_2026-12-26_mk2_by_SeanwithanAI.html`. Each new release replaces it, and `docs/index.html` (what the web link opens) is updated to match. Your data isn't stored in the file, so moving to a new release keeps it (if you use the downloaded file, open the new one the same way as before, in the same browser, and download a backup first to be safe).

Releases are named with their date. The first release of a day is just the date; later releases that same day add `mk1`, `mk2`, `mk3`… (the count starts over each day). The version is also shown inside the app.

### Changelog

Every release so far, newest first. Older releases are listed for reference; only the current one is available to download.

| Version | Notes |
|---|---|
| **2026-12-26 mk2** | **Ask AI about your data.** A new **Ask AI** button turns a question and a short summary of your data into text for any AI chat, with example questions to start from. Account names, single transactions, who you paid and notes stay out; accounts and bills become codes like "Bill A"; and amounts are rounded. The month-by-month forecast is worked out by the app, so the AI reads it instead of doing the math. You choose what to share and see the exact text before you copy it. |
| **2026-12-26 mk1** | **Clearer wording on Safe to move to savings.** The card now names your tightest day ahead, how much would be left after that day's bills, whether pay is still coming in that day, and when you can next move money. The minimum you keep is now called your cushion everywhere. The amounts are worked out the same way as before. |
| **2026-12-26** | **See a whole day on the Recurring calendar.** Click a day to list everything on it, including items hidden behind "+1 more", with the day's totals. Pick an item in the list to edit it. |
| **2026-12-24** | **Safe to move to savings.** Recurring now shows how much you can move out of checking today, how much has to stay for upcoming bills, and how much more you can move after each of your next paydays. It looks ahead at paychecks, recurring bills, unpaid card charges and everyday spending, and always keeps a minimum you choose. Add **planned spending** (gas every week, a dinner on Saturday) and the money is held until that day, using up its category's budget first; it never adds a transaction. Overview shows the short answer. **50/30/20 in Life plan.** "Does it fit your income?" now shows needs, wants and what's left to save as shares of take-home pay for each of the next 5 years, using the same percentages and categories as the Budget page. Housing and car limits join the same table once you plan a house or car, and the fine print is tucked under "How this is measured". |
| **2026-12-22 mk2** | **Simpler example pay.** Future pay starts new setups with round example numbers and plain range and rating names. Pay settings you've saved are unchanged. |
| **2026-12-22 mk1** | **No more Google Fonts, and a Future pay fix.** The app now uses your device's own system font, so opening it no longer contacts Google. Text may look slightly different. Opening **Future pay** for the first time no longer replaces your expected income with its example salary: it's only sent to your budget once you turn on **Fill in expected income on the Budget page**. If you already use that, nothing changes; if you never entered your salary there, turn it off and check your expected income. |
| **2026-12-22** | **Within your means, and Auto-budget.** The Budget page now measures your budget against the 50/30/20 rule (needs, wants, savings) with percentages you can change, and warns when you're over your income or under your minimum savings rate. **Auto-budget** replaces the fill from 3-month average button: it builds a budget from your past spending, keeps needs and bills, trims wants to protect your savings, and shows a preview before anything changes. |
| **2026-12-19 mk2** | **Life plan measures against take-home pay.** Housing (mortgage or rent, property tax, home insurance) is checked against 30% of take-home and everything car-related (payments, insurance, gas, upkeep) against 10% of take-home. The most house and car that fit use the same limits. |
| **2026-12-19 mk1** | **Split transactions and fairer household splits.** Split any purchase into several categories from its editor; the parts stay together, show a **Split** tag, and count as one charge for bank matching and duplicate checks, so purchases bank sync added can be split too. Households can split shared costs **by take-home pay**. Mark personal categories (mortgage, utilities) as **household bills** and choose a **contribution** category for money you send your partner: those payments count toward who's put in what, and the household card suggests a monthly amount for one person to send the other. Only a short summary of those payments (date, amount, payee), and your monthly take-home when splitting by pay, is shared; never your other personal transactions. |
| **2026-12-19** | **Bank sync: slow banks.** If your banks take too long to answer, bank sync tries once more on its own after 20 seconds, and otherwise says what happened instead of **no answer from the server**. Works best with PageVault 2026-12-19, which waits up to 2½ minutes for your banks. |
| **2026-12-16** | **Does it fit your income?** Life plan now checks each year against the usual guidelines, using gross pay from Future pay (and your spouse's): housing up to 28% and all debt up to 36% (the 28/36 rule), and everything car-related up to 10% with 20% down and a loan of 4 years or less (the 20/4/10 rule). The new house and each car show whether they're within the guideline and about how much fits, and the summary at the top calls out anything over. |
| **2026-12-15 mk2** | **Life plan.** A new Planning page forecasts your monthly budget for the next 5 years with a spouse, kids, a new house and new cars: what's coming in, what's going out and what's left each year, the tightest year, and a chart of each year at a glance. Each child can have daycare, grandparents or a parent at home; selling your current home ends its budget lines; a new car can replace your current car payment. |
| **2026-12-15 mk1** | **Bank check fix.** While a payment you entered is still on its way, the check no longer also flags older transactions the bank posted a day or two before the stretch it looks at (like interest posted at month's end that you entered a couple of days later). |
| **2026-12-15** | **Bank check: matching totals match.** When an account's balance already agrees with the bank (counting pay over time plans), it shows **Matches the Ledger**, however the bank dated or split the transactions: a charge it posted a day or two earlier than you entered it, one payment where you entered two, or plan fees it lists separately. |
| **2026-12-10 mk1** | **See what's pending.** Charges still pending at your bank show in a **Pending at your bank** list at the top of Transactions, with the merchant, card, amount and likely category. They don't count toward your budget or balances until they post. Tap one to set its name and category; when it posts it's added with your choices, even if the amount changed (a tip, a gas station hold), with a note of the pending amount. |
| **2026-12-10** | **Bank sync adds the easy ones for you.** When you've filed a payee the same way before, its new transactions are added automatically with that category and your own name for the payee, and Transactions and Overview list what was added. New payees, transfers and possible duplicates still wait in the inbox, and the category you pick there is remembered for that payee next time. Turn it off under Accounts → Bank sync. |
| **2026-12-09 mk5** | **Budget to the cent.** On Budget, what you've spent and what's left (or over) now show cents, for each category, each group and the total, so going over by 20 cents shows as −$0.20 over. Budgets that come from bills, pay over time, Groceries or Future pay show cents when they have them. |
| **2026-12-09 mk4** | **Bank balances match when they should.** The bank check now sets aside your recent transactions the bank hasn't posted yet (like a card payment still on its way, or pending there) and says which ones. For cards with pay over time plans, it adds what's still owed on the plans, since the bank's balance includes them. Each plan can hold its balance from your card's app, or one tap sets them from the bank. Bank payments that take up to two weeks to post are caught as possible duplicates. |
| **2026-12-09 mk3** | **Bank sync starts when you say.** When you match a bank account to one of your Ledger accounts, pick **Bring in from** (today by default). Nothing dated earlier is ever brought in, so linking accounts you already keep by hand leaves their history and balances alone. Pick an earlier date to fill a gap instead. |
| **2026-12-09 mk2** | **Share with your partner, split bills, and bank sync.** Any budget category can be **split** with a partner: enter the whole bill and your share; your budget and what's left for savings count your share, with the whole bill beside it. Set up a household (Accounts → Share with your partner) to share joint accounts, their transactions and a household budget, while your own accounts stay private. Shared items have a purple Shared tag and edge, every page can show everything, just yours or just what's shared, and the household budget shows each person's share. A "who's put in what" summary tracks each person's agreed split and who's behind. In PageVault, each of you signs in separately and changes sync on their own (needs PageVault 2026-12-09); in a plain file, you swap a share file. **Bank sync** (PageVault) brings in bank and card transactions through SimpleFIN Bridge into an inbox you review, with suggested categories and duplicate checks. |
| **2026-12-09 mk1** | **Tap charts on your phone for details.** On a phone or tablet, tapping a bar, line or cash-flow band shows the same details a mouse shows on hover, and they stay until you tap somewhere else or scroll. Where clicking opens something (a month in Transactions and Cash flow, a category in the flow chart), the first tap shows the details and a second tap on the same spot opens it. With a mouse, hovering still shows details and clicking still opens. |
| **2026-12-09** | **Raises by performance rating, and payday settings.** Future pay can now base each raise on a performance rating: enter the raise % for every rating and stage from your employer's chart, pick the rating you usually get, and choose a different rating for any year right in the raise table. The next-raise summary names the rating, and the ranges card shows the range of raises by rating. **Your pay** also gets payday settings: one of your paydays (it shows the weekday), any two days of the month for twice-a-month pay or the day for monthly pay, a choice for paydays on weekends and bank holidays, and the next four paydays. Expected income, take-home and the tax refund follow these dates. |
| **2026-12-01** | **Recipes and the week plan moved to A Better Health Tracker.** The Groceries page keeps the shopping list, prices, budget and each meal's ingredients and times a month, so your grocery budget still works itself out. Recipe steps, calories and protein, and the **This week** plan now live in A Better Health Tracker, next to the food diary; it imports them from a ledger backup or a plan file. Plan files still include anything an older plan had. New **A meal** total: the average cost of a meal. |
| **2026-11-25 mk4** | **Backup reminders on phones.** The 7-day backup reminder is now checked again whenever the app comes back on screen, and every hour while it stays open. A tracker added to a phone's Home Screen is usually resumed instead of reloaded, so before this the reminder could be missed for weeks. **Remind me tomorrow** now ends the next day even if the app was never closed. |
| **2026-11-25 mk3** | **Itemized deductions in Tax refund.** Enter your mortgage interest, property taxes, donations, medical costs and overtime pay, and each year the estimate uses whichever is bigger, itemizing or the standard deduction, for federal and your state separately. Federal includes your state income tax and property taxes under the SALT cap, the 2026 donation rules and the overtime deduction; Minnesota itemizing leaves out state income tax and gives non-itemizers its donations subtraction. Also adds state tax credits and moves IRA, HSA and student loan interest to **Other adjustments**, which lower both federal and state income. |
| **2026-11-25 mk2** | **Match your paystub, and residency.** Future pay's **Paycheck details** has a new **Match your paystub** section: type in the federal, state, Social Security, Medicare and paid-leave amounts from a regular paycheck and each tax is adjusted to match, as a percentage so it stays matched as your pay changes. Take-home pay, expected income on the Budget page and the tax refund all use the matched amounts. In **Tax refund → Tax rules** you can now say whether you lived in the state all year, part of the year or not at all; part-year residents and nonresidents pay the state's tax on the share of income earned there. |
| **2026-11-25 mk1** | **Tax refund.** A new **Planning → Tax refund** page estimates your federal and state refund, or what you'd owe, for this year and the next two. It adds up the withholding on every paycheck from Future pay (your salary on each payday, W-4, deductions and state settings), then works out the tax you'd really owe on the year's total: the 2026 federal brackets and standard deduction, Minnesota's 2026 brackets and standard deduction ($15,300 single, $30,600 married), or your state's yearly brackets. Later years grow with your Future pay inflation setting. For this year, enter your latest paystub's year-to-date wages and withholding, plus another job's if you changed jobs, and only the paychecks after it are projected. You can add other income (it shows your interest from the last 12 months), extra deductions and credits. Years with 27 paydays are called out, and it suggests W-4 or W-4MN changes to bring the refund near $0. **Tax rules** lets you type in new brackets and standard deductions when they're announced (federal and state), or change your filing status or the state on your return. A year you save is used for later years too, grown for inflation, until you save a later one, and **Undo** goes back to the built-in rules. |
| **2026-11-25** | **Savings goals.** On the Accounts page, tap **+ Set a goal**, pick an account (like your savings account), and enter the balance you want to reach, with an optional name and a month to reach it by. The goal shows your progress and when you'd reach it two ways: **on your budget** (what's budgeted to go into the account each month, minus bills paid from it, including bills you save up for there) and **at your recent pace** (the account's average change over its last 6 full months). With a reach-by month, it tells you if you're on track or how much more to save each month. You can also link the savings category whose money goes into the account right from the goal. |
| **2026-11-22 mk2** | **A week plan for your meals.** The Groceries page now opens with **This week**: pick a day to see its breakfast, lunch, snack, dinner and anytime items with their calories, plus a **Next up** card for the meal to eat next. Snacks or meals planned less than daily alternate through the week, the day's prep is called out (like a Sunday batch cook), and you can tap any meal to see the recipe or swap it for that day. Works on phones. |
| **2026-11-22 mk1** | **Groceries fills in your budget.** On the Groceries page, pick your groceries category, add anything else paid from it each month (like toilet paper), and turn on **Fill in this category's budget from this plan**. From the month you choose, the category's budget is the grocery total plus that amount, and it updates when you change a price or a meal. The Budget page shows it as **from Groceries**; earlier months keep their own budget, and turning it off keeps the last amount. |
| **2026-11-22** | **Groceries.** A new **Groceries** page under Planning. List what you buy with its pack size and price, then add your meals: the ingredients for one serving, how many times a month you eat it, optional calories and protein, and the recipe steps. Mark a meal **For guests** (like pizza when friends come over) and it counts in your grocery cost but not in your calories and protein. The shopping list fills in how much of each item you need a month, how many packs to buy (or how long one lasts), and the cost, with totals for the month, week and day and your daily calories and protein. Edit any price right in the list and the totals update. Set a monthly grocery budget to see if you're over or under, and pick your groceries category to set its budget to the plan's total, plus anything else that comes out of it (like toilet paper). **Import / export** downloads the plan as a file to share or move, or the shopping list as a .csv; there's an example plan to start from. |
| **2026-11-20** | **Bills you save up for count as savings.** When a savings category gets whatever is left over, the money you put aside for annual and twice-a-year bills (in a group that sets money aside in a savings account) now shows as savings, not spending. The Budget banner reads like "$3,519 to spending and $960 to savings ($341 of it for bills you save up for)", the **Saved** tile's plan includes the bills, and money moved into that account for the bills this month counts as saved. The amount left over for savings itself is unchanged. |
| **2026-11-19** | **Save extra on top of your bills.** A category that saves up for its bills can now also put aside a set amount every month, for costs without a set bill (like car repairs). Tap the category on the Budget page, or **+ Save extra each month** under Recurring → Bills in your budget, and enter the amount. The category's budget becomes its bills ÷ 12 plus the extra, it rolls over with the rest, and it shows as "+ $68 extra" on the Budget page. The check that the money will be there for each bill doesn't count the extra, so it stays set aside for those other costs. |
| **2026-11-16 mk5** | PageVault save status is accurate: a change on its way now shows **Saving to your server…** instead of briefly saying **Can't reach your server**, which only appears if a change still hasn't gone through after 10 seconds. |
| **2026-11-16 mk4** | **No attachment size limit, and backups include attachments.** Receipts and files of any size can be attached (the 20 MB limit is gone). When transactions have attachments, **Download backup** makes a .zip with your data and every attachment, so they come along when you restore on another device or into PageVault; restoring puts them back. Big files are added without loading them all into memory. Without attachments the backup is a plain .json file, as before. The app asks the browser to keep its data, and says so plainly if the browser ever can't save. |
| **2026-11-16 mk3** | **Use it online.** The app now has a web link, [seanwithanai.github.io/A-Better-Ledger](https://seanwithanai.github.io/A-Better-Ledger/), that works on any device, including iPhone and iPad, and always has the newest version. The preview shown when the file can't run points to it. |
| **2026-11-16 mk2** | The preview now says plainly that, because of iOS, an HTML file saved on an iPhone or iPad can't be opened in Safari, and points to PageVault instead. |
| **2026-11-16 mk1** | The preview shown when the file can't run (like in the iPhone Files app) now explains how to open it on a computer, Android, iPhone and iPad. |
| **2026-11-16** | **Privacy clean-up.** No card names or paycheck amounts are built in any more: new installs start with neutral take-home defaults, and Monarch imports match a card like “Visa Signature (...1234)” to an account you already have with that name. Your saved accounts, cards and pay settings are unchanged. |
| **2026-11-15 mk3** | **Monthly bills count too.** Recurring monthly bills (like phone installments and subscriptions) can be counted in their category's budget alongside the annual ones, with a one-tap **Count them** on Recurring. **Savings gets what's left:** turn on *Save whatever is left over* for a savings category and its plan becomes the month's income minus everything else you've planned, so raising a category lowers savings automatically. |
| **2026-11-15 mk2** | Same as 2026-11-15 mk1, re-released so PageVault picks up the update. |
| **2026-11-15 mk1** | **Saving up for bills.** Mark an annual, twice-a-year or every-few-months recurring bill as **Save up for it every month**: its category's budget becomes the yearly total of those bills ÷ 12 and rolls over, so the money is there when it's due. A **Saving up for bills** card on Recurring shows each category's monthly and yearly amounts, what's set aside, and whether you'll be short before the next bill, with a one-tap catch-up. |
| **2026-11-15** | **Phone keyboard fix.** Pop-up forms now fit above the on-screen keyboard and keep the field you're typing in visible, instead of sliding it out of view on iPhone. |
| **2026-11-14 mk1** | **Download app + data (.zip)** replaces Download this app: one click gives a zip with the app's HTML, your backup and a how-to-restore note. |
| **2026-11-14** | **Download this app** in **Data → Back up**: the HTML file for this version, to keep or run on its own. |
| **2026-11-13 mk1** | Card payments as pending: ticked cards show their next payment as a pending payment on the account you choose. You'll see *−$X pending · $Y after* under that account's balance on Accounts and Overview, and pending rows with running balances at the top of its transactions. Replaces the payoff preview box. Nothing is recorded until you use **Pay**. |
| **2026-11-13** | Credit card payoff preview: tick the cards you'd pay, pick the account it comes from and *Next payment* or *Full balance*, and add any pending charges your bank shows that aren't in the ledger yet. *If you paid these now* shows that account's balance after paying (red if it isn't enough), and Overview shows the same number. Preview only, nothing is paid. |
| **2026-11-12 mk2** | Pension autofills from Future pay. Choose what it's based on (final year, or highest 3, 4, 5, 8 or 10 years). The pension shows a yearly amount when it starts plus the same in today's money, on both Retirement and Future pay. *At retirement* adds today's-money values for your final salary, the average and each year. Retirement tiles say which are in today's money, and *Needed at retirement* also shows future dollars. |
| **2026-11-12 mk1** | Future pay projects to your retirement: an *At retirement* card (age and retire age shared with Retirement), salary when you retire, and the average of your last 5 years, broken out year by year. A *To retire* view runs the chart and raise table through retirement. The Retirement calculator can use that 5-year average for the pension (*Use my Future pay projection*) instead of a flat raise %. |
| **2026-11-12** | Future pay works for every state: pick your state (all 50 + DC, 2026 brackets), state filing status, Head of household, W-4 Steps 2–4, Social Security wage cap and on/off switch, any retirement plan (pre-tax or Roth), state paid leave and local income tax. Minnesota keeps its exact formula; older saved settings carry over. |
| **2026-11-11 mk6** | Saves to the PageVault server (data and attachments) when hosted there, with no browser copy. Behaves as before everywhere else. |

<div align="center"><sub>A Better Ledger · Budget and Planner · by SeanwithanAI</sub></div>
