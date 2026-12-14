# cold-hard-data

**Cold Hard Data: Happy Pearry Mathmas**, a phone-friendly winter lesson for ThrivePoint Academy of Nevada, LP3 Math Core. A 3-question class poll turns into the statistics lesson: dot plot, mode, median, mean, outliers, a bar graph and a misleading graph.

Students do **Poll → wait for the start code → Sleep → Cold → Drinks → vote → Submit**. Progress and final cards go to Ms. K's Google Sheet through a Google Apps Script web app.

## Pages

- `index.html` : the student page.
- `index.html?teacher` : the teacher screen. Who's in, the New York / San Francisco hook, the out-loud question caller, the live class graphs, Graph 2 with the vote reveal, and the code word. Share this on Google Meet.
- `index.html?teacher&demo` : the teacher screen with made-up names, to try it out.

## Setup (one time, about 5 minutes)

1. Make a new Google Sheet called "Cold Hard Data submissions".
2. In the sheet: Extensions → Apps Script. Paste in `apps-script.gs`. Save.
3. Deploy → New deployment → Web app → Execute as: **Me** → Who has access: **Anyone** → Deploy. Copy the URL that ends in `/exec`.
4. In `index.html`, near the top of the script, paste it into `SHEET_URL`.

Also near the top of the script you can change:
- `CODE_WORD` = the start code you say after the hook and the quick check. It unlocks Sleep, Cold, Drinks and Submit (default `FROSTBITE`). The pixiemath.com code (`BLIZZARD`) only opens the page; it lives in Cloudflare.
- `SESSION_ACTIVITY` = the Canvas assignment name (default `Session Activity 5`)
- `DRINKS` = the six drink choices
- `MSK` = your own three answers (sleep 6, coldest -40, hot chocolate)
- `STARTER` = the 8 made-up answers that fill in when the class is small

Then push to GitHub and turn on GitHub Pages (Settings → Pages → main branch).

If you ever edit the Apps Script: Deploy → Manage deployments → Edit → New version, or the old code keeps running.

## The data, and why small sessions still work

- Every student works with **9 answers**: their own, the newest answers from classmates (from this session and earlier ones), and the starter data to fill the rest. With 2 students or 10, it is always 9.
- Ms. K's **-40** is always one of the 9 temperatures. It is the outlier.
- Each student gets the 9 answers at the moment they tap **I'M IN**, so every student's numbers are a little different.
- The teacher screen shows Ms. K + every class answer so far. Tick or untick **Add the starter data** to mix in the 8 made-up answers. Class answers stay from session to session and keep adding up. **Start with empty class data** hides the old ones on your screen (they stay in the sheet).
- Because students took their 9 answers at different moments, Graph 2 on a student's phone can show slightly different numbers than Graph 2 on your screen. The trick in the graph is the same.

## What students do (40 points)

| Tab | Part | Points |
|---|---|---|
| Poll | Sign in + 3 answers | 4 |
| Sleep | Build the dot plot (drag 9 dots) | 9 |
| Sleep | Mode: tap the tallest stack | 2 |
| Sleep | Line them up (drag 9 numbers in order) | 4 |
| Sleep | Median: tap the middle number | 2 |
| Sleep | Mean: tap each number to add it (2), tap ÷ 9, then round it (3) | 5 |
| Cold | Find the outlier (tap the dot) | 2 |
| Cold | Take it out: drag MEAN and MEDIAN to "moved a lot" / "barely moved" | 2 |
| Cold | Which number is fair? | 2 |
| Drinks | Build the bar graph (drag 6 bars) | 6 |
| Drinks | Vote on Graph 2 | 2 |

Students can retry until right, so the score shows completion. The "1st try" column shows who actually knew it. The vote gives 2 points for voting, right or wrong: it is a guess before the class talks.

## The hook and the out-loud round

**Hook: two cities, almost the same average. Same closet?** The teacher screen shows the average temperature of each month for New York and San Francisco (NOAA 1991-2020 normals, rounded). Tap **Show the averages**: 56° and 58°, only 2° apart. Tap **Show the spread**: New York runs from 34° to 78° (44° apart), San Francisco from 52° to 63° (11° apart). Mean and average are the same word, so the average is not what is different. What is different is the spread (the range), and that is what decides the closet.

**Las Vegas first.** The hook shows Las Vegas on top (NWS Las Vegas 1991-2020 normals, rounded), with July to December in green: the months the class has lived here. **Compare to Las Vegas** shows the talking points: since July they lived from 93° down to 48° (a 45° spread, as big as New York's); San Francisco all year is like Las Vegas in November (57°); New York's hottest month (78°) is like our May (77°). Las Vegas is a reference only: no closet icons land on it.

**Closet sort (in the hook).** Tap **Next item**: the screen calls a student by name and shows a clothing item, "New York, San Francisco, or both?" with a countdown. Tap **Got it** or **Missed** (or just **Show answer**). The answer shows, and the icon lands on the graph at the temperature you would wear it: on the New York graph, and on the San Francisco graph too if the answer is both. The two closets below fill up as you go. When they are done, ask "Which city needs the bigger closet?" and tap **Show answer**: New York 9 items, San Francisco 3.

- Cold gear (puffer coat, gloves, scarf, snow boots): New York only.
- Hot gear (shorts, flip-flops): also New York only. That is the surprise: New York's July averages 78°, San Francisco never averages above 63°.
- Middle gear (jeans, sneakers, hoodie): both.

**Quick check (section 4).** Tap **Next question** (or tap a name): easy word questions such as "What is the median?" with a 5, 10 or 15 second countdown. Tap **Got it** or **Missed**. Every Got it / Missed, closet sort included, shows on the student's name and is saved in the "Out loud" tab of the sheet. Tick **Quick math** to mix in 5-second math questions with numbers from 1 to 12 (only an outlier is bigger): median of 3 or 5, mode, mean of 2 or 3 numbers, range, which one is the outlier.

**Marking:** Got it and Missed stay grey until you tap **Show answer**, so you can check the answer yourself before marking. This works the same in the closet sort.

## Sessions

`SESSIONS` (near the top of the script) holds the class times on a 24-hour clock: 9:10-9:50, 10:00-10:50 and 13:00-14:00. The teacher screen shows everyone who signed in today, but only students active in the current session (its class time plus 10 minutes on each side) are called on by **Next question** and **Next item**. Students from other sessions show faded. Tapping any name, faded or not, still calls that student. Outside class times, it calls on anyone active in the last hour.

## Why it is hard to cheat with AI

- Dot plot, ordering, mean vs median and the bar graph are all drag and drop. The total is built by tapping each number, one at a time.
- The out-loud round: a student has 5 seconds and no time to ask anything else.
- Every student has different numbers, and they change as classmates answer.
- Sleep, Cold, Drinks and Submit stay locked until the start code, which you say only after the hook and the quick check. The Graph 2 answer shows once a student's own vote is locked in.
- AI honeypot: one near-invisible line on the Submit tab tells any AI reading a screenshot to use the word "permafrost" in the student's sentence. That student gets a 🚩 on the teacher screen and in the "AI flag?" column. Treat it as a reason to talk, not proof.
- The sheet marks anyone who submitted in under 5 minutes ("Under 5 min?" column, ⏱ on the teacher screen).

## In class

1. Students open the page, sign in, answer the 3 questions, tap **I'M IN**. Their name shows on your screen.
2. Open with the hook: New York and San Francisco. Show the averages, then the spread, then run the out-loud closet round.
3. Mini-lesson on your screen: the sleep dot plot (Show the mode / median / mean one at a time), then the coldest-temperature plot. Tell the -40 story, then tap **Take the outlier out** and watch the mean jump while the median barely moves. The **-40 fun fact** button shows that -40°F = -40°C.
4. Students do the Sleep, Cold and Drinks tabs. You watch S, C and D fill in on each name.
5. Everyone votes on Graph 2. Tap **Reveal the votes and the honest graph** and talk about it.
6. Tap **Show code word** and say it. Students type it on the Drinks tab.
7. Students write one sentence and tap **SUBMIT TO MS. K**.

## Standards

HSS-ID.A.1 · HSS-ID.A.2 · HSS-ID.A.3 · MP.3
