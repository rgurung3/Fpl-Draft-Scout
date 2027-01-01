# Draft Scout

A small helper app for FPL Draft leagues. Enter your team ID and it finds your
league, rates every player, and shows you:

- **Waiver targets**: free agents who rate higher than your weakest player in the same position, each with a one-line reason (for example "easier fixtures +14, better form +12. But Porro has more attacking threat −6"). Each swap also says if the player you'd drop starts for you, what it does to your best eleven, how many minutes both players have played lately, and warns when a player has few minutes so far. Swaps that would lift your best eleven by a real amount (at least 0.5 strength) are labelled **Worth doing**, at most two, the biggest lifts first and listed first; the rest are **Small upgrades**, and when none is worth doing the page says **No move needed this week**. Under each swap, **Or drop instead** lists up to two other players you could drop for the same claim, with what each does to your best eleven. A "Keep" button protects a player from being suggested as a drop, or as a player to give in a trade idea (it's saved in your link). Players with a 75% chance of playing are included, with a warning and a fully fit backup. If the player you'd drop is a proven scorer (a big points season in the last two) who is out or in a slump, a note says so, with last season's points. For an injured player it also says how long he's out, from his return date: **Worth holding** if it's 4 gameweeks or fewer, **Fine to let go** if it's 10 or more, **Your call** in between or when there's no return date, along with how many gameweeks are left after he's back. A player who is new to the Premier League and getting more minutes gets a **New signing** line instead. They're notes only: the swap is still suggested
- **Back in play** (on the main page, under the waiver targets): players coming back from an injury or a ban, before their rating has caught up with them. Someone who has been out has no recent points, so he rates low for weeks after he's fit; here each one gets his rating now and a rating for **when he's fit** (for example "Rated 19 now, about 70 when fit. 137 points last season"). Three groups: **Back now** (fit again, no points in the last 30 days), **Back soon** (back within 3 gameweeks, or only a doubt) and **Out for now** (no return date yet, or a longer wait). A free agent shows who you'd drop for him and what it does to your best eleven once he's fit, a player another manager owns has a **Build a trade** link, and your own are marked. It follows the Next 5 / Until the break toggle and your Keep list (see Back in play below)
- **Your team this week** (on the main page, under the waiver targets): your best lineup for the coming gameweek drawn as a pitch (the formation, each player's rating in a circle, his opponent and whether it's home or away, and a ! if he's a fitness doubt), with your bench beside it in the order the subs should come on. Next to it, side by side, is the **next best lineup**: the strongest eleven in a different formation, with who comes in from the bench and who goes out, and how much weaker it is. A player whose club has no game that week is benched and marked **No game**. It follows the Next 5 / Until the break toggle
- **Players by club** (on the main page, under the waiver targets): every Premier League club, A-Z or best moves first. Open one to see its whole squad with who owns each player. A free agent shows the claim that helps your best eleven most (who you'd drop and what it does for you, such as "Claim, drop Porro, You +2.5"), or says he wouldn't improve it, along with any injury news. A player another manager owns shows your best one-for-one trade for him, what it does to both teams and whether it's fair, with a **Check this trade** link that opens the trade analyzer with that trade already ticked and run. If you'd rather drop or give someone else, the **other options** are listed under it: up to three players for each claim or trade, best first (an option that only lifts your best eleven a little is tagged **Small lift**). It follows the Next 5 / Until the break toggle and your Keep list
- **Trade analyzer** (its own page, `/trade`): pick players from your squad and another manager's, and see how the trade changes both teams' best eleven, and whether it's a fair offer they might accept. Above it, **Trade ideas by club** lists every Premier League club: open one to see its whole squad, who owns each player, and for each player another manager owns, your best one-for-one offer (which of your players to give, what it does to both teams, and whether it's fair), with a button that checks it in the analyzer
- **League hub** (its own page, `/league?league=<league id>`: the one link to send to the whole league). The normal link is view-only: it opens on the choices (**Your matches** once it knows who you are, **Banter**, **Recap**, **Trades and moves**, **Odds**, **Halfway report**, **Charts** and **Rivalries**) and loads only what a friend picks, with no link into the rest of Draft Scout. Add `&full=1` to get the full version for one friend: it also has a **My team** choice and a way back to the main page. This is a convenience, not a lock (anyone who adds `&full=1` gets it). Add `&tab=banter` or `&tab=charts` to open straight on one. Old `/banter` and `/charts` links still work and redirect here. The address never has a team ID in it, so a link copied from the address bar is safe to send (your own team is highlighted from the team this browser last used). The first time someone opens the link, a pop-up asks **who they are** and they pick their name from the league's list. It's remembered in that browser only (nothing is stored on the server, and it never goes in the address), and **Not you?** fixes a wrong pick. The hub then opens on **Your matches**: your next opponent with both squads' strength, who's the favourite, recent results and your record against them, then the rest of your season's matches with each opponent's table place and strength. The coming gameweek's three **match-ups** (the hot match of the week, a "Battle for 3rd" and a "Wooden spoon watch", each a different match, so nobody is on two) are pinned above the choices, so they show whichever one is open, and once the gameweek is being played each shows its live score and how many players each side still has to play (an estimate until the gameweek ends). Banter: a **"Gameweek N in review"** section that is new every week (the best and worst score, the biggest win, the closest match, who climbed and fell most), **season awards** from three finished gameweeks (Points machine, Fortress, Mr Consistent, Boom or Bust and Unluckiest), and a **luck chart** (each manager's real league points against the points they'd have if they'd played everyone every week: bars right are lucky, left are unlucky) and facts to argue about (unluckiest and luckiest manager, harshest loss, winning and losing runs, biggest beating, closest match, lowest and best scores). Two facts show at first, with a button for the rest. Banter also has the **points scored and conceded** chart (one dot per manager, so you can see who's strong and who's been lucky) and **Who's cheering for whom** (every fixture of the gameweek with the managers who own players on each side, and a **side battle** wherever two managers who play each other each have two or more players on opposite sides of one fixture, which also shows on their match-up card and in your next match), and each match-up card at the top shows how that pair has got on against each other before (this season, and saved seasons once there are some). Playful teasing, a notch sharper than it used to be (it pokes at the result or the decision, never at the person), with three wordings of every line that rotate from week to week, all worked out from the numbers. Banter asks again each time you open it
- **Free agents**: a sortable, filterable table of everyone unowned in your league, with both ratings (next 5 and until the break) and upcoming fixtures. It shows the top 15 at first, with a button for more
- **Charts** (in the league hub; head-to-head leagues only): the **league race**, which has a switch between two views of the same results: **points** (each manager's league points climbing from 0 after every gameweek, so you can see how far apart they are) and **places** (each manager's table place after every gameweek, 1st at the top, so you can see who overtook whom, with who has been top longest and the biggest climb and fall), then a grid of weekly scores shaded against the league average with each week's W, D or L, and **weekly scores** (each manager's lowest, average and best week, so you can see who's steady and who's boom or bust), **who owns which club** (a **Squad DNA** bar for each manager showing their 15 players split by club, the most all-in squad first, with a switch to a grid of every manager against the 20 clubs; a note on who is hit when a club has no game, or two games, in the next gameweek), **where the points are** (for each club, the season points of its players owned in the league against those still on the wire, with the best free agent at each club, so you can spot clubs whose good players are going unclaimed), **the club market** (under it: which clubs the league has been claiming players from and dropping them from on the waiver wire, as green and red bars, with a line or two of banter), and **squad strength** (every manager's best eleven ranked by its average rating, the same number as League squads on the main page, with the Next 5 / Until the break toggle; select a row to see what their rating is made of (form, points per game, fixtures and so on) against the league's average, then their eleven and bench, with a "running hot" or "running cold" note on players whose recent form is well above or below their season average). Each bar also shows how much it has moved since the end of the last gameweek (green up, red down), and a **strength over time** line chart above the bars follows every manager day by day. Selecting a row splits that change in two, so you can tell whether the **same players' ratings moved** or **different players came into the eleven** (who came in, who left, the biggest riser and faller, and which parts of the rating moved). This history only exists for the league the daily job saves (see Saved seasons and Rivalries below)
- **Odds** (in the league hub; head-to-head leagues only, from three finished gameweeks): every manager's chance of every finishing place, worked out by playing the rest of the season out 4,000 times. How many points a manager is expected to score in a week from here is mostly their scoring so far (recent weeks count more), plus their squad's strength rating and a little of how their league results have gone. It also shows the title, top three and wooden spoon chances beside it, and selecting a manager says what is behind their odds: whether they are rising or slumping, how strong their squad is, whether their league points are lucky or unlucky, and their best move so far. Under the grid, a chart shows how each manager's title, top three or wooden spoon chance has moved after every gameweek. It's a guide, not a prediction: it doesn't know about injuries or fixtures (see How season odds work in NOTES.md)
- **Halfway report** (in the league hub; head-to-head leagues only, from 15 finished gameweeks): the season at the break. A headline (who leads, who has scored the most, who is bottom), **awards** (Points machine, Fortress, Mr Consistent, Boom or Bust, Luckiest and Unluckiest, Best and Worst week, Longest winning run, Biggest win, Comeback kid and Fallen giant, and from the waiver and trade records Waiver wizard, Always on the wire, Move of the half and Move to forget), **the table** with each manager's record, points scored and conceded, average and last five results, a **report card** for every manager (tap to open; yours starts open: a line about where they stand, their titles, best and worst week, highest and lowest place, luck and what their moves have brought), and **the second half**, the title odds from the Odds page. The season is 38 gameweeks, so the halfway mark is GW19; before GW19 has finished the page says it is the report so far. Every number and line is worked out in Python (no AI), and the moves and odds are optional extras: without them the report is drawn without those parts (see How the halfway report works in NOTES.md)
- **Rivalries** (in the league hub): the **head-to-head grid** (every manager's won-drawn-lost record against every other manager this season, with the points when you select a row) on top, then pick two managers and see every match between them, who won, the overall record and a bar chart of the margin in each meeting. Seasons are saved automatically from now on (see Saved seasons and Rivalries below), so next year this shows this season too
- **Weekly recap** (in the league hub; head-to-head leagues only): the gameweek in words, updated as the games finish. While a gameweek is on, it says who's ahead in each match, how many players each side still has to play, how the side that's behind is placed ("wide open", "still alive", "a long shot", "needs a miracle" or "all but over"), who is carrying the leader and which big names the other side still has to come (or that they'll need luck). Once the official results are in, the final recap picks out the talking points of the week (the biggest win, the closest match, the highest and lowest score), lists who moved up or down the table as bullet points, and then lists every result. Each result gets a tag where it earns one (**Upset**, **Stomping**, **Nail-biter**, **Draw**), the reason an upset counts, and a line on who made the difference (for example "Saka 14 and Salah 11 led Team A. Team B's best was Palmer on 6"). A new recap is written when a match day finishes (about 3 to 5 a gameweek, with a short one after the first games), and the scores behind it are shown underneath. Draft Scout works out every number itself; an AI only chooses the words, and without the AI the page shows a plain version of the same recap (see The weekly recap below)
- **Deals** (in the league hub; any league): trades and waiver moves judged on the points they have actually brought. A **Deals of the week** card at the top of the Recap says which side came out ahead of a recent trade (a compliment for them, a joke at the expense of the side that didn't), the pickup of the week, a player who was dropped and then scored (**Dropped and regretted**) and free agents that **everyone missed** (nobody bid). The **Trades and moves** choice starts with **Is being active paying off?**: every waiver and free-agent claim and every trade judged on the points it brought against the player given up, a bar for each manager, who has made the most of the wire and who has never touched it, and the best and worst single moves (raw points, whether or not the player started, so claims look a little better than they are). It also lists every trade this season with the points each side has got since, and after four finished gameweeks says whether it was worth it. A small gap is called "too close to call" (see Trades and deals below)
- **Next 5 / Until the break**: a toggle that switches every rating on the page between the next 5 gameweeks and everything up to the next international break
- **League squads**: how every manager's best legal eleven (one keeper, 3-5 DEF, 2-5 MID, 1-3 FWD) stacks up, with your squad highlighted

## Run it

You need Python 3.10 or newer (the AI recap's library needs it).

```bash
pip install -r requirements.txt
python app.py
```

Then open http://127.0.0.1:5000

## Your team ID and personal link

On draft.premierleague.com, open your team's Points page. The number after
`/entry/` in the address bar is your team ID. Enter it in Draft Scout and it
looks up your league for you.

Once loaded, the address bar shows your personal link, for example
`http://127.0.0.1:5000/?team=276914`. Bookmark it and you'll land straight on
your own view. Everyone in the league can do the same with their own team ID.
There are no accounts: anyone with a link sees that team's view, which only
uses data the Draft site already makes public.

## Check it against your league

```bash
python check_league.py 12345          # by league ID
python check_league.py --team 276914  # by team ID, the way the browser does it
```

It loads the league through the app and prints a short report. Lines
starting with `!!` need a look: missing managers, owners that don't match
anyone in the league, your team not being in the league it found, squads
that aren't 15 players, missing xGI data, or clubs without fixtures.

At the end it lists the biggest risers and fallers between the "next 5"
and "until the break" ratings, e.g. `Pedro Porro (DEF, TOT): 34 -> 62 (+28)`.
Use it to check the season settings move the right players.

For head-to-head leagues it also checks the weekly results were found for
every manager and that the league points it works out match the official
table.

## Deploy to Render

Render runs the app on its servers so it has a public address. It deploys
straight from GitHub and redeploys every time you push to `main`.

1. Sign up at https://render.com with your GitHub account.
2. In the Render Dashboard click **New** > **Web Service** and pick this repo.
3. Fill in:
   - **Language**: Python 3
   - **Branch**: `main`
   - **Build command**: `pip install -r requirements.txt`
   - **Start command**: `gunicorn app:app --workers 1 --threads 4 --timeout 60`
   - **Instance type**: Free
4. Click **Deploy Web Service** and watch the log. When it says the service
   is live, open the `onrender.com` address at the top of the page.
5. First check: open `/api/team/<your team ID>` on the live address. JSON
   with your league means it works. An error mentioning 403 means the Draft
   site is blocking Render's servers.

Notes:

- Render reads the Python version from `.python-version` (3.12, the same as CI).
- `python app.py` is only for your own computer. On Render, gunicorn runs the
  app and debug mode stays off.
- Environment variables are optional. The AI-written recap needs two, added
  under **Environment** in Render, never in the code: `ANTHROPIC_API_KEY` (your
  key from the Anthropic console) and `RECAP_MODEL` (the name of the Claude
  model to use, copied from Anthropic's model list). Without them the Recap
  page still works, with a plain version of the recap.
- On the free plan the app sleeps after 15 minutes without visitors. The first
  visit after that takes about a minute while it wakes up (Render shows a
  loading page meanwhile). To keep it awake, see below.

### Keeping it awake on the free plan

Set up a free uptime monitor (for example UptimeRobot or cron-job.org) to
visit `https://<your app>.onrender.com/health` every 10 minutes. `/health`
just answers `ok`: it doesn't call the FPL servers and uses almost no
bandwidth. Use `/health`, not a page with league data, which is hundreds of
KB each time.

Only do this for one service. Render gives each workspace 750 free hours a
month, and one service that never sleeps uses about 720-744 of them. A
second always-awake service would run out mid-month and Render would
suspend both. The alternative is Render's cheapest paid instance, which
never sleeps and is also faster.

## How the trade analyzer works

Pick a manager, tick the players you'd give and the players you'd get, and
press **Analyze trade**. Both sides need the same positions (one DEF for one
DEF, say), because every Draft squad keeps 2 GKP, 5 DEF, 5 MID and 3 FWD.
The analyzer is its own page: press **Trade analyzer** under the league bar on
the main page. You can also open any team in League squads and press **Build a
trade with this team**, which opens the analyzer with that manager picked.

The analyzer works out both teams' best legal eleven before and after the
trade and compares their strength (the same number League squads shows). It
also shows where the change comes from: how many rating points each position
gains or loses in the best eleven. For example, giving a midfielder and a
forward for a better forward and a weaker midfielder might show `MID −25` and
`FWD +25`. If the weaker midfielder doesn't make your eleven, one of your own
players takes his place, and the breakdown and formation show that too.

Then it gives one of four verdicts:

- **Good for you and fair**: your team gets stronger and theirs doesn't lose much. Worth offering.
- **Good for you, but they lose out**: expect a no unless they badly need what you're offering.
- **Barely changes your team**: probably not worth the hassle.
- **Makes your team weaker.**

### Trade targets by position

At the top of the trade page, **Trade targets by position** ranks every player
another manager owns who would lift your best eleven, one position at a time:
**Defenders**, **Midfielders** or **Forwards** (no goalkeepers, you only play
one). The biggest lift comes first, ten show at first and **Show more** adds ten
more. Each row shows the player, his club, his owner, his rating and the same
offer as the club list below (who to give, your change and theirs, **Fair** or
**They'd lose**, the other options, and **Check this trade**). It follows the
Next 5 / Until the break choice and your Keep list. Free agents aren't trades,
so they stay in the main page's Players by club.

### Trade ideas by club

Above the analyzer, every Premier League club is listed A-Z (or best trades
first). Open a club to see its whole squad, by position, with who owns each
player (you, another manager's team, or a free agent). For each player another
manager owns, the page shows the one-for-one offer that lifts your best eleven
the most: which of your players of the same position to give, your change and
theirs, and a tag, **Fair** (their team doesn't lose much) or **They'd lose**.
The **other options** under it are up to two more players you could give instead
(best first; a **Small lift** tag means it helps you by less than 0.5). A player
you pressed Keep on is never offered.
**Check this trade** fills in the analyzer with that manager and those two
players and runs it. A player gets no idea if no offer lifts your best eleven by
at least 0.5. Free agents aren't trades, so they get no idea here; the main
page's **Players by club** is the same club list with a claim for each free
agent (who you'd drop, and what it does for your best eleven). It drops your
weakest player in his position (never one you've kept), and only shows a claim
that lifts your best eleven by at least 0.5. Its **Check this trade** links open
this page with the trade already ticked and run (the address carries `&with=`,
`&give=` and `&get=`).

Most one-for-one trades are close to zero-sum (what you gain they lose), so
expect most ideas to be tagged **They'd lose**; the number next to it tells you
how much. Anything bigger than one for one is built by hand in the analyzer.

Bench players don't count toward strength, so swapping bench players shows as
"barely changes". Ratings look at recent form and the next few fixtures, so an
injured star rates low even if he's back soon (the main page's **Back in play**
shows what he'd rate when fit). Use the verdict as a guide.

## How the rating works

Each player gets a 0-100 rating from recent form, points per game, attacking
threat (xGI per 90), share of minutes played, and fixture difficulty over the
next 3 gameweeks. Each stat is measured against the 95th percentile of
players with at least 180 minutes and capped there (players with fewer minutes count in proportion, not as zero), so one standout week
doesn't skew everyone else's rating. Weights differ by position (fixtures matter more for
keepers and defenders, xGI matters more for forwards). The total is then
scaled down if the player is flagged as doubtful or injured.

Because a rating is the sum of those pieces, the gain in a waiver swap splits
into piece-by-piece differences. The "Why" line under each swap names the
biggest ones in rating points, plus the biggest thing the player you'd drop
still does better.

### Until the break

The toggle at the top switches to a rating that looks ahead to the next
international break (the page shows the gameweeks, e.g. "GW6–10"). It's found
from the gameweek deadlines: a gap of more than 10 days between two deadlines
is a break. The window is always 3 to 10 gameweeks long. It's built the same
way as Next 5, with these differences:

- A 75% injury doubt counts as fully fit. 50% and below are handled as before.
- Three more stats count for the positions they matter to: clean-sheet chances
  (expected goals conceded per 90) for keepers and defenders, defensive actions
  (tackles, blocks, interceptions per 90) for defenders and midfielders, and
  creativity per 90 for defenders, so attacking full backs get credit.
- Recent form counts half as much (0.15 instead of 0.30), so fixtures and the underlying stats count for more.
- A player who is out but has a return date only loses the gameweeks of the window he'd miss, instead of rating 0 for all of it (this applies to Next 5 as well, so a one-match ban doesn't rate 0 over five gameweeks).

Your choice goes into your link (`&view=season`), so a bookmark remembers it.

You can tweak the weights in `WEIGHTS` and `SEASON_WEIGHTS`, the fixture windows in `LOOKAHEAD` and `SEASON_LOOKAHEAD`,
the scale in `SCALE_PERCENTILE` and `MIN_MINUTES`, and the trade verdict
thresholds in `TRADE_MIN_GAIN` and `FAIR_MARGIN`, all at the top of `app.py`.

### Back in play

A rating is built from what a player has done lately, so a player who has been
out rates low even when he's fit again: no recent points, and few minutes. Back
in play finds those players and gives each one a second number, his rating
**when fit**.

Who counts as coming back:

- **Back now**: at least 75% likely to play, flagged injured or suspended at
  some point this season, and no points in the last 30 days. (A fit player who
  was never flagged is just not being picked, so he isn't listed.)
- **Back soon**: out, with a return date that costs him 3 gameweeks or fewer,
  or only a doubt.
- **Out for now**: no return date yet, or a longer wait. This group starts
  closed.

The rating when fit is the normal rating with two changes: he counts as fully
available, and his missing recent form is replaced by his points per game. If
he has played under 180 minutes this season there is too little to go on, so he
is rated as if he had played this season the way he played his last season of
900 minutes or more (only for players ranked high enough before the season to
have been drafted, to keep the number of requests small).

A player is listed if he rates at least 60 when fit and that is at least 10
above his rating now. For a free agent the page shows the claim, worked out on
his rating when fit: who you'd drop and what it does to your best eleven.

It's an estimate. It assumes he walks straight back into the team at his old
level, and a rating built on a few games gets a **Small sample** tag. The
waiver targets, the lineup and the trade analyzer still use his rating now. The
settings are the `RETURN_` values at the top of `app.py`.

## The weekly recap

The **Recap** choice in the league hub writes the gameweek up in words. Draft
Scout works out every fact itself, and an AI only chooses the words, so it
can't get a score wrong:

- While a gameweek is on, it adds up each manager's starting eleven from the
  Draft site's live points (before auto-subs, which the Draft site makes when
  the gameweek ends, so a live score is an estimate) and counts how many
  players each side still has to play. The side that's behind gets an outlook:
  "wide open", "still alive", "a long shot" or "needs a miracle" (a rough
  comeback chance from how many players are left and what they usually score),
  or "all but over" if they have nobody left to play.
- Each live match also gets a story line: who is carrying the side that's
  ahead (their top scorer so far, from 6 points), then what the side behind
  still has to come. A big name still to play is a player rated 65 or more
  (Draft Scout's 0-100 rating, as in the waiver targets) or rated 50 or more
  with an easy fixture (difficulty 1-2), shown with their opponent, for example
  "Foden (rated 82, home v BHA, an easy fixture)". If the side behind has no big
  name left it says they'll need luck, and if they have nobody left to play it
  says the odds are with the leader. Nothing is said about luck when the
  ratings couldn't be loaded. These story lines sit in the scoreboard under the
  written text; the written text itself gives the talking points so far (the
  biggest lead, the closest match and the highest score so far) and doesn't
  repeat the scoreboard.
- A new recap is written each time a match day finishes, so a gameweek gets
  about 3 to 5. After only a few games (a lone Friday game, say) it's a short
  early look of 2 or 3 sentences. When the official results are in there's a
  final recap: the talking points of the week (biggest win, closest match,
  highest and lowest score) in a few lines, the table moves as bullet points,
  then every result with the winner in bold. The written part doesn't repeat
  the results or the table moves, because the page lists them right below it.
  Tags: a win by 20 points or more is a **Stomping**, by 5 or fewer a
  **Nail-biter**. It's an **Upset** if the winner sat 3 or more table places
  below the loser going into the gameweek, or had a squad rated at least 2
  points weaker (the average rating of a manager's best eleven, as in League
  squads, using the squads as they are now). Either reason is enough, and the
  page lists which applied. The player line names the winner's top two scorers
  and the loser's best, plus a flop (a starter who played and scored 1 point or
  less). Players' own points are shown, never added up, because the official
  totals include auto-subs and bonus points.
  Until the first game of a gameweek has finished, the page keeps showing last
  week's final recap. The scoreboard shown while the games are on also names
  the best scorers so far.
- Each recap is written once and kept, so the first visitor after a stage
  changes waits a few seconds and everyone after that just reads it. They're
  kept in memory, so a restart writes the current one again.

The AI part is optional and needs two environment variables:
`ANTHROPIC_API_KEY` and `RECAP_MODEL` (the Claude model name, from Anthropic's
model list). On Render add both under **Environment**. On your own computer set
them in the terminal before `python app.py`, for example
`export ANTHROPIC_API_KEY=...`, and never put the key in the code. Without them,
or if the AI call fails, the page shows a plain version of the same recap, so
it never breaks. Only leagues listed in `RECAP_LEAGUES` (top of `app.py`) get
AI recaps, because each one costs a little (a cent or so); other leagues get
the plain version.

Team (manager) names stand out in the written text: team names are often several
words, or even contain a footballer's name, so they blur into the sentence around
them. The server wraps each one in `**` (for example `**Wattu Wanderers** lead
**Fat Ben** 45-31`), the AI is told to do the same, and the pages show the name in
bold. Footballers are plain, with their points in brackets after, for example
`Saka (14) is carrying **Team A**`. The same bold is used for team names in the
hub's banter facts, the table moves, the live scoreboard notes and the rivalry
sentences.

Settings at the top of `app.py`: `RECAP_LEAGUES`, `RECAP_MAX_LIVE_STAGES`,
`RECAP_SHORT_SHARE`, `RECAP_EFFORT`, `RECAP_TIMEOUT_SECONDS`,
`RECAP_RETRY_SECONDS`, `STAR_MIN_POINTS`, `MOVE_MIN_PLACES`, `UPSET_MIN_PLACES`,
`UPSET_MIN_STRENGTH`, `STOMPING_MARGIN`, `NAILBITER_MARGIN`, `FLOP_MAX_POINTS`,
`STANDOUT_RATING`, `EASY_FIXTURE_RATING`, `EASY_DIFFICULTY`,
`PLAYER_POINTS_SD` and `COMEBACK_LEVELS`.

## Trades and deals

The **Deals of the week** card (top of the Recap) and the **Trades** choice in
the league hub judge real trades and waiver moves on the points the players
have actually scored since. Draft Scout works out every number and writes every
line itself, with no AI, and nothing has to be saved: the Draft site keeps the
trades, the claims and each finished gameweek's points.

- A deal counts from the first gameweek after it was agreed, over the gameweeks
  that have finished. For each side it adds up the points of the players they
  received and of the players they gave up. The two sides' swings are exact
  opposites.
- Points in one gameweek are very lucky, so a swing only gives a winner when it
  is bigger than the luck you'd expect from the players involved (more players
  and more gameweeks need a bigger gap), and at least 6 points. Anything smaller
  is "too close to call". Until four gameweeks have finished the wording is
  "ahead so far" and "behind so far"; after that it's **Worth it**,
  **Regretted** or **A wash**.
- The side that came out ahead gets a compliment and the other side a joke
  (about the deal, never the person). The same deal always gets the same line.
- **Pickup of the week** and **Dropped and regretted** look at that week's
  waiver and free-agent claims: the player added against the player dropped for
  him over one gameweek, if it's 6 points or more.
- **Everyone missed this one** names the best rated free agent, and the free
  agent who scored most last gameweek, if nobody has bid for them in the last
  7 days.
- Points are what the players scored, whether or not they started, so it's a
  guide to how a deal is going, not a verdict on the managers.

Settings at the top of `app.py`: `DEAL_MIN_SWING`, `DEAL_WIN_SIGMAS`,
`DEAL_ROBBERY_SIGMAS`, `DEAL_SETTLED_WEEKS`, `DEAL_NEWS_WEEKS`, `DEALS_SHOWN`,
`MOVE_MIN_SWING`, `MISSED_MIN_RATING`, `MISSED_HAUL_POINTS` and `MISSED_DAYS`
(the wording is in the lists next to them).

## Saved seasons and Rivalries

The Draft site deletes a league's results when it renews for a new season, so
Draft Scout keeps its own copy in the `history/` folder:

```bash
python save_snapshot.py 52607   # saves history/<season>/league_52607.json
```

A GitHub Action (`.github/workflows/snapshot.yml`) does this every day and
commits the file if it changed, so you don't have to. The **Rivalries** choice
in the league hub reads those files plus this season's live results: pick two
managers and see every match between them, who won, and the overall record.
It only has seasons from the day saving started. Last season can't be
recovered from the API.

The same script also writes down how strong every squad is, in
`history/<season>/strength_<league id>.json`: one line a day with each manager's
strength in both views, what it is made of (form, points per game, fixtures...)
and their best eleven with each player's rating. The Draft site only knows how
strong squads are right now, so the only way to see how that moves from week to
week is to record it as we go. A day where nothing changed adds nothing. The
**Squad strength** section of the league hub's Charts page reads these files: the
line chart is drawn from them, and each manager's change since the end of the
last gameweek compares today's live numbers with the last day saved in that
gameweek.

## Notes

- Data comes from the public FPL Draft and FPL endpoints. They aren't
  officially documented, so they can change without warning.
- Responses are cached for 10 minutes to keep requests light.
