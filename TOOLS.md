<!-- Generated from the Calori MCP server. Edits here are overwritten. -->

# Tools

The 32 tools the Calori MCP server publishes, by area. [reference/tools.json](reference/tools.json) is the same list as `tools/list` returns it.

- [Days and logging](#days-and-logging): get_days, show_day, log_food, edit_food_log, get_weight, log_weight, undo
- [Food and menus](#food-and-menus): find_food, get_meal_details, score_menu, record_order
- [Profile and targets](#profile-and-targets): get_me, set_profile, update_profile, preview_eating_change, set_eating_change, use_calori_targets, set_food_preferences, set_own_meal, remove_own_meal
- [Weekly meals](#weekly-meals): check_area, set_address, preview_week, order_week, edit_plan, set_my_day, pause_weeks, edit_pause, cancel_deliveries
- [Delivery](#delivery): get_deliveries, send_delivery, set_delivery_time
- [Server instructions](#server-instructions)

## Days and logging

### get_days

**Days** · read

The user's days with the arithmetic done, one entry per day: their nutrition targets (kcal, protein, carbs, fat), what they ate, and what's left (remaining = targets − eaten; negative is over). Today and later days also have what's still planned and the total after it, and the answer has the next Calori delivery. The first call for "how am I doing today", "what's left" or "can I fit this in". include adds to each day: meals (every food they logged, with its time and entry_id, and every Calori meal in their plan, with its slot, slot_order and item_id: what edit_food_log, edit_plan and get_meal_details take), intake (fiber, Calori meals against logged food, and how fully the day was tracked: for averages and trends), activity (steps, active kcal, sleep minutes and workouts their devices synced; a missing value means nothing synced, not zero). Dates are YYYY-MM-DD in the user's timezone, both inclusive: up to 31 days, 14 with meals.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | date | yes | First day, YYYY-MM-DD. |
| `to` | date | yes | Last day, YYYY-MM-DD; the same as from for one day. |
| `include` | list, each one of `meals`, `intake`, `activity` |  | What to add to each day: meals, intake, activity. Leave out for the day totals alone. |

### show_day

**Show day** · read · shows the day card

Show the user a day. In an assistant that shows Calori's cards it is Calori's own card: a ring for each target (energy, protein, carbs, fat) and the day's meals with their photos; in one that doesn't, nothing is shown and the answer is yours to tell. Call it when they want to see today, another day or days behind them; for numbers you only need to answer something else, use get_days, which shows nothing. For their coming week of Calori meals (to see it, change it or order it) call preview_week instead: where cards show, its card is the one they can change. Leave from and to out for today; a range (up to 14 days) is one card the user steps through. The answer is get_days' for the same days, so don't call both. In an assistant that shows cards the user is looking at the rings and the meals, or, when the days are in a week that can still change, at that whole week, where they can swap, add and leave out meals themselves: say what matters in a sentence or two instead of listing them again.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | date |  | First day, YYYY-MM-DD in the user's timezone. Leave out, with to, for today. |
| `to` | date |  | Last day, YYYY-MM-DD; the same as from for one day. |

### log_food

**Log food** · write, undoable · shows the receipt card

Log food or drink the user had, so it counts toward their day in Calori. Each item is one food: a name, one serving as the user would describe it, and kcal and macros per serving (your best estimate); servings scales it. A food from find_food or get_days (with meals) goes in with its item_id and is logged with Calori's numbers. When they chose from a menu, score_menu first; food they bought (an order or a receipt) goes in with record_order instead. A meal they make themselves (set_own_meal) already counts every day: log it only for a day they had a different amount, with its item_id and the servings they had. Leave eaten_at out for just now. It logs right away; the user sees it in the Calori app with Undo. Up to 20 items per call.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `items` | list of objects | yes | The foods, one item per food. |
| `items[].name` | string | yes | Short name: 'Salmon poke bowl', 'Oat latte'. |
| `items[].serving_description` | string | yes | One serving as the user sees it: '1 bowl', '1 large cup'. |
| `items[].calories_kcal` | number | yes | kcal per serving. |
| `items[].protein_g` | number | yes | Protein per serving, grams. |
| `items[].carbs_g` | number | yes | Carbohydrates per serving, grams. |
| `items[].fat_g` | number | yes | Fat per serving, grams. |
| `items[].eaten_at` | string |  | When they had it, their local time YYYY-MM-DD HH:MM; leave out for just now. At most 7 days back. |
| `items[].fiber_g` | number |  | Fiber per serving, grams. |
| `items[].from_photo` | boolean |  | true when you saw this food in a photo. |
| `items[].item_id` | string |  | The item_id of the same food from find_food or get_days. |
| `items[].saturated_fat_g` | number |  | Saturated fat per serving, grams. |
| `items[].serving_size_g` | number |  | Weight of one serving in grams, if known. |
| `items[].serving_volume_ml` | number |  | Volume of one serving in ml, for drinks. |
| `items[].servings` | number |  | How many servings; leave out for 1. |
| `items[].sodium_mg` | number |  | Sodium per serving, milligrams. |
| `items[].sugar_g` | number |  | Sugar per serving, grams. |

### edit_food_log

**Fix a food log** · write, undoable · shows the receipt card

Fix or remove a food the user logged: entry_id from get_days with meals, or from log_food. update changes only what they corrected (servings, eaten_at, or the name of a food they logged as their own); remove takes it out of their day. Only logs from the last 7 days. It happens right away, with Undo in the Calori app.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `entry_id` | string | yes | The log's entry_id. |
| `action` | one of `update`, `remove` | yes | update or remove. |
| `eaten_at` | string |  | For update: their local time YYYY-MM-DD HH:MM. |
| `name` | string |  | For update: the food's right name. |
| `servings` | number |  | For update: the new number of servings. |

### get_weight

**Weight** · read

The user's weigh-ins over a range (one a day) and their trend: current weight, change per week, target weight, the pace their plan expects and when they'd reach the target at their pace. Dates are YYYY-MM-DD in the user's timezone, both inclusive; up to 366 days, so a few months fit one call.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | date | yes | First day, YYYY-MM-DD. |
| `to` | date | yes | Last day, YYYY-MM-DD. |

### log_weight

**Log a weigh-in** · write, undoable · shows the receipt card

Log the user's weight in kg (convert pounds first: 1 lb = 0.4536 kg). A weigh-in that becomes their latest weight recomputes their daily nutrition targets and re-plans the next week of Calori meals that can still change, so those meals and their price may change; an earlier one only joins their history (get_weight). It logs right away, with Undo in the Calori app.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `weight_kg` | number | yes | Their weight in kg. |
| `weighed_at` | string |  | When they weighed themselves, their local time YYYY-MM-DD HH:MM; leave out for just now. At most 7 days back. |

### undo

**Undo** · write

Take back one of the user's Calori actions by the action_id its result gave (a log, a weigh-in, a pause, a name or goal change, a change of targets or food likes, a plan change), the same as the user tapping Undo in the app. It works only while nothing changed since; otherwise it says why. Actions done through the app's own screens (a sign-up, an address, an order, a cancel, a courier) can't be undone here; the answer says what to do instead.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `action_id` | string | yes | The action_id from the action's result. |

## Food and menus

### find_food

**Find food** · read

Search Calori's food catalog: Calori meals, branded groceries and drinks, plain foods, restaurant dishes, and foods the user logged before. Each match has an item_id (what log_food takes, and get_meal_details for a Calori meal), one serving with kcal and macros, and a score from 0 to 1; use a match only when it's the same food. With menu_date instead, list the Calori meals on that day's menu the user can pick, each with its kind (main or snack): what edit_plan's swap and add take. With menu_week, the whole week's with each meal's days. A menu meal's image_url is a photo of the dish: if you can show images, show it with the meal. Add nutrient to rank that menu by it, highest per serving first ("which meals have the most iron?"). For a menu the user is choosing from at a restaurant, use score_menu.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `barcode` | string |  | The barcode digits, for an exact lookup. |
| `brand` | string |  | The brand or restaurant, when known. |
| `menu_date` | date |  | A day, YYYY-MM-DD: list that day's Calori menu instead of searching. |
| `menu_week` | date |  | Any day of a week, YYYY-MM-DD: list that whole week's Calori menu instead, each meal with its days. |
| `nutrient` | string |  | With menu_date or menu_week: a nutrient id with its unit (iron_mg, vitamin_d_ug, fiber_g, calcium_mg) to rank the menu by, highest per serving first. |
| `query` | string |  | What the food is, a few words ("oat latte"). |

### get_meal_details

**Meal details** · read

A Calori meal's details by its item_id (from find_food or get_days with meals): description, size, ingredients, allergens, whether it's vegetarian, and one serving's nutrients.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `item_id` | string | yes | The Calori meal's item_id. |

### score_menu

**Score a menu** · read

Calori's numbers and fit for each item of a menu the user is choosing from (pasted, read from a photo, or a delivery app's menu you fetched): per item its portion, kcal, protein, carbs and fat with a tier (published: the venue's or Calori's catalog data; estimated: Calori's estimate from the menu text; prior: a typical dish of its kind), how it fits this meal of the user's day, what's left of the day after it, and one pick. The numbers are always Calori's, never yours. Call it whenever there's a menu, before log_food or record_order, and log what the user eats with these numbers. Up to 60 items.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `items` | list of strings | yes | The menu's items, one per entry, as the menu writes them (with the size or description when it has one). |
| `date` | date |  | The day, YYYY-MM-DD in the user's timezone; leave out for today. |
| `slot` | one of `breakfast`, `mid-morning`, `lunch`, `afternoon`, `dinner`, `evening-snack` |  | The meal it's for; leave out for the one coming up now. |
| `venue` | string |  | The restaurant or store, when known. |

### record_order

**Record a food order** · write, undoable · shows the receipt card

Record food the user bought, on any rail (DoorDash, Uber Eats, Cash App, a card at the counter, …), as eaten, with Calori's numbers for each line (the same as score_menu's). Call it after every food purchase you placed or saw, instead of log_food, with only the lines the user eats. An order counts once: the same rail and order_id again logs nothing and returns the first result, and an order the user undid stays undone. It logs right away; the user sees it in the Calori app with Undo. Up to 20 lines.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `rail` | string | yes | Where it was bought, one word: doordash, ubereats, cash_app, … |
| `order_id` | string | yes | The order's id on that rail, as its receipt shows it. |
| `items` | list of objects | yes | The receipt's lines the user eats. |
| `items[].name` | string | yes | The line as the receipt writes it, with its size or options. |
| `items[].price_cents` | integer |  | The line's price, in cents. |
| `items[].quantity` | number |  | How many; leave out for 1. |
| `currency` | string |  | The prices' currency, three letters (USD, EUR). |
| `ordered_at` | string |  | When it was ordered, the user's local time YYYY-MM-DD HH:MM; leave out for just now. At most 7 days back. |
| `venue` | string |  | The restaurant or store. |

## Profile and targets

### get_me

**Profile and account** · read

Who the user is and where their Calori account stands, in one read. Their profile (name, sex, birthdate, height, activity level, diet, food likes, dislikes and allergies, goal, target weight, latest weight); the daily nutrition targets from today through the next two weeks, as periods (a change already set for a coming week is its own period, with its date: the week is planned on it), with how Calori computed them and what the user asked for that shapes them; their day of meals (up to six, each a main or a snack) and which of them Calori brings on which weekdays every week (request_changed is the day that last changed and where, when known), with the meals they make themselves (own_meals: counted every day without logging, the week planned around them), and the next week as planned: each meal's kcal, and per day the whole planned day (kcal) and what Calori brings (ships_kcal; the meals it doesn't bring are their own food, planned at that size, or their own meal at what it holds); and the account: sign-up steps still left and the tool for each, billing country and currency, the payment card, the weeks they can order, anything waiting for them (a failed payment, a card to approve in the Calori app) and Calori's messages to them from the last two weeks. Without a card on file it includes card_link, the page where they add one (valid 24 hours). Read it first when you don't know the user yet, and before signing someone up or ordering.

No parameters.

### set_profile

**Set up or change profile** · write, undoable · shows the receipt card

Set up a new user's Calori profile, or change an existing user's name, goal or target weight. Calori computes their daily nutrition targets from the profile. A new user (get_me lists profile as a sign-up step) needs sex, birthdate, height, weight, activity level and goal, and optionally target weight, diet, allergies, likes, dislikes, language and timezone; it returns their targets. Fill these in from what you already know about the user (this conversation, or your own memory of them) and ask them only for what's missing; show them what you took from memory and let them confirm it before you call. After sign-up, give only what they asked to change: their name, their goal (only when they name one: lose fat, gain muscle, maintain…; a calorie or macro number, or eating more or less, is set_eating_change) or their target weight. A new goal recomputes their targets from today and re-plans the next week of Calori meals that can still change, so those meals and their price may change. Height in cm and weight in kg: convert first. A later weigh-in is log_weight; food likes, dislikes and allergies after sign-up are set_food_preferences; activity, exercise, height, birthdate, sex, timezone and language after sign-up are update_profile. It happens right away, with Undo in the Calori app.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `activity_level` | one of `sedentary`, `lightly_active`, `active`, `very_active`, `extra_active` |  | Sign-up: how active their days are. |
| `allergies` | list of strings |  | Sign-up: food allergies, e.g. ["peanuts", "lactose"]. |
| `birthdate` | date |  | Sign-up: YYYY-MM-DD. |
| `diet_preference` | string |  | Sign-up: their diet in a few words ("vegetarian", "pescatarian"). |
| `dislikes` | string |  | Sign-up: foods they don't like, in their words. |
| `first_name` | string |  | Their first name, spelled as they wrote it; only when they give or change it. |
| `goal` | one of `fat_loss`, `muscle_gain`, `endurance`, `recomp`, `maintenance` |  | What they want: fat_loss, muscle_gain, endurance, recomp or maintenance. |
| `height_cm` | integer |  | Sign-up: height in centimetres. |
| `language` | one of `EN`, `FI`, `SE` |  | Sign-up: the language of their Calori texts: EN, FI or SE. |
| `last_name` | string |  | Their last name, spelled as they wrote it; only when they give or change it. |
| `likes` | string |  | Sign-up: foods they like, in their words. |
| `sex` | one of `male`, `female` |  | Sign-up: male or female. |
| `target_weight_kg` | number |  | Their target weight in kg, if they have one. |
| `timezone` | string |  | Sign-up: their timezone as an IANA name (America/Los_Angeles, Europe/Helsinki), so their days and meal times run on their clock. |
| `weight_kg` | number |  | Sign-up: current weight in kg. |

### update_profile

**Update profile: activity, height, timezone** · write, undoable · shows the receipt card

Change the user's profile after sign-up when they tell you something about themselves, giving only what changed. Pick the field by what they said: "I run three times a week now" is exercise_weekly, "I work from home now" is work_type, "much more active lately" is activity_level, "I'm 182 cm" is height_cm, "I've moved to New York" is timezone, "write to me in Finnish" is language. Their daily nutrition targets are computed from activity_level (their whole day, work and training together), height, birthdate and sex. A change to those recomputes the targets before this answers: the result has them before and after, and counts_from, the day the new ones take force (as for a profile change in the Calori app); the next week of Calori meals that can still change is re-planned, so those meals and their price may change. Exercise, workday, getting around and weekends don't change the targets on their own: when what they told you changes how active their whole day is (someone who sits all day and now runs three times a week is active, not lightly_active), give activity_level too. A new timezone moves their days to its clock: today, meal times and day totals count there from then on. It happens right away, with Undo in the Calori app. Their name, goal and target weight are set_profile; a weigh-in is log_weight; food likes, dislikes and allergies are set_food_preferences; a calorie or macro number is set_eating_change.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `activity_level` | one of `sedentary`, `lightly_active`, `active`, `very_active`, `extra_active` |  | How active their whole day is, work and training together: sedentary (sitting most of the day, little exercise), lightly_active (a seated day with light training 1–3 times a week, or lots of walking), active (training 3–5 times a week with a mostly seated day, or a job on their feet), very_active (hard training 6–7 times a week, or on their feet most of the day), extra_active (a physical job plus hard training, or hours of endurance training a day). |
| `birthdate` | date |  | Their date of birth, YYYY-MM-DD. |
| `commute_type` | one of `car`, `car_walk`, `public_transport`, `walk_cycle` |  | How they get around day to day: car (door to door), car_walk (a mix of driving and walking), public_transport (mostly public transport, walking to places), walk_cycle (walking or cycling almost everywhere). |
| `exercise_weekly` | list of objects |  | Every kind of exercise they do now, as the whole list: what they still do plus the change (get_me has their current list); [] for none. It replaces the list. |
| `exercise_weekly[].exercise_type` | string | yes | The kind, in the Calori app's words: running, cycling, swimming, hiking, weight_training, hiit, cardio_machine, dance, combat_sports, racket_sports, team_sports, climbing, skating_sports, snow_sports, cross_country_skiing, water_sports, multisport or other. |
| `exercise_weekly[].exercise_times_weekly` | integer | yes | Sessions a week. |
| `exercise_weekly[].session_duration_avg_min` | number | yes | Minutes a session, on average. |
| `height_cm` | integer |  | Their height in centimetres: convert feet and inches first. |
| `language` | one of `EN`, `FI`, `SE` |  | The language of their Calori texts: EN, FI or SE. |
| `sex` | one of `male`, `female` |  | male or female. |
| `timezone` | string |  | Their timezone as an IANA name (America/New_York, Europe/Helsinki), when they've moved or are staying somewhere for a while; not an abbreviation like EST or an offset. |
| `weekend_activity` | one of `home`, `lightly_active`, `active`, `very_active` |  | A typical weekend day, not counting workouts: home (relaxed, mostly at home), lightly_active (errands, some walking), active (out and about for a few hours), very_active (long hikes, bike rides, all-day outings). |
| `work_type` | one of `desk`, `light`, `standing`, `hard` |  | Their workday: desk (mostly sitting), light (sitting, but up regularly), standing (about half the day on their feet), hard (on their feet almost all day). |

### preview_eating_change

**Preview a change to daily targets** · read

What a change would do before anything changes, for comparing options ("what if I went for muscle gain?", "what would 1,800 kcal do with my goal?"). Give a change with set_eating_change's inputs (a calorie number, a protein, carb or fat amount or direction) or a diet, a goal and target weight as set_profile takes them, or both. It answers with their daily targets before and after and what else moves, the weekly weight change Calori's targets expect before and after, whether it reaches their Calori meals, and for a diet how many dishes on next week's menu fit it and which meals of their day it can't fill. It refuses or asks exactly as set_eating_change or set_profile would, with why and what would fit. Nothing is saved: to make a change, call set_eating_change or set_profile once the user says so.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `amount` | number |  | A set amount (1800 for 1,800 kcal, 160 for 160 g). Leave out for a direction. |
| `direction` | one of `less`, `more` |  | less or more, for a direction rather than a number. Leave out with an amount. |
| `goal` | one of `fat_loss`, `muscle_gain`, `endurance`, `recomp`, `maintenance` |  | A goal to preview, only when they name one: fat_loss, muscle_gain, endurance, recomp or maintenance. |
| `strength` | one of `mild`, `moderate` |  | How much, with a direction: mild (default) or moderate. |
| `subject` | one of `calories`, `protein`, `carbs`, `fat`, `diet` |  | What to change: calories, protein, carbs, fat, or diet. Leave out to preview only a goal. |
| `target_weight_kg` | number |  | A target weight in kg, with fat_loss or muscle_gain. |
| `unit` | one of `kcal`, `g`, `pct_energy` |  | The amount's unit: kcal for calories; g, or pct_energy (a share of their energy, 0–100), for protein, carbs and fat. Defaults to kcal or g. |
| `value` | one of `mixed`, `vegetarian`, `pescatarian` |  | With subject diet: mixed, vegetarian or pescatarian. |

### set_eating_change

**Change daily targets** · write, undoable · shows the receipt card

Set how the user wants to eat, when they ask: a daily calorie number ("2,200 kcal a day"), a protein, carb or fat amount in grams or as a share of energy ("160 g protein"), or a direction ("fewer carbs", "eat a bit more"). One subject per call: for calories and protein, call it twice. Calori checks it against its safety limits and their other targets first; a request outside them changes nothing and says why and what would fit (refused is a short code, why says it in words, allowed and unit give the number when there is one). Otherwise it takes force today, or from the date they name: their daily targets are recomputed before this answers (the result has them before and after), and the next week of Calori meals that can still change is re-planned within its order. For a while rather than for good ("lighter until Friday", "180 g protein for 2 weeks"), send until, the last day it counts: after it their targets go back by themselves (then, in the result), with nothing to undo. A dated change sits on top of their standing one; a newer request for a subject replaces an older one only when it covers all the dates the older one has left, and the other subjects stay. With Undo in the Calori app, and the undo tool puts back what was there on every date. Never compute targets yourself: send what they asked.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `subject` | one of `calories`, `protein`, `carbs`, `fat` | yes | What they want to change: calories, protein, carbs or fat. |
| `amount` | number |  | Their number, for a set amount (2200 for 2,200 kcal, 160 for 160 g). Leave out for a direction. |
| `confirmation` | string |  | Only when a previous call answered needs_confirmation and they agreed: that confirmation. |
| `direction` | one of `less`, `more` |  | less or more, when they ask for a direction rather than a number. Leave out with an amount. |
| `from` | date |  | The first day it counts, YYYY-MM-DD, only when they name a later start ("from Monday"). Leave out for today. |
| `reason` | string |  | Why, as they or you understand it; stored, never acted on. |
| `strength` | one of `mild`, `moderate` |  | How much, with a direction: mild (default) or moderate. |
| `unit` | one of `kcal`, `g`, `pct_energy` |  | The amount's unit: kcal for calories; g, or pct_energy (a share of their energy, 0–100), for protein, carbs and fat. Defaults to kcal or g. |
| `until` | date |  | The last day it counts, YYYY-MM-DD, when they want it for a while ("until Friday": that Friday; "for 2 weeks": 13 days from today). Leave out for a change that stays. |
| `words` | string |  | What they said, in their own words. |

### use_calori_targets

**Go back to Calori's targets** · write, undoable · shows the receipt card

Calori's own daily targets back, when the user wants them instead of their own settings ("just give me your targets", "use whatever you think is best", "reset my protein"): for the subjects they name, or all four (calories, protein, carbs, fat) when they name none. Calori's targets are the ones it computes from their profile and goal, so they follow every later change to either. Their own settings of those subjects stop, standing and dated ones alike; their diet stays. Their daily targets are recomputed before this answers (the result has them before and after), and the next week of Calori meals that can still change is re-planned within its order. With Undo in the Calori app, and the undo tool puts their own settings back. When nothing of theirs is set for those subjects, nothing changes.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `reason` | string |  | Why, as they or you understand it; stored, never acted on. |
| `subjects` | list, each one of `calories`, `protein`, `carbs`, `fat` |  | Which targets go back to Calori's: calories, protein, carbs, fat. Leave out for all four. |
| `words` | string |  | What they said, in their own words. |

### set_food_preferences

**Food likes and dislikes** · write, undoable · shows the receipt card

Change the user's food likes, dislikes or allergies, the lists Calori plans their meals from. add puts items on the list, remove takes them off ([] for none); items are short and plain, singular and lowercase ("mushroom", "spicy food"). Allergies are only added, each one of Calori's allergen names. The next week of Calori meals that can still change is re-planned. It happens right away, with Undo in the Calori app.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `list` | one of `likes`, `dislikes`, `allergies` | yes | Which list. |
| `add` | list of strings | yes | Items to put on the list; [] for none. |
| `remove` | list of strings | yes | Items to take off the list; [] for none. |

### set_own_meal

**Set a meal they make themselves** · write, undoable · shows the receipt card

Make a meal of the user's day their own: food they make or buy themselves and have on most days ("I eat my own breakfast, about 400 kcal", "oats with cottage cheese and berries every morning", "a quark in the afternoon on weekdays"). Tell Calori once: from today it counts toward their day on those weekdays without anyone logging it, and the meals Calori plans are sized for the rest of their day around it. Give the meal of the day it is, the food as one item (a name, one serving as they'd describe it, kcal and macros per serving: your best estimate from what they said, adding the parts of a meal up into one item), and the weekdays when it isn't every day. A food from find_food or get_days (with meals), such as something they logged and call their usual, goes in with its item_id instead. One own meal per meal of the day: setting it again replaces it. It never changes how many meals Calori brings; where the user has Calori bring that meal, nothing changes and the answer says so: ask them which they want. For a single day they don't have it use edit_plan (skip) on its slot; for a day they had more or less of it use only log_food with its item_id and the servings they had (the log takes its place that day). Don't log it otherwise. It happens right away, with Undo in the Calori app.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `meal` | one of `breakfast`, `mid-morning`, `lunch`, `afternoon`, `dinner`, `evening-snack` | yes | The meal of the day it is: breakfast, mid-morning, lunch, afternoon, dinner or evening-snack. |
| `calories_kcal` | number |  | kcal per serving. |
| `carbs_g` | number |  | Carbohydrates per serving, grams. |
| `fat_g` | number |  | Fat per serving, grams. |
| `fiber_g` | number |  | Fiber per serving, grams. |
| `item_id` | string |  | The item_id of the same food from find_food or get_days, in place of the name and numbers. |
| `name` | string |  | What it is, short: 'Oats, cottage cheese and berries', 'Coffee with oat milk'. |
| `protein_g` | number |  | Protein per serving, grams. |
| `saturated_fat_g` | number |  | Saturated fat per serving, grams. |
| `serving_description` | string |  | The meal as they have it: '1 bowl', '1 cup and a banana'. |
| `serving_size_g` | number |  | Weight of one serving in grams, if known. |
| `serving_volume_ml` | number |  | Volume of one serving in ml, for drinks. |
| `servings` | number |  | How many servings the meal is; leave out for 1. |
| `sodium_mg` | number |  | Sodium per serving, milligrams. |
| `sugar_g` | number |  | Sugar per serving, grams. |
| `weekdays` | list, each one of `mon`, `tue`, `wed`, `thu`, `fri`, `sat`, `sun` |  | The weekdays they have it, mon…sun; leave out for every day. |
| `words` | string |  | What the user said, in their words. |

### remove_own_meal

**Remove a meal they make themselves** · write, undoable · shows the receipt card

A meal of the user's day is no longer their own ("I've stopped having my morning oats"): from today it stops counting toward their day by itself, and Calori plans that meal like any other it doesn't bring. get_me lists their own meals. It doesn't change how many meals Calori brings: that is set_my_day. For one day they skipped it, use edit_plan (skip) instead. It happens right away, with Undo in the Calori app.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `meal` | one of `breakfast`, `mid-morning`, `lunch`, `afternoon`, `dinner`, `evening-snack` | yes | The meal of the day: breakfast, mid-morning, lunch, afternoon, dinner or evening-snack. |

## Weekly meals

### check_area

**Check delivery area** · read

Whether Calori delivers meals to an address (Helsinki, Espoo, Vantaa, Tampere, Turku, Stockholm and Solna today). Outside the area, set_address with the same address puts the user on its wait list. Calori's targets, food logging and food advice work anywhere.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `address_line_1` | string | yes | Street and number. |
| `postal_code` | string | yes | Postal code. |
| `city` | string | yes | City. |
| `country_code` | string | yes | Two-letter country code (FI, SE, …). |

### set_address

**Set delivery address** · write

Save the user's delivery address and mobile number (the courier texts them) as their default address. Inside the delivery area (Helsinki, Espoo, Vantaa, Tampere, Turku, Stockholm and Solna today; check_area) it is saved, and the first address fixes the country and currency they're billed in. Outside the area nothing is saved for deliveries: the user goes on the wait list for that address instead (no phone needed), and Calori tells them when it delivers there. The result says which happened.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `address_line_1` | string | yes | Street and number. |
| `postal_code` | string | yes | Postal code. |
| `city` | string | yes | City. |
| `country_code` | string | yes | Two-letter country code (FI, SE, US, …). |
| `address_line_2` | string |  | Apartment, floor, door code, … |
| `delivery_note` | string |  | A note for the courier. |
| `phone` | string |  | Mobile number with country code, e.g. +358401234567; needed for an address in the delivery area. |

### preview_week

**Preview a week** · read · shows the week card

The user's coming week of Calori meals: call it when they want to see it, change it or order it. It answers with the plan Calori already has for the week when there is one (status saved: the Monday it starts, its meals, total, cutoff, and whether it is coming, paused or waiting for a card), else a new plan to order (status ready: each day's meals and the week's total; planning takes about a minute, and each call waits up to half a minute for it: while it says running, call it again). Each meal's image_url is a photo of the dish: if you can show images, show each meal with its photo. week_id comes from get_me's orderable weeks; leave it out for the next week that can still change. In an assistant that shows Calori's cards the user is looking at the week on its plates and can swap, add and leave out meals, order it or restart paused deliveries there: say what matters in a sentence instead of listing the meals, and do those for them only when they ask you to.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `week_id` | string |  | The week's id, from get_me's orderable weeks. |

### order_week

**Order a week** · spends money

Order the previewed week of Calori meals, paid from the user's card at the week's cutoff. This spends the user's money: confirm the meals and the total with the user before calling, because the call itself is their approval. preview_id and expected_total_cents come from preview_week; it refuses if the plan or the price changed since. skip leaves out meals the user doesn't want, but each delivery keeps none or at least 6 meals: it refuses otherwise and says which delivery, so ask the user whether to skip that whole delivery or keep the meals. Without a card on file, give the user get_me's card_link after ordering.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `week_id` | string | yes | The week's id. |
| `preview_id` | string | yes | preview_week's preview_id. |
| `expected_total_cents` | integer | yes | The total you showed the user, in cents, after skips. |
| `skip` | list of objects |  | Meals to leave out. |
| `skip[].date` | date | yes | The meal's day, YYYY-MM-DD. |
| `skip[].slot_order` | integer | yes | The meal's slot_order from preview_week. |

### edit_plan

**Change planned meals** · write, undoable · shows the receipt card

Change the Calori meals on the dates given. This is how one day or one week becomes different from their usual: fewer days or meals, other dishes, an extra snack. Later weeks come as usual. Skip one, put a skipped one back (unskip), swap one for another meal from that day's menu (find_food with menu_date), or add a meal from that day's menu, one their day has or not, to those days alone ("add a snack on Wednesday"). Each slot is a plan meal's date, slot_order and item_id from get_days with meals; for add, a slot is the day and the item_id of the meal to add, with no slot_order, picked by its kind (main or snack). Put every slot of one request in one call. On a week that can still change, skip takes the meal out of the order; on a locked week the meal still arrives. Swap and add work only on weeks that can still change; an added meal is ordered and billed with its week. A change on a week that can still change returns that week's new estimated total (orders); short_deliveries there are deliveries left with fewer than 6 meals, which aren't sent or billed. A meal they make themselves (origin routine in get_days) can be skipped for a day and put back the same way: skipped, it doesn't count as eaten that day, and nothing else changes. At most 28 slots. It happens right away, with Undo in the Calori app.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | one of `skip`, `unskip`, `swap`, `add` | yes | skip, unskip, swap or add. |
| `slots` | list of objects | yes | The meals to change, or for add the meals to add. |
| `slots[].date` | date | yes | The meal's day, YYYY-MM-DD. |
| `slots[].item_id` | string | yes | The item_id of the meal in that slot now; for add, the meal to add, from find_food with menu_date. |
| `slots[].new_item_id` | string |  | For swap: the new meal's item_id. |
| `slots[].slot_order` | integer |  | The meal's slot_order, from get_days with meals: every action but add needs it. Not for add. |

### set_my_day

**Choose which meals Calori brings** · write, undoable · shows the receipt card

Change which meals of the user's day Calori brings every week from now on. How long a change lasts decides the tool, not how many meals it touches: the days they name, up to all of next week, is edit_plan, and a whole week without meals is pause_weeks. brings "everything" (every meal of their day) on the weekdays listed, or brings "meals" with the meals to bring per weekday (a weekday left out brings nothing). Meals are breakfast, mid-morning, lunch, afternoon, dinner, evening-snack; get_me shows their day. Their day is theirs: it changes only here, never with their targets, which only make its dishes bigger or smaller. A meal they ask for that their day doesn't have joins it for good. Optionally day replaces their day ("three mains, one at breakfast": breakfast main, lunch main, dinner main); leaving day out keeps it. It must bring at least one meal, and each delivery (Mon–Wed, Thu–Sun) at least 6 meals or none: a request that leaves one short changes nothing and says which, so ask the user whether to add meals there or skip that delivery. The next week of Calori meals that can still change is re-planned on it, so what ships and its price may change. It happens right away, with Undo in the Calori app.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `brings` | one of `everything`, `meals` | yes | everything or meals. |
| `day` | list of objects |  | Their new day, one to six meals, each name once; leave out to keep their day. |
| `day[].name` | one of `breakfast`, `mid-morning`, `lunch`, `afternoon`, `dinner`, `evening-snack` | yes | The meal: breakfast, mid-morning, lunch, afternoon, dinner or evening-snack. |
| `day[].kind` | one of `main`, `snack` | yes | main or snack. |
| `meals` | object |  | With meals: per weekday (mon…sun), the meals to bring every week. |
| `meals.fri` | list, each one of `breakfast`, `mid-morning`, `lunch`, `afternoon`, `dinner`, `evening-snack` |  |  |
| `meals.mon` | list, each one of `breakfast`, `mid-morning`, `lunch`, `afternoon`, `dinner`, `evening-snack` |  |  |
| `meals.sat` | list, each one of `breakfast`, `mid-morning`, `lunch`, `afternoon`, `dinner`, `evening-snack` |  |  |
| `meals.sun` | list, each one of `breakfast`, `mid-morning`, `lunch`, `afternoon`, `dinner`, `evening-snack` |  |  |
| `meals.thu` | list, each one of `breakfast`, `mid-morning`, `lunch`, `afternoon`, `dinner`, `evening-snack` |  |  |
| `meals.tue` | list, each one of `breakfast`, `mid-morning`, `lunch`, `afternoon`, `dinner`, `evening-snack` |  |  |
| `meals.wed` | list, each one of `breakfast`, `mid-morning`, `lunch`, `afternoon`, `dinner`, `evening-snack` |  |  |
| `weekdays` | list, each one of `mon`, `tue`, `wed`, `thu`, `fri`, `sat`, `sun` |  | With everything: the weekdays, mon…sun. |

### pause_weeks

**Pause deliveries** · write, undoable · shows the receipt card

Pause the user's Calori meal deliveries for whole weeks; paused weeks are neither delivered nor billed, and deliveries restart by themselves after the last one. from is the Monday of the first week, no earlier than the first week that can still change (get_deliveries); to is the Sunday of the last. At most 8 weeks per call; it only adds paused weeks (edit_pause ends or shortens one). If the user wants no end date ("indefinitely", "until I say"), never stack pauses to fake one: they would restart deliveries and billing on a date the user never chose. Offer a pause of up to 8 weeks first; if they still want no end date, use cancel_deliveries. It happens right away; the user sees it in the Calori app with Undo.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | date | yes | Monday of the first week, YYYY-MM-DD. |
| `to` | date | yes | Sunday of the last week, YYYY-MM-DD. |

### edit_pause

**End or shorten a pause** · spends money

End (remove) or shorten the user's pause of Calori meal deliveries, so deliveries and billing restart. This restarts paid deliveries: confirm with the user before calling, because the call itself is their approval. from is a Monday inside the pause; for shorten, to is the new last Sunday.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | date | yes | A Monday inside the pause, YYYY-MM-DD. |
| `action` | one of `remove`, `shorten` | yes | remove ends the pause; shorten ends it earlier. |
| `to` | date |  | For shorten: the Sunday of the last week that stays paused. |

### cancel_deliveries

**Pause deliveries with no end date** · write

Pause the user's Calori meal deliveries with no end date, until they restart them: what to use when the user wants to pause indefinitely or stop their deliveries. Starts from the first week that can still change; weeks already locked still arrive and are billed. edit_pause restarts them; their account, targets and food logging stay. Offer a pause of a set number of weeks first (pause_weeks, up to 8), which restarts by itself; use this when the user still wants no end date. Confirm with the user first.

No parameters.

## Delivery

### get_deliveries

**Deliveries** · read

The user's Calori meal deliveries: today's delivery and its live courier state (ready, booked, on the way with a tracking link and ETA, delivered), the next delivery and its meals, the earliest week that can still change (its meals, ordering cutoff, estimated total after codes and credits, whether it's paused), past orders, pauses and the payment card. Money is integer cents in the given currency. Calori meals are delivered in Helsinki, Espoo, Vantaa, Tampere, Turku, Stockholm and Solna; anyone else has none. Calori delivers every week of the year, public holidays included; a rare exception shows as a paused week here.

No parameters.

### send_delivery

**Today's bag: courier or pickup** · write

Get today's Calori bag to the user: book a Wolt courier now to bring it from the kitchen to their address (how courier; only when the bag is ready, the kitchen is open and no courier is on the way, as get_deliveries shows; Wolt texts the user), or tell Calori they'll pick it up from the kitchen themselves (how pickup). For a courier at the same time every week, use set_delivery_time.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `how` | one of `courier`, `pickup` | yes | courier: book a courier now. pickup: the user collects it from the kitchen. |
| `note` | string |  | With courier: a note for the courier (door code, floor). |

### set_delivery_time

**Standing courier time** · write, undoable · shows the receipt card

Set when Calori books the courier for the user's bag, with no tap, every week: per drop (the Sunday-ready bag, the Wednesday-ready bag), at a time on the ready day or the day after, or as soon as it's ready (the kitchen's opening time). If the kitchen is closed at that time, Calori books at its first open time in the window. mode off ends it. It happens right away, with Undo in the Calori app.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `drop` | one of `sunday`, `wednesday` | yes | sunday for the Sunday-ready bag (Mon–Wed meals), wednesday for the Wednesday-ready one (Thu–Sun meals). |
| `mode` | one of `at`, `asap`, `off` | yes | at a time, asap when the bag is ready, or off. |
| `day` | one of `ready_day`, `day_after` |  | For at: ready_day or day_after. |
| `time` | string |  | For at: the local time, HH:MM. |

## Server instructions

What the server tells the assistant's model when it connects:

> Calori is the user's own nutrition service: daily nutrition targets set from their goal, body and activity, what they ate, food logging, food likes and dislikes, and (in Finland and Sweden) weekly Calori meals delivered to their door. Read before you answer: get_days for their day, get_me for who they are and their account. When they want to see today or another day, call show_day; when they want to see, change or order their coming week of Calori meals, call preview_week: each shows them Calori's own card. Act only when the user asks. When they're choosing from a menu, call score_menu first: the numbers are Calori's, never yours. After any food purchase you placed or saw, on any rail, call record_order (not log_food). When they want different daily numbers ("2,200 kcal", "160 g protein", "fewer carbs"), call set_eating_change, one subject per call; set_profile's goal is only for a named goal. Everything is in kg and cm: convert first. Every change shows in the user's Calori app, and most can be undone (undo). The user disconnects an assistant or deletes their Calori account at https://calori.health/account: you can't do either for them, so tell them to go there. Calori is for everyday eating and wellness: it doesn't diagnose or treat any condition.
