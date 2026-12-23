<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

# health-reminder

[![Build and release](https://github.com/strongthium/health-reminder/actions/workflows/release.yml/badge.svg?branch=deploy)](https://github.com/strongthium/health-reminder/actions/workflows/release.yml)
[![Latest release](https://img.shields.io/github/v/release/strongthium/health-reminder?label=release)](https://github.com/strongthium/health-reminder/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

`health-reminder` is a Windows program that rings, and keeps on until you answer, when it's time to take a
medication, give an injection, change an IV bag, test your blood sugar, eat or drink, and tells you how much. For a pill it shows what
the pill looks like (its colour, shape, size, score line and imprint, from the description its manufacturer filed with
the FDA or, for a Canadian product, its Health Canada product monograph) and a photo of that very pill when one
exists, so you can check you're taking the right one. It can record a time-stamped video of each dose being taken, as
evidence.

It runs on Windows 10 and 11, is one file with nothing to install, and keeps everything on your computer.

<img src="docs/alarm.png" width="68%" alt="The reminder">

**[The manual](docs/README.md)** goes through every window, with what each part does and how to use it.

When something is due, it comes up in the middle of the screen, over everything, with a sound, until it's answered.
Here the dose of Adalat before this one was missed, so this one insists harder and says so, and there are 3 tablets
left.

## A tour

The pictures are of made-up sample data: someone on a blood pressure pill, metformin, vitamin D and insulin, testing
their blood sugar, losing weight slowly, cooking for one, exercising five days a week and cutting down on cigarettes.

### Today

![Today](docs/today.png)

The day by time, with what became of each (done, missed, still to come), and above it today's exercise and what's
happening in the kitchen: take the chicken out of the freezer, change its thawing water, start cooking. It follows
Windows' light or dark mode and accent colour.

![Today, dark](docs/today-dark.png)

### Reminders and medication

![Reminders](docs/reminders.png)

Every reminder with its times and amounts. A medication shows what the pill looks like, its DIN and prescription
number, and how many are left; with a week or less to go it says to refill.

![Editing a medication](docs/editor.png)

Adding or editing one: the pill's look, the DIN and Rx numbers, the times and the amount at each. **On hand** is what
you counted, **Refill received** adds a refill, and only doses marked taken come off.

![A DIN looked up](docs/editor-din.png)

Type a DIN, an NDC or a name and **Search**: Health Canada finds Adalat XL 30 mg, and the pill is drawn from the
description in its product monograph, quoted beside it.

### History

![History](docs/history.png)

What was done, skipped and read, day by day, with the readings and amounts; the filter shows medication, checks or
meals and drinks alone.

### Eat & drink

![Eat & drink](docs/eat-drink.png)

Height, weight, age, how active you are and the goal (here losing weight, at the safe pace for a BMI of 30.1) give the
calories and the water for a day, and how long it would take to reach a healthy weight.

![The day's plan](docs/eat-drink-plan.png)

The day of meals and drinks, each meal with an everyday idea in plain amounts: 2 eggs and 2 slices of buttered toast.

### Menu and kitchen

![Menu](docs/menu.png)

**I feel like…** lists recipes for one for the next meal, closest to its calories first, and first of all those that
use up what won't keep (the bread here).

![The week's menu](docs/menu-week.png)

What to use soon, and the week's menu: a recipe, just an idea, or decide on the day.

![Shopping for the week](docs/menu-shopping.png)

The week's shopping in the packs things are sold in, with what's left over: what to freeze, and what won't keep.

![Ideas from Claude](docs/menu-ideas.png)

With **Help from Claude** on, three ideas from what's in your kitchen, with what you'd need to buy (a sample answer
here).

<img src="docs/alarm-ideas.png" width="68%" alt="Other ideas from my kitchen, on a meal's alarm">

When it's time to eat, the meal's alarm asks for other ideas from what you have; **Have this** makes one the meal
(a sample answer here too).

<img src="docs/kitchen-choose.png" width="53%" alt="What do you feel like for dinner?"> <img src="docs/kitchen-thaw.png" width="53%" alt="Take the steak out of the freezer">

Kitchen alerts: what you feel like, for a meal left to the day; and taking the steak out of the freezer the night
before, timed back from the meal.

<img src="docs/cooking.png" alt="Cooking steps" width="40%">

The steps, at the side of the screen and over other windows: what it needs, ticked off, and timers that chime.

### Groceries and your kitchen

![Groceries](docs/groceries.png)

The shopping list. Amounts go in any unit; **Got it** takes what was bought and its price, and next time shows the
last price per litre or kilogram.

![Groceries from photos](docs/groceries-photos.png)

**From photos…**: Claude lists what's in photos of the fridge, the cupboard or a receipt. Fix what's wrong, then
**That's what I have**, **I just bought these** or **Put them on the list** (a sample answer here).

![Your kitchen](docs/groceries-kitchen.png)

Your kitchen: a running stock that the meals you cook take off, by where it's kept and then by group, a line each with
its picture, its brand, how much and its best-before. What's in doubt has a badge on its picture. A click on a line opens
it, to change its name, brand, packs, place, group and dates there, or to take off some eaten (which goes in the food
log) or thrown out. **Search** finds things on the list and in the
kitchen, and something new put away by hand asks where it goes. **Bought before** keeps what's been in the kitchen after
it's used up, to put the same thing back on the list.

<img src="docs/kitchen-picture.png" width="62%" alt="Picking a thing's picture by kind, and its colour">

Clicking a picture: another picture, by kind (containers, drinks, meat, bread…), and another colour.

<img src="docs/kitchen-check.png" width="49%" alt="Time to check the kitchen">

Once a week, when something's in doubt, a few minutes to count it.

### Exercise

![Exercise](docs/exercise.png)

Today's session, going out or staying in, with what you'll need; below it, the week against 150 minutes.

![The exercise plan](docs/exercise-plan.png)

The plan: the days, the time, how long, where you're starting from, and what equipment you have (none is needed).

<img src="docs/exercise-alert.png" width="51%" alt="Time to exercise"> <img src="docs/workout.png" width="40%" alt="Workout steps">

The alert at the time, and the steps with their timers.

### Smoking

![Smoking](docs/smoking.png)

Today against the goal, a day over the last week, the time since the last one and the cost; how long each takes and
when the air clears.

![Recalibrating the body](docs/smoking-steps.png)

Cutting down while the body recalibrates: one change a week, each with why it helps and how strong the evidence is.

<img src="docs/smoke-button.png" width="8%" alt="The smoking button">

The button that stays on top of everything: a click logs one, and the number is today's count.

### Stats

![Stats](docs/stats.png)

What stands out, worked out from the days before: medication missed, more missed than usual, more cigarettes than
usual by this time of day, cigarettes closer together, fewer drinks than planned, more calories than the plan.

![Stats, the charts](docs/stats-charts.png)

A bar a day for the reminders done, skipped and missed, the cigarettes, the time between them, the drinks and the
calories, over the last 7, 14 or 30 days. **Print** puts them on paper, or in a PDF, to take to a doctor. **Stop
tracking**, in **Settings**, is for when you're not following it for a while, and offers to start the stats afresh.

<img src="docs/log-food.png" width="62%" alt="Log food">

Food logged by hand, from the kitchen (it comes off what you have) or eaten out, with about how many calories.

### Settings

![Settings](docs/settings.png)

A sound for each group, getting louder, and how hard a reminder insists.

![More settings](docs/settings-claude.png)

The camera for video evidence, the units for drinks and groceries, how cold the fridge and freezer are, and Help from
Claude.

<img src="docs/close.png" width="45%" alt="Keep reminding you?">

Closing the window asks whether to keep running in the tray.

## What it reminds you of

| | |
|---|---|
| **Medication** | pills, injections (insulin and other pens and syringes), IV drips, liquids, inhalers, drops, patches and creams, each counted in its own unit: 2 tablets, ½ tablet, 14 units, 5 mL, 2 puffs, a bag |
| **Checks** | blood sugar tests, blood pressure, weight, or anything else; the reminder asks for the reading and keeps it |
| **Eating and drinking** | meals, snacks and water, planned for you from your height, weight and sex, to keep, lose or gain weight, with an everyday idea for each meal; or set by hand |

Beside the reminders: a **menu** for one person cooking for themself, with kitchen alerts timed back from each meal; a
**grocery list** that keeps what things cost and a running stock of your kitchen; **exercise** time set aside on the
days you choose; a **smoking log**, with a button that stays on top of everything, for cutting down step by step
while the body recalibrates; a **food log** for fast food and snacks, with calories; and **stats**, a chart a day of
it all, with a word when something stands out.

Each reminder has its own times and days, and its own amount at each time (2 tablets in the morning, 1 at night).
Everything due at the same time rings together: a blood sugar test, the insulin after it and the morning pills come up
in one window, and **Done with all** answers them at once.

For an injection it suggests the next site in your rotation (abdomen left, abdomen right, thigh...) and keeps the one
you used. For a check, the reading you type in is kept with the time, and the **History** tab lists them.

An **IV drip** rings for its bags rather than at times of day. Say what the line is and where it goes in (a PICC line in
the left arm, a port, an IV in the hand) and when it was put in, the bag's size and the pump's rate (or just how long a
bag lasts), and when this bag was started. It rings a while before the bag runs out, 15 minutes unless you say
otherwise, and shows the line and when the bag runs out. **Bag changed** starts the next bag from then, so a bag
changed late or early moves the ones after it, and the History keeps the line each bag went in by. Count the bags on
hand, and it says when it's time to get more.

## Using it

Download a zip from [Releases](../../releases/latest), or take the `.exe` straight from [`public/`](public), which
always holds the latest build: `health-reminder.exe`, about 3 MB, for Windows 10 and 11 on x64
PCs. It runs on the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) or a later one installed on the PC,
which Microsoft Update keeps patched. Without it, Windows offers to download it.

The program is small because it draws with what Windows and .NET already have: WPF, with Windows 11's own look (light
or dark, in your accent colour).

Run it; it needs no install.

1. Click **Add reminder** and choose what it is.
2. For a medication, type its name or, better, the number on the pharmacy label or the box: the **DIN** on a
   Canadian one (8 digits, like `02155907`) or the **NDC** on a U.S. one (like `0093-7663-56`). Either finds the exact
   product. Pick it and its strength; the name, unit and appearance fill themselves in, and for a pill it looks for a
   photo (below). The pharmacy's prescription (**Rx**) number can be kept with it, for refills.
3. Set the times, the amount at each, and the days, and **Save**.

When something is due, a window comes up in the middle of the screen, over everything else, with a sound. Answer each
item with **I took it**, **Snooze** or **Skip**, or all of them with **Done with all**.

Each kind of reminder can be told apart at a glance and by ear: it has its own colour (teal for medication, purple for
an injection, rose for a blood sugar test, blue for the other checks and for water, orange for a meal), across the top
of the reminder window, beside it in the lists and on its button, and each group (medication, checks, meals and drinks)
its own sound.

A dose that isn't answered keeps ringing until it's 12 hours old or the next dose of the same reminder is due,
whichever is first; it then counts as missed. A late reminder never asks for two doses of the same medication at once.

**Stop tracking**, in **Settings**, is for a stretch you're not following it. Until **Start tracking**, nothing counts as
missed, and meals, drinks, checks, exercise and kitchen alerts don't ring. Medication keeps ringing unless you untick
that, and what you answer or log yourself is still kept. Stopping offers to reset the stats, and **Reset stats** does it
any time: the stats and what's been missed then count from that moment. Your kitchen, groceries, reminders and settings
aren't touched, and nothing is deleted, so the **History** page and the medication on hand are as they were, and
**Count everything again** undoes it.

The **Today** tab lists the day by time, with what became of each. Closing the window asks
whether to keep `health-reminder` running in the tray or to quit, until you tell it not to ask again (**Settings**,
**Closing the window**, changes it). **Quit** in the tray icon's menu stops it too.

## Making sure it's noticed

Under **Settings**:

| | |
|---|---|
| **Sound** | one for each group: medication, checks, and meals and drinks (a chime, beeps and a bell to begin with). A chime, a bell, rising notes, beeps, an alarm clock, a siren, your own `.wav` file, or none, at the volume you set; ▷ tries it |
| **Repeating** | for each group, until answered or once (medication and checks repeat to begin with, meals and drinks sound once) |
| **Getting louder** | each time the reminder comes back, 15% louder, up to full volume |
| **Nagging** | **Gentle**: it comes up once. **Persistent**: every 30 seconds it comes back to the middle of the screen, in front of everything, and flashes in the taskbar. **Insistent**: every 10 seconds, shaking, its header flashing red, with every screen behind it darkened, and it can't be minimized. Only answering, snoozing or skipping puts it away |

Closing the reminder with its ✕ snoozes what's on it, so it comes back.

**After a missed dose** it insists more: when the dose before this one of a medication was neither taken nor skipped,
the alarm is a step more insistent than set (gentle becomes persistent, persistent becomes insistent), starts louder,
and says which dose was missed, and to take this one as usual rather than two to make up for it unless your doctor or
pharmacist has said to.

### How many are left

In a medication's editor, **On hand** is how many you have, typed in when you count them; **Refill received** adds a
refill. Only doses marked taken come off the count (not skipped or missed ones). The reminder's card shows how many are
left and for about how many days, and with a week or less to go, the card and the alarm say it's time to refill, with
the prescription number.

## Video evidence

A reminder can be set to **record a video** when it's answered, as evidence that the medication was taken (for a
carer, a clinical trial, or your own peace of mind). Answering it opens the webcam and starts recording at once, with a
preview; **Stop and save** ends it, or it stops by itself after the length set in **Settings** (a minute by default).
When several things are due together, one video covers them all.

Every frame carries the date and time, with the UTC offset, and what is being taken ("Metformin 500 mg: Take 2
tablets"), drawn into the picture before it is encoded, so the stamp can't be taken off without re-encoding. The video
is an H.264 `.mp4` (about 3 Mbit/s at 1280 × 720), saved in `videos\<date>\` in the data folder. Its SHA-256 is kept
with the dose when it is made; **Watch** in the History tab checks it again before playing, and says if the file has
changed since. The time is the computer's clock.

The camera is Windows' own (Media Foundation), so nothing else is needed. If Windows doesn't let desktop apps use the
camera (Settings > Privacy & security > Camera), it says so, and the dose can still be marked done without a video.

> [!IMPORTANT]
> `health-reminder` is not a medical device. Pill descriptions and photos come from manufacturers' labels and can be
> wrong or out of date, and your pharmacy may give you a different manufacturer's pill. If a pill doesn't match, ask
> your pharmacist before taking it. Don't rely on `health-reminder` alone for medication that is dangerous to miss.

## The photo of your pill

Labels on [DailyMed](https://dailymed.nlm.nih.gov/), the U.S. National Library of Medicine's copy of every drug label
filed with the FDA, describe each pill: colour, shape, size in millimetres, score and imprint. `health-reminder` draws
the pill from that. Many labels also give each product a photo, but a pharmacy's or repackager's label often doesn't,
so `health-reminder` looks in turn:

1. at the photo the product's own label gives it;
2. for a repackaged pill, at the label of the manufacturer's product it repackages (the label names its NDC);
3. at the other labels of the same drug and strength, found through its **RxNorm** concept (RxCUI), for a product with
   a photo and the same imprint, shape and colour: the same pill from the same maker. Up to 60 labels are read.

The photo it found, and the label it came from, are shown before you save. If none is found, the drawing is used, and
you can choose one of the label's other pictures by hand. **Don't use a picture**, under the picture, leaves just the
drawing.

For a strength or a maker its own label doesn't have, the same drug and strength from every other maker on DailyMed is
listed too, each pill drawn as its label describes it, to pick the one that looks like yours.

### Canadian medications

A name or a DIN is also looked up in Health Canada's [Drug Product Database](https://www.canada.ca/en/health-canada/services/drugs-health-products/drug-products/drug-product-database.html),
which lists every drug sold in Canada under its DIN, with what's in it and its form, but not what it looks like. For
that `health-reminder` reads the product's **monograph** (the PDF the database links to), finds the sentence that
describes the pill of that strength, and draws it from that. For Adalat XL 30 mg (DIN 02155907) the monograph says
"Round, convex, dusty rose in color and are imprinted with "ADALAT 30" on one side", and it is drawn as a pink round
tablet marked ADALAT 30. The sentence is shown, with a link to the monograph.

The database has no photos. To have one, pick, from the same drug and strength made for the U.S. (found through
RxNorm), the pill that looks the same as yours, if there is one; its label's photo is then used. Products that are no
longer sold are listed too, faded, since a pharmacy may still have them.

DailyMed, RxNorm and Health Canada need no account or key; all they are asked for is what you search for and the
labels, products, monographs and drug concepts that follow from it. A medicine on neither can be described by hand
under **Change how it looks**.

## Eating and drinking

The **Eat & drink** tab works out a day of meals and drinks from your sex, height, weight, age and how active you are,
and the times you get up and go to bed. It asks for sex, not gender, because energy and water needs follow physiology.

| | How |
|---|---|
| Energy | the Mifflin-St Jeor equation for resting energy (10 × kg + 6.25 × cm − 5 × age, + 5 for men, − 161 for women), times 1.2 (mostly sitting) to 1.9 (physical job or training twice a day); + 350 kcal pregnant, + 400 breastfeeding |
| Drinks | 80% of the day's total water, the rest coming from food: the U.S. National Academies' adequate intake (3.7 L for men, 2.7 L for women, 3.0 L pregnant, 3.8 L breastfeeding), or 30 mL a kilogram if that's more; + 250 to 750 mL for exercise, at most 4.5 L |
| Times | breakfast half an hour after getting up, dinner 3 hours before bed, lunch between them, a snack in any gap of 4½ hours or more; energy split 25 / 30 / 30 and 7.5 a snack. Drinks of about a glass, evenly from getting up to an hour before bed |
| Losing or gaining | a kilogram of body weight taken as 7,700 kcal, so 0.1 kg a week is 110 kcal a day less or more; the pace follows the BMI (below); a plan to lose never goes under 1,200 kcal a day for a woman or 1,500 for a man |

**Your weight** can be kept, lost or gained, at a safe, medium or aggressive pace. The further the BMI is from the
healthy range (18.5 to 24.9), the faster it can safely change, so what each pace means depends on it:

| BMI | Lose: safe / medium / aggressive | Gain: safe / medium / aggressive |
|---|---|---|
| under 18.5 | not planned | 0.25 / 0.5 / 0.75 kg a week |
| 18.5 to 20 | not planned | 0.15 / 0.25 / 0.35 kg a week |
| 20 to 25 | 0.25 / 0.35 / 0.5 kg a week | 0.15 / 0.25 / 0.35 kg a week |
| 25 to 30 | 0.25 / 0.5 / 0.75 kg a week | not planned |
| 30 and over | 0.5 / 0.75 / 1 kg a week | not planned |

The plan says how fast that is and, from outside the healthy range, about how many weeks to its edge. Losing or
gaining isn't planned in pregnancy or while breastfeeding. Weight changes can change the doses some medication needs
(for diabetes or blood pressure, say), so the plan says to tell your doctor.

Each meal comes with an idea of plain, everyday food in household amounts near its calories: *2 eggs, 2 slices of
buttered toast and a glass of orange juice*, *a turkey sandwich, an apple and a handful of baby carrots*, *a chicken
breast, a baked potato and a cup of broccoli*. No brands and no special shopping: the calories are typical ones for
the usual size, from the USDA's FoodData Central, rounded. Ideas change from day to day, **Other meal ideas** shows
more, the meal's alarm shows the day's, and **Add them to my grocery list** puts what they need on the list.

You see the plan before anything is set up; **Use this plan** turns it into reminders, and using it again replaces
them. The formulas are for adults. They are a starting point, not dietary advice: if a doctor has told you to limit
fluids (for heart failure or kidney disease, for example) or gave you a meal plan for diabetes, follow that instead.

### Measurements

Drinks are measured in millilitres, fluid ounces or cups, as **Settings** says, everywhere: on reminders, alarms and
the plan; they're kept in millilitres, so changing it changes nothing else. Liquid medication stays in what it's
dosed in.

## Menu and cooking

The **Menu** tab is for one person cooking for themself. It has 22 plain recipes for one, from everyday groceries,
each with its ingredients in the amounts they're used in (85 g of dry pasta, not cups of spaghetti), how long it takes
to prepare and cook, its steps, and for meat and fish the safe temperature to cook to (poultry 74 °C / 165 °F, ground
meat 71 °C / 160 °F, whole cuts and fish 63 °C / 145 °F).

- **I feel like…** steak or beef, chicken, fish, pork, pasta, eggs, something light, comfort food, something spicy,
  no meat, or quick: the recipes for the next meal that fit, closest to its calories first, and first of all those
  that use up something bought that won't keep. **Have it** picks it for that meal.
- **The week's menu**: for each weekday's breakfast, lunch and dinner, a recipe, *just an idea* (the meal's
  suggestion, no cooking), or *decide on the day*, which asks what you feel like that morning (the evening before, for
  breakfast).
- **Kitchen alerts**, timed back from the meal: *take the chicken breast out of the freezer* (into the fridge the
  night before, moved to before bed if it would fall in the night; or into cold water an hour ahead, with a reminder to
  change the water at 30 minutes), *it should be thawed*, *time to start*, and *time to start cooking*. A meal picked too
  late for the fridge thaws in cold water. They're on the **Today** tab too, and ring once, with the meals sound.
- **The steps** open at the side of the screen when it's time to start (or from **Steps**): what it needs, ticked off,
  and each step, with a timer for those that take time that chimes and brings the window forward. It can stay in front
  of other windows.
- **Shopping for the next 7 days**: what the menu needs, in the packs it's sold in (a dozen eggs, a 454 g pack of
  ground beef, 4 chicken breasts), with what's left over: fresh meat to freeze in portions the day it's bought, and a
  warning when part of a pack would spoil before it's used. **Use soon** lists what was bought that's near the end of
  how long it keeps.

## Groceries

The **Groceries** tab is a shopping list. Amounts can be typed the way the package says (`2 L`, `1 gallon`,
`500g`, `1½ cups`, `2 x 355 mL`, `2 lb`, `12`, `a dozen`), and every liquid is shown in one unit and every weight in
another: metric (mL and L, g and kg) or U.S. (fl oz and gal, oz and lb), from **Settings**. As each thing goes in the
cart, **Got it** takes the amount bought and, if you like, its price; the list then shows the price per litre or
kilogram (or gallon or pound, or each), and next time the same thing is on the list, what it cost last time.
**Done shopping** clears what's been bought; its prices are kept.

**Print**, beside **To buy**, puts the list on paper (or in a PDF) to take to the store: by section, as a store has
them (fruit and vegetables, meat and fish, dairy and eggs…, each thing where your kitchen keeps it), or as one list;
each with a box to tick, how much, what it cost last time if you like, and room to write what it cost now. Empty lines
at the end are for what you think of there.

A whole line can go under **What**, the way the package says it. `Bick's Gourmet Tangy Dill Relish 370 ml` reads as
Gourmet Tangy Dill Relish, by Bick's, 370 mL, and the line under the boxes shows how it reads as it's typed. An amount
with a unit is taken from either end, and a brand from either end once it's been seen. What could be read another way
(a bare number, as in `Area 51`, or a first word like `Shepherd's`) is asked about first, and a name there's been before
stays whole, so `7 Up` stays `7 Up` once it's known.

**Bought before** keeps everything that's been in the kitchen, by name and brand, after it's used up and taken off:
how much came the last time and what it cost, how many times it's been bought, and how much of it there is now. It
shows what's run out (**Show all** shows the rest), each with **Add to list**, which puts the same one back on the list,
its brand and as much as last time; bought, it's put away the way it was kept, with its picture and what one weighs.
The **✕** takes something out of it until it's bought again. Renamed in the kitchen, it keeps its history under the new
name, and the list and the prices paid go with it. When the list looks to have things left over (never bought, not in
the kitchen, never logged as eaten) or a name spelled two ways, **Have a look** shows them, ticked, and **Tidy it** takes
out what's still ticked.

**Search** at the top shows only what matches, on the list, in the cart, bought before and in the kitchen, every place opened: a name
or a brand ("pep" finds Pepsi and red peppers, "diet pep" just Diet Pepsi), or the start of the kind of food it is
("pasta" finds the spaghetti and the rotini, "meat" what's in meat and fish). **Esc** or the **✕** shows everything
again.

### Your kitchen

What's bought (**Got it**), what's in grocery photos, and what's added with **I have it** goes into **your kitchen**:
a running stock, kept in each thing's own unit (eggs by the egg, bread by the slice, a loaf being 20; ground beef by
the gram; milk by the millilitre), with when it's best used by. The meals cooked take off what their recipes use:
**Cooked it** in the steps at the side of the screen, or marking the meal eaten when the menu had a recipe for it,
once a meal either way (Claude's ideas come off by name). The menu's shopping, **Use soon** and Claude's ideas go by
it.

**Where it's kept.** The kitchen is shown by place (**Freezer**, **Fridge**, **Pantry**, **Cupboard** and
**Counter** to begin with), and in each by group: fruit and vegetables, meat and fish, dairy and eggs, beverages
(pop, juice, milk, cream), bread, meals and leftovers, dry goods (pasta, rice, cans), snacks, condiments and spreads,
and spices. Each thing is a line: its picture, its name and brand, how much, its best-before, and a box to count it;
what's in doubt has a badge on its picture. **Sort** puts each group by name, best-before, newest or oldest, or brand.
Where it goes and its
group come from its name ("Coke" is a beverage in the pantry, "Garlic powder" a spice in the cupboard, "Frozen
broccoli" a vegetable in the freezer, "Cheez Whiz" a spread in the fridge), and so does its picture: over seventy, from
a pop can, a jug or a glass container to ground beef, a bagel or a pie, in the colour its name says (red for Coke,
blue for Pepsi). Meat pies, French fries, hash brown patties and diced hash browns have pictures of their own, and so
does pasta by its shape: spaghetti, elbow macaroni, penne, rotini, shells and bow ties, and a plate of it made.

**Put away by hand.** What comes in with **Got it** or **I have it** asks, the first time, where it goes: a button
for each place, the one its name says first in line (**Enter** takes it), and the group it's shown with. With some of
it there already, it asks too whether to add it to that, or to keep it apart as a bag of its own: a 900 g bag and a
1.5 kg one of the same thing are two lines, each with its own place and dates (**Enter** keeps what's weighed or
poured apart, and adds what's counted, like eggs or cans). Next time it's put away the same way without asking.
**Cancel** puts nothing away, and leaves what was on the list still to buy.

**Two of a thing.** An opened line splits part of it off as a bag of its own (**Split it off**, with how much), or
puts the others of its name back with it as one; either way, what's bought of it next time goes the same way. A recipe
takes from the bag that's best used first, then the next.

**Some used.** An opened line takes off a portion as it's used: type how much under **Used some** (a serving is filled
in: 60 g of rice, 1 egg; 1 of what's weighed is a serving) and press **Ate it**, which puts it in today's food log with
about its calories, or **Threw it out**, which doesn't. The line says what's left. Taken out of the food log, what was
eaten goes back. A weight of something counted (50 g of a bag of chips) comes off by what one weighs: a piece, or a
whole pack when that's what's counted (**Weighs or holds**, with **a pack**), or roughly a usual one (an egg, a slice);
when that isn't known, it asks rather than taking off nothing. What was eaten before it was in the app, or what's left
after some went bad, is typed in **How much is left**.

**Places**
adds more and names them (a **Deep freezer** beside the fridge's freezer, a **Garage fridge**), orders them, and
takes them away; what's in a place taken away goes where its kind goes. A place's heading folds it away.

Clicking a thing's picture changes the picture, picked by kind (containers such as a bottle, jug, carafe, carton, sack,
envelope or glass container; drinks; meat and fish; bread such as a loaf, baguette, bun or bagel…), and its colour (any
colour, with **More colours…**).

**A line opened.** A click on a line opens it in place: its name, a second name for which one it is (a brand:
**Schneiders**), the place it's kept and its group, and how much there is with the packs it's in and what one weighs:
*2 in 1 box, 200 g each* makes 400 g; *8 in 1 pack, a 500 g pack of 12* makes a hot dog about 42 g and 333 g left.
Its dates are there too: when it was added, when it went into the freezer, and its best-before. What's typed is kept
when it's left.

**Moving things together.** **Pick** puts a box on each line (and **pick all** on each group); what's picked moves to
another place, goes into another group, or comes off, all at once. A line, or what's picked with it, can also be
dragged onto another place.

**Best before.** Each thing's best-before is worked out from when it was added, for as long as it keeps where it's
kept (chicken breasts 2 days in the fridge, eggs 4 weeks, butter 2 months, bread 6 days on the counter; cans, rice and
pasta keep). Any of them can be set to another date, and **Usual date** puts it back. Moving the day it was added, or
the day it went into the freezer, moves the best-before with it, unless that was set by hand.

**The freezer.** Moved to a freezer, the best-before is from that day, for as long as it's at its best frozen at
−18 °C (0 °F): 9 months for chicken breasts, 6 for steak, 3 for ground beef, bread and milk, 2 for salmon (from the
USDA's FoodKeeper). Frozen food stays safe longer than that, but drier and blander. What's sold frozen (vegetables,
berries, hamburger patties) goes straight in; what a photo shows in the freezer does too. Moved from one freezer to
another, it keeps the day it went in. Moved out of the freezer, it's thawed, and keeps from then as it does fresh: a
day or two in the fridge for meat. Lettuce, salad greens, cucumbers and potatoes don't freeze well, and say so.
Claude's meal ideas know what's frozen.

**The fridge and freezer.** In **Settings**, how cold they're set, in °C or °F: 4 °C (40 °F) and −18 °C (0 °F), the
North American standard, to begin with. Warmer, food keeps less long, and the dates are shortened: roughly half as long
in the fridge for every 5 °C (9 °F) over 4 °C, as bacteria grow faster, and half as long in the freezer for every 4 °C
(7 °F) over −18 °C. A warning says so, and when the freezer is too warm to keep food frozen solid. A colder setting
isn't taken to keep food longer.

Counts drift, so what's in doubt has a badge on its picture: an amount read from a photo, more used than was counted, or not
counted for two weeks. Each thing can be counted on the spot (type what there is and **Set** it, say the amount is
right with ✓, or take it off as none left). **To check**, beside **Your kitchen**, shows just those, and each goes from
the list as it's counted. A time a week is set aside for it (Sunday at 10:00 to begin with): when something's in doubt,
an alert says what and about how long it takes, and opens the kitchen showing just those, or prints a list of them.

**On paper.** **Print**, beside **Your kitchen**, makes a list to take round the kitchen and write on: just what needs
checking, or everything, from the places you tick, by place and then by group, as the page has them. Each line has a
box to tick, what the program has (how much, when it was frozen, its best-before and why it's to be checked), and room
to write how much there is, the best-before on the package and its name as the package has it. A list of everything has
empty lines under each place for what's there that isn't on it. The pages show first, and print on any printer, or to
a PDF with **Microsoft Print to PDF**.

### Help from Claude (optional)

With your own [Anthropic API key](https://console.anthropic.com) saved in **Settings** (kept on the computer,
encrypted for your Windows account with DPAPI), Claude (Claude Opus 5.5, its Messages API called directly over HTTPS) can:

- **read grocery photos**: on **Groceries**, **From photos…** takes photos of the fridge, freezer, cupboard,
  groceries on the counter or a receipt, and lists what's in them, with amounts, where each is kept and how many days
  it's good for, named as the catalog names them. You check the list, fix what's wrong, and then: **That's what I
  have** (a photo of where they're kept: these are the amounts now), **I just bought these** (a receipt or a haul:
  added), or **Put them on the list**.
- **suggest meals from what you have**: on **Menu**, **Ask Claude** gives three ideas for one for the chosen meal and
  what you feel like, from what's in your kitchen, using first what won't keep, each with what it uses, what you'd
  need to buy (one click puts that on the list), and timed steps that open at the side of the screen.
- **swap a meal when it's time to eat**: on a meal's alarm, **Other ideas from my kitchen** stops the sound and
  asks for three other meals made only from what you have. **Have this** makes one the meal: the alarm and the menu
  show it, **Steps** opens its steps, and eating it takes what it uses off your kitchen.

Only the photos (made smaller first), the list of food in your kitchen and the meal's calories are sent, to Anthropic;
nothing about medication or health. What's used is billed to your Anthropic account. It's off until a key is saved.

## Exercise

The **Exercise** tab sets time aside on the days you choose, at a time and for 15 to 60 minutes, and plans each
session from what you have: nothing at all, or any of a bike, jump rope, resistance bands, dumbbells, kettlebell,
pull-up bar, mat, stairs, treadmill, exercise bike or rowing machine.

- **Cardio, strength and stretching** in turn (cardio and strength, two days a week or fewer).
- **Going out or staying in**, asked each time or set: going out is a walk, brisk walk, walk-jog or jog with its
  distance (*walk about 2.3 km (1.4 mi)*), or every other time a ride if there's a bike; staying in is moves in a room
  in timed rounds (marching, step-ups on a stair, jumping jacks, high knees), or the treadmill, exercise bike or rower.
- **From where you are, then forward**: it starts at the level you say (just starting, somewhat active, fit) and steps up
  every three weeks: walk, brisk walk, bursts, walk-jog, jog; sit-to-stands to squats; wall push-ups, then knee
  push-ups, then full ones; more rounds. Equipment swaps in (goblet squats and rows with dumbbells, band rows,
  kettlebell swings, hangs then chin-ups on a bar).
- **Alerts**: 15 minutes before, what it is and what you'll need (shoes, water, a mat, the dumbbells); at the time,
  going out or staying in, and **Start** opens the steps at the side of the screen, each with its timer, and **Done**
  logs it. **Not today** skips it. It's on the **Today** tab too.
- **The week** against the WHO's 150 minutes, with the calories each session used (METs from the Compendium of
  Physical Activities × your weight from **Eat & drink**).

It says to start easy and stop at chest pain or faintness, and to ask a doctor first with a heart, lung or joint
condition, in pregnancy, or after a long time inactive. When there are insulin or blood sugar reminders, it adds that
exercise can lower blood sugar: test before and after, and carry fast sugar.

## Smoking

The **Smoking** tab logs cigarettes, to see the pattern and cut down.

- **A button on top of everything** (switched on there) logs one with a click, shows how many today, and can be
  dragged anywhere; right-click it to undo or hide it. The tray icon's menu logs one too. A click counts once: a
  double-click, or another click within a second and a half, is the same cigarette. Under the mouse it says how long
  since the last one, and how many today against yesterday by the same time.
- **Timing** (optional): click when you light one and again when it's out. The page then shows the average time a
  cigarette takes, against the two weeks before, and when the smoke will have cleared from a room after the last one
  (roughly 2 hours with a window open, 5 or more closed; on clothes and hair, until they're washed). How long a
  cigarette takes shows how hard it's smoked (quicker usually means bigger or deeper puffs, which take in more), not
  how well the lungs work; it says so, and that a spirometry test measures the lungs.
- **The first of the day**, against when you get up (from **Eat & drink**): within half an hour is a sign of strong
  dependence.
- **Your brand**, cigarettes a pack and its price (for the cost a week), and the tar, nicotine and carbon monoxide if
  the pack prints them. No public database lists every chemical by brand, so the page shows typical amounts in one
  cigarette's smoke across brands (Health Canada's intense machine-smoking method) and what each does.
- **Cutting down, step by step**, rather than all at once: a goal of so many fewer a day each week (shown on the
  button), and alongside it, the body recalibrated one change a week.
- **Print**: the numbers, a chart of cigarettes a day and of the time between them, and each day's count, first and
  last, over the last 7, 14 or 30 days.

### Recalibrating the body

A craving isn't only habit or nicotine. The page explains what else the smoke does in the body: harman and norharman
in it block the enzymes (MAO-A and MAO-B) that break down dopamine and serotonin, about a third lower in smokers and
back over the weeks after stopping; nicotine hides hunger and moves blood sugar; smoke uses up vitamin C (smokers are
advised 35 mg a day more) and lowers folate, B6, B12 and E; it makes caffeine clear about twice as fast; and some food
and drink make a cigarette taste better. Each step works against one of these, in this order, a week apart, each kept
going as the next is added:

| Step | Against | Evidence |
|---|---|---|
| Eat before you get hungry: set meal times, protein in each | the hunger and blood-sugar dips nicotine hid, which feel like cravings | some |
| Halve the coffee as you cut down | caffeine building up as the liver slows back down: jitters and poor sleep that feel like withdrawal | strong |
| Swap what goes with a cigarette: milk, water, fruit instead of coffee or alcohol | the taste: smokers say these make a cigarette taste worse (Duke University survey, 2007) | some |
| Vitamin C every day, from food first | what the smoke used up | strong that it's low; not tested on cravings |
| Move when a craving comes | the craving itself: several trials found a short bout of exercise cuts it | strong |
| Leafy greens, beans and whole grains | the B vitamins smokers are low in | strong that they're low; not tested on cravings |
| Fish twice a week | one small trial (2014): 2.7 g of omega-3 a day cut cravings and cigarettes a day | early |
| Something sweet for a sudden craving | a blood-sugar dip; small trials of glucose tablets were mixed | early |

The page says plainly which steps rest on what, and warns against beta-carotene and vitamin A supplements, which
raised lung cancer in smokers in two large trials. Formaldehyde, often named, is harmful but isn't one of the addictive
compounds. Cutting down raises the levels of some medicines (clozapine, olanzapine, theophylline), so the page says to
tell your doctor or pharmacist, and gives the free quit lines for Canada and the U.S.

Nicotine replacement is there too, folded away under **Other help**, matched to how much you smoke as the packs dose
it, for anyone who wants a bridge on hard days.

## Food log and stats

- **Log food** (on **Today**, the tray icon's menu, or **Something else…** on a meal's alarm) for what isn't on the
  menu: from your kitchen, with how much (2 eggs, 150 g, 1 cup), and it comes off what you have; or eaten out, from a
  list of the usual things (a cheeseburger, medium fries, a poutine, a slice of pizza, a double-double) or typed in.
  Each has about how many calories, which you can change. In place of a meal, the meal counts as eaten and its recipe
  doesn't come off the kitchen. Taking something out of the log puts back what came off.
- **Calories, roughly**: a meal marked eaten counts its recipe's (or the plan's); food from the kitchen is worked out
  from what its name says (an egg about 72 kcal, rice 360 kcal in 100 g dry, a can of pop 150) and, if it's set, what a
  piece of it weighs; values are typical ones from the USDA's FoodData Central and the chains' published nutrition.
  **Today** shows the day's total against the plan.
- **Stats**: a bar a day for the reminders done, skipped and missed, the cigarettes, the average time between them,
  the drinks done of those planned, and the calories, over the last 7, 14 or 30 days. What's usual is the week before
  yesterday, so a bad day doesn't count against itself. A note comes up, there and on **Today**, when a medication was
  missed, when more were missed than usual, when there are more cigarettes than usual by this time of day (or fewer),
  when they're closer together, when yesterday had more than usual, few of the drinks, or more calories than planned.
  **Print** puts the stats on paper or in a PDF: what stands out, the numbers, the charts you tick, each day in a
  table, and what was missed, by name and time.

## About and updates

![About](docs/about.png)

**About** (the last page down the side) says who makes `health-reminder`, with links to Strongthium, and asks GitHub whether there's a newer version. If there is, **Update** downloads the release, checks it against the release's `SHA256SUMS`, replaces the program and starts it again. Your reminders and history are in their own folder, and stay as they are. If the program's folder can't be changed without an administrator, it says so, and **What's new** leads to the release to download by hand. The checksums come with the release, so they catch a damaged download, not a tampered release.

GitHub is asked when About is first opened, after that only when it's opened an hour or more after the last answer, and when **Check again** is pressed. `api.github.com` sees that the question came from your address, and which program and version asked.

## Your data

Everything is in one SQLite file, with the photos and videos beside it, in `%LocalAppData%\Strongthium\health-reminder`. Nothing is
sent anywhere except the DailyMed, RxNorm and Health Canada lookups above, and, only if you turn on **Help from Claude**, the
grocery photos and kitchen list described above. About asks GitHub for the latest version, and tells it nothing of yours. **Start when I sign in** adds `Strongthium health-reminder`
to `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`; it starts in the tray.

`--data <folder>` keeps everything in another folder instead: on a USB stick, say, or to try the program out without
touching your reminders. A copy started with its own folder runs beside the usual one.

## Building

You need Windows and the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```
.\build.ps1                 # tests, then the program into public\  (or double-click build.cmd)
.\build.ps1 -Bump revision  # the same as a new version: 1.0.0.0 -> 1.0.0.1
```

`build.ps1` runs the tests (`-SkipTests` skips them), publishes the program, and replaces what's in
[`public/`](public) with it, its `SHA256SUMS` and the `VERSION` it was built as.

The version is in [`VERSION`](VERSION), `major.minor.patch.revision`, and every build reads it. `-Bump major|minor|patch|revision` or
`-Version 2.0.0.0` builds a new one, and `VERSION` is changed once that build has succeeded, so the version in the
repository is always the one in `public/`.

For working on it:

```
dotnet build
dotnet test
dotnet run --project src/HealthReminder
```

| Folder | What's in it |
|---|---|
| [`src/HealthReminder.Core`](src/HealthReminder.Core) | the reminders and their schedule (SQLite), DailyMed, RxNorm and Health Canada, the photo search, reading a monograph (a small PDF text reader), the eating and drinking planner and meal ideas, the recipes, kitchen alerts and grocery catalog, Claude for grocery photos and ideas (its HTTP API, called directly), the kitchen's stock and medication on hand, exercise plans, amounts in any unit, the grocery list, the smoking log and nicotine replacement, the food log and its calories, the days in numbers and what stands out, the sounds |
| [`src/HealthReminder`](src/HealthReminder) | the windows (WPF, with its Fluent theme), the pill drawings and icons, the tray, the on-top smoking button, the stats charts, the sound, the nagging, the webcam recorder (Media Foundation) |
| [`tests/HealthReminder.Tests`](tests/HealthReminder.Tests) | tests of the core; they need no network |
| [`public`](public) | the latest build, made by `build.ps1` |
| [`build.ps1`](build.ps1), [`build.cmd`](build.cmd), [`VERSION`](VERSION) | the builder, and the version it builds |

`master` holds the source. A push to `deploy` (a merge into it counts) runs
[`.github/workflows/release.yml`](.github/workflows/release.yml), which:

1. runs the tests on Windows;
2. builds the x64 program, one `.exe`;
3. publishes release `v<VERSION>` with its zip and `SHA256SUMS`. A version is released once: to release
   again, raise it first (`build.ps1 -Bump revision`).

## Strongthium open-source tools

The other free, MIT-licensed tools from Strongthium Labs, each built by GitHub Actions from its source at [github.com/strongthium](https://github.com/strongthium):

<table>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/cd-keeper"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/cd.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/cd.svg" width="48" height="48" alt="Strongthium CD Keeper icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/cd-keeper"><b>Strongthium CD Keeper</b></a><br>
      <sub><b>CD ripper for Windows.</b> Audio CDs backed up to FLAC one after another, checked against CTDB and tagged from your own Music ID.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/emudhra-security-patch"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/certificate.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/certificate.svg" width="48" height="48" alt="Strongthium eMudhra Security Patch icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/emudhra-security-patch"><b>Strongthium eMudhra Security Patch</b></a><br>
      <sub><b>Certificate trust-store patch for Windows and Linux.</b> Finds eMudhra's G3B and G3C intermediate CAs, and the roots above them, and distrusts them.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/folder-size"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/treemap.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/treemap.svg" width="48" height="48" alt="Strongthium Folder Size icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/folder-size"><b>Strongthium Folder Size</b></a><br>
      <sub><b>Fast disk space analyzer for Windows.</b> Every folder added up, largest first, as a tree, a treemap, the largest files and the space by type.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/host-dossier"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/dossier.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/dossier.svg" width="48" height="48" alt="Strongthium Host Dossier icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/host-dossier"><b>Strongthium Host Dossier</b></a><br>
      <sub><b>Domain and IP lookup tool for Windows and Linux.</b> WHOIS, DNS, TLS, open ports and every mail record of a domain or an address, in one report.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/music-id"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/music.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/music.svg" width="48" height="48" alt="Strongthium Music ID icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/music-id"><b>Strongthium Music ID</b></a><br>
      <sub><b>Song identification server for Linux and Windows.</b> A song found by its fingerprint or its names, from MusicBrainz and AcoustID data kept on your own machine.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/outbound-watch"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/outbound.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/outbound.svg" width="48" height="48" alt="Strongthium Outbound Watch icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/outbound-watch"><b>Strongthium Outbound Watch</b></a><br>
      <sub><b>Outbound connection monitor for Windows.</b> Where every program on your PC connects to, live and as history, and a warning when one goes somewhere new.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/paste-file"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/clipboard.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/clipboard.svg" width="48" height="48" alt="Strongthium Paste File icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/paste-file"><b>Strongthium Paste File</b></a><br>
      <sub><b>Paste clipboard content as files, for Windows.</b> A copied picture, Excel cells or text, pasted or dragged into a folder as a new file, ready to be named.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/raw-convert"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/camera.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/camera.svg" width="48" height="48" alt="Strongthium RAW Convert icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/raw-convert"><b>Strongthium RAW Convert</b></a><br>
      <sub><b>Batch CR2 to PNG and TIFF converter for Windows.</b> Folders of Canon RAW photos made lossless PNG or TIFF at full size, with the date, camera and GPS kept.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/video-dispatch"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/video.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/video.svg" width="48" height="48" alt="Strongthium Video Dispatch icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/video-dispatch"><b>Strongthium Video Dispatch</b></a><br>
      <sub><b>TikTok and YouTube uploader and video editor for Windows.</b> One video queued to TikTok, YouTube and Shorts, cut and trimmed with Windows' own tools.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/webdav-server"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/webdav.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/webdav.svg" width="48" height="48" alt="Strongthium WebDAV Server icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/webdav-server"><b>Strongthium WebDAV Server</b></a><br>
      <sub><b>Self-hosted WebDAV server for Linux and Windows.</b> Files by user or by path, Nextcloud-compatible, with bans and IP, ASN and country whitelists.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/which-windows"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/usb.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/usb.svg" width="48" height="48" alt="Strongthium Which Windows icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/which-windows"><b>Strongthium Which Windows</b></a><br>
      <sub><b>Windows installer USB and ISO version checker, for Windows.</b> Which Windows a setup USB drive or ISO installs: every edition, with its version, build and date.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/word-link"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/link.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/link.svg" width="48" height="48" alt="Strongthium Word Link icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/word-link"><b>Strongthium Word Link</b></a><br>
      <sub><b>Clue finder for word-association party games, for Windows.</b> The board by colour in, a one-word clue out: the word that links the most of yours and keeps clear of the rest.</sub>
    </td>
  </tr>
</table>

## More from Strongthium

Strongthium Labs also makes software for running your own servers and Windows PCs, for talking to your customers, for billing your hours, and for playing the music you own, at [strongthium.com](https://strongthium.com):

<table>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/linux-server-firewall"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/guard.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/guard.svg" width="48" height="48" alt="Strongthium Guard icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/linux-server-firewall"><b>Strongthium Guard</b></a><br>
      <sub><b>Linux server firewall.</b> Locks down your Linux servers, reads their logs and shuts out whoever attacks them, within seconds.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/self-hosted-mail-server"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/mail.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/mail.svg" width="48" height="48" alt="Strongthium Mail icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/self-hosted-mail-server"><b>Strongthium Mail</b></a><br>
      <sub><b>Self-hosted mail server for Linux and Windows.</b> Receives, checks and sends your mail, and tells you exactly why it refused what it refused.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/self-hosted-live-chat"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/chat.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/chat.svg" width="48" height="48" alt="Strongthium Chat icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/self-hosted-live-chat"><b>Strongthium Chat</b></a><br>
      <sub><b>Self-hosted live chat for Linux and Windows.</b> A chat on your websites and text messages in one inbox, answered from Windows or a browser.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/windows-ssh-client"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/remote.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/remote.svg" width="48" height="48" alt="Strongthium Remote icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/windows-ssh-client"><b>Strongthium Remote</b></a><br>
      <sub><b>Windows SSH client.</b> SSH terminal, file manager, editor, server task manager, database client and remote desktop in tabs, in one program.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/twilio-sms-desktop-app"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/sms.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/sms.svg" width="48" height="48" alt="Strongthium SMS icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/twilio-sms-desktop-app"><b>Strongthium SMS</b></a><br>
      <sub><b>Twilio text messages for Windows.</b> Sends and receives your own Twilio account's texts from Windows, and blocks senders by number or by country.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/time-tracking-invoicing-software"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/work.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/work.svg" width="48" height="48" alt="Strongthium Work icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/time-tracking-invoicing-software"><b>Strongthium Work</b></a><br>
      <sub><b>Time tracking and invoicing for Windows.</b> Logs the hours you work for each client, and turns them into invoices e-mailed as PDF, alone or with a team.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/windows-registry-editor"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/registry.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/registry.svg" width="48" height="48" alt="Strongthium Registry icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/windows-registry-editor"><b>Strongthium Registry</b></a><br>
      <sub><b>Windows registry editor.</b> Shows what each key and value means, finds any key in seconds, and backs up every change before it's made.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/cfml-server"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/dotcf.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/dotcf.svg" width="48" height="48" alt="Strongthium DotCF icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/cfml-server"><b>Strongthium DotCF</b></a><br>
      <sub><b>CFML server for Windows and Linux.</b> Runs applications written for Adobe ColdFusion and Lucee on .NET, web server and all, in one program.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/self-hosted-music-server"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/music-server.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/music-server.svg" width="48" height="48" alt="Strongthium Music icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/self-hosted-music-server"><b>Strongthium Music</b></a><br>
      <sub><b>Self-hosted music server for Windows and Linux.</b> Streams the songs you own to any browser, with karaoke, radios, podcasts and a studio to make your own.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/video-conferencing-dial-up-modem"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/convey.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/convey.svg" width="48" height="48" alt="Strongthium Convey icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/video-conferencing-dial-up-modem"><b>Strongthium Convey</b></a><br>
      <sub><b>Video conferencing for Windows.</b> Video, sound and text chat between Windows PCs, over the Internet, a dial-up modem or a cable.</sub>
    </td>
  </tr>
</table>

## License

MIT, see [LICENSE](LICENSE).
