# B2C Marketing & OP: daily refresh runbook

This is a handoff pack. With it, any Claude conversation on any computer can refresh the **B2C Marketing & OP** dashboard: it pulls the data from Power BI, rebuilds the HTML, checks it, and publishes it.

Last good build: **4 Nov 2026, data pulled 15:52 MYT** (run folder `r04d`, with October re-pulled in `r31_r04d` and October FX synced to Power BI).

---

## 0. Where everything lives

| What | Where |
|---|---|
| Published dashboard (single HTML, about 30 MB) | GitHub `datamkt88/bi_dashboard` (private), branch **`main`**, file `index.html` |
| This pack: scripts, state, raw pulls, queries | the same repo, branch **`pipeline`** |
| Artifact copy of the dashboard | https://claude.ai/artifact/U2tWfjN39JkawcfuKumBDq (built by `make_art.py`) |
| This runbook (copy) | claude.ai project "Marketing & Ops Report", doc `claude/b2c-dashboard-refresh-runbook.md` |
| Power BI | Fabric workspace **B2C-AI**: models `AI Report_Marketing` (MK) and `AI Report_Product` (PR). Workspace **B2C-Player Profile**: model `Player Profile 360` (PP) |

The repo contains player IDs and revenue, so **keep it private**.

---

## 1. One-time setup on a new laptop

1. Install the **Claude desktop app** and sign in with the same account (nova88best@gmail.com).
2. In Claude desktop, add the **Power BI Modeling MCP server** (`powerbi-modeling-mcp`). It must appear in the conversation as `powerbi-modeling-mcp__connection_operations` / `dax_query_operations`.
3. In a browser on that laptop, sign in to Power BI / Fabric with the account that can read the two workspaces. The first `ConnectFabric` call opens a sign-in prompt **on the laptop**. Someone has to accept it, or calls time out.
4. In claude.ai, make sure **GitHub is connected** (Settings → Connectors) so the session can reach `datamkt88/bi_dashboard`.
5. Start the conversation **inside the project "Marketing & Ops Report"**. Open it in the desktop app on that laptop and choose **"Link to this computer"**. The cloud session reaches Power BI only through the linked laptop.
6. If a scheduled refresh will run on this laptop, it must be **awake, online and have Claude desktop open** at 09:00.

---

## 2. Start of every session (cloud workspace)

```bash
cd /home/claude
git clone -b pipeline https://github.com/datamkt88/bi_dashboard pipe   # needs the repo attached to the session (add_repo, push access)
cd pipe
git show origin/main:index.html > B2C-Marketing.html                   # the current dashboard = the pipeline's state
npm install                                                            # chart.js + playwright for the page check
export PYTHONPATH=. CHROMIUM=/opt/pw-browsers/chromium                 # CHROMIUM = whatever chromium the container has
```

Connect the three models (names get a suffix such as " 4"; use the name the tool returns):

```
connection_operations  ConnectFabric  workspace "B2C-AI"                model "AI Report_Marketing"   -> MK
connection_operations  ConnectFabric  workspace "B2C-AI"                model "AI Report_Product"     -> PR
connection_operations  ConnectFabric  workspace "B2C-Player Profile"    model "Player Profile 360"    -> PP
```

If a query returns "Refreshing the expired access-token has failed", reconnect. If calls say the device did not respond, the laptop is asleep or waiting on a sign-in.

---

## 3. Daily run (same month): step by step

`D` is the report date (normally today; the dashboard treats `D` as the partial day). `NN` is the new run folder, e.g. `r28`.

### 3.1 Generate the queries

```bash
python3 queries.py 2026-10-28          # writes queries/*.dax + queries/INDEX.txt (connection + expected header for each)
```

### 3.2 Run the pulls

**Cloud route (scheduled default since 30 Oct 2026; no browser sign-in).** Needs the app secret in `~/.pbi_secret` (chmod 600; never commit it) and `login.microsoftonline.com` + `api.powerbi.com` in Claude's allowed websites. Setup is in project doc `claude/power-bi-app-account-setup.md`.

```bash
python3 cloud/cloudpull.py /home/claude/pipe <D> rNN      # runs queries.py, pulls every query one at a time, writes raw/9*.txt + ids_rNN.json
```

It retries resets and Fabric capacity throttling by itself. If it still fails (secret missing or expired, 401/403, permissions), use the laptop route below. If the app secret is missing in a new cloud workspace, ask the user for it — do not look for it in git.

**Laptop route (fallback).** Run each `queries/<name>.dax` with `dax_query_operations` → `Execute`, `maxRows 300000`, `timeoutSeconds 300`, on the connection listed in INDEX.txt.

- **Each result must be saved to a file.** The tool saves results bigger than its inline limit to `tool-results/...-<id>.txt`. Small queries carry a `"pad",REPT("x",150)` column so they are always big enough. If a result still comes back inline, raise the pad to `REPT("x",400)`.
- The pulls are read-only, so retrying one is harmless.
- `pcD1` / `pcD2` / `pcD3` are per-customer daily chunks. If a chunk times out, cut its date range smaller.
- Then copy the results into the pack and note each id:

```bash
python3 grab.py /root/.claude/projects/<proj>/<session>/tool-results    # prints id | rows | header for each new pull
```

Write `ids_rNN.json` with the same keys as `r27c/ids.json`: `date`, `time` (MK/PR pull time `HH:MM`), `time2` (PP pull time), then one id per pull. `pcD` is a list of 1 to 3 chunk ids, in date order.

| key | query | conn | key | query | conn |
|---|---|---|---|---|---|
| exec | exec.dax | MK | pcM | pcM.dax | PR |
| mkt | mkt.dax | MK | pcD | pcD1..3.dax | PR |
| pc_oct | pc_oct.dax | MK | list1, list2 | list1/list2.dax | PP |
| drows | drows.dax | MK | tags | tags.dax | PP |
| srows | srows.dax | MK | l2 | l2.dax | PP |
| aff | aff.dax | MK | RM, FM | RM/FM.dax | PP |
| bonus | bonus.dax | MK | FD_daily | FD_daily.dax | PP |
| vipm_fd, vipm_nr | vipm_*.dax | MK | base | base.dax | PP |
| mg_m, mg_d | mg_*.dax | MK | T C P V VC VP | T..VP.dax | PR |
| RDoct, RD_daily | RD*.dax | MK | | | |

### 3.3 Make the run folder and build

```bash
python3 newrun.py r27c r28 ids_r28.json   # previous folder -> new folder; prints every id/date swap. Check them.
bash run.sh r28
```

`run.sh` runs these steps in order:
fxsync (this month's FX = Power BI's current rates) → prep (CSVs, customer bitmask, daily rows) → `ref_exec` → `ref_mkt` → `build_custs` → `mk` → `ref_prod` + pmdata insert → segment check → `build_seg` → `build_top2` → VIP state → `build_vip2s` / `build_vip3s` → `build_mg` / `mg_rd` → `final` → page check (`t60.js`).

If it stops with **"customers missing from the segment map"**:

1. Put the ids from `rNN/miss.txt` into `queries/_missmap_TEMPLATE.dax` in place of `{IDS}`, and run it on PP.
2. `python3 grab.py ...`, then `python3 prep.py mapadd <id>`.
3. Restart from that point with `FROM=seg bash run.sh rNN`.

If **ref_prod** prints a non-empty `miss` (e.g. `('P', 'KS88 Cockfighting')`, `('V', 'KS88')`) and `build_top2` fails with a `KeyError` on a product name, Power BI has a new product or vendor. Add it to `state/prod_extra.json` (`provs`: vendor names; `prods`: `[product, category]`, the category as named in pmdata `cats`). `prodadd.py` (run by `run.sh` just before `ref_prod`) appends them to pmdata; appending keeps every stored index valid. Then rerun the build from the start (`bash run.sh rNN`, or `STEP=cur bash prevmonth.sh rNN` on days 1-15). Added so far: KS88 / KS88 Cockfighting (13 Nov 2026), Winfinity / Winfinity L.Casino (3 Dec 2026).

`cloud/cloudpull.py` splits `list2` by customer id so each part stays under the REST API's 62,500-row limit (`DaxRowCountNotSupported`). If that error comes back, add another split point.

### 3.4 What good output looks like (stop and investigate if not)

- **mk:** `2026-10-xx old N new N row diffs 0` for every older day. Only the last one or two days may differ, because the partial day fills in. `master list 49x`. No `Traceback`.
- **ref_prod:** per-day `p a -> a` unchanged for older days. Only `D-1` and `D` move. `miss set()`.
- **build_seg:** every `m/d T C P V VC VP (x, x, 0, [])`. The **third number must be 0**: the segment cubes have to reconcile with the product cube.
- **vip2s:** `FDU cust rows X exec X | NRU Y Y` (equal pairs). `saba mismatch 0`.
- **build_mg:** `mismatches 0`.
- **mg_rd:** `missing 0` on `m` and `d`, `Depr mismatch 0`. Jun-Nov 2026 redepositors come from `rdfix/RD_<month>.csv` (re-pulled 21 Dec 2026 after Power BI renamed "Live Stream / Velotv Streaming" to "KOL/Livestream / VelosportsTV"; ids in `rdfix/ids.txt`). If Power BI renames a segment again, `m` shows missing > 0: re-pull those months with `queries/RDoct.dax` (dates changed) the same way.
- **t60.js:** `errors []` and a K2 line with real numbers.
- Output: `B2C-Marketing.html`, about 30 MB.

### 3.5 Publish

```bash
cp B2C-Marketing.html "/mnt/user-data/outputs/B2C Marketing & OP.html"     # then SendUserFile to the user
# dashboard -> main
git fetch origin main && git worktree add ../site origin/main && cp B2C-Marketing.html ../site/index.html
cd ../site && git add index.html && git commit -m "Refresh dashboard data to <D> <time>" && git push origin HEAD:main && cd ../pipe
# artifact (same URL every time)
python3 make_art.py B2C-Marketing.html     # -> art/index.html + art/d_*.js (each < 16 MB)
```

Republish the artifact with the Artifact tool:

- `url` = https://claude.ai/artifact/U2tWfjN39JkawcfuKumBDq
- `file_path` = `art/index.html`
- `files` = every `art/d_*.js`

A new conversation must `read` the artifact first. Optionally check the page with `tart2.js` after serving `art/` over http.

### 3.6 Save the state back (do not skip this)

The next run, wherever it happens, starts from this branch:

```bash
git add -A raw state r28 ids_r28.json *.json *.csv pmtop.b64 build_top.py queries
git commit -m "pipeline state after <D> <time> run" && git push origin HEAD:pipeline
```

`B2C-Marketing.html` itself is **not** committed to `pipeline`. It lives on `main` as `index.html`.

Commit identity used so far:

```
git -c user.name="datamkt88" -c user.email="nova88best@gmail.com" commit ...
```

### 3.8 Days 1-15: refresh last month too

From the 1st to the 15th of a month (until the `until` date in `state/prev_snapshot.json`), every run also re-pulls and rebuilds **last month**, so late adjustments in Power BI (voided bets, late deposits, re-settled tickets) reach the dashboard. After the 15th, last month stays as built by the last such run.

```bash
python3 cloud/cloudpull.py /home/claude/pipe <D> rNN        # current month, as usual
bash prevmonth.sh rNN                                       # instead of newrun.py + run.sh
```

`prevmonth.sh` (about 25 min on top of the normal run):

1. restores the page and state as they were right after last month's final build, before `rollover.py` (pipeline commit + main commit in `state/prev_snapshot.json`);
2. pulls last month again with D = its last day into folder `<final>_<rNN>` (e.g. `r31_r05a`), `newrun.py <final> <final>_<rNN>`, `run.sh`;
3. `rollover.py` (last month and the new month both get Power BI's current FX rates via `fxsync.py` in `run.sh`), `mkmonth.py <final>_<rNN> rNN`, `run.sh rNN`.

Checks: both builds must pass 3.4, with two differences for the last-month build: any day of last month may change a little (that is the point), and its `ref_exec` / `mk` lines compare against last month's final build. For the current-month build after rollover, `ref_exec` shows `<last month> cells 9 diffs 0`, `build_custs` shows `bits0-11 equal: True`, and `Acq flips` is non-zero (expected after a rollover).

If a build stops for missing segment-map customers: top up with the ids in that folder's `miss.txt` (3.3), then rerun `bash prevmonth.sh rNN` if it stopped in `<final>_<rNN>` (reuses the pull), or `STEP=cur bash prevmonth.sh rNN` if it stopped in `rNN`.

Commit both folders and both `ids_*.json` (3.6, add `r*_rNN ids_r*_rNN.json`).

### 3.7 If anything fails

If Power BI is unreachable, a sign-in is pending, or a validation line in 3.4 is wrong:

- **Publish nothing.** The live dashboard stays on the last good build.
- Tell the user in one short message what is needed (e.g. "please wake the laptop and accept the Power BI sign-in").
- `run.sh` makes `bak_before_rNN.html` before it starts, so `cp bak_before_rNN.html B2C-Marketing.html` undoes a half-finished build.

---

## 4. Query calibration (done 27 Oct 2026 16:25)

All 29 pulls in `queries.py` were run on 27 Oct 16:25 and compared with the 12:16 pulls:

- Headers and row structure are identical.
- Past months and days match apart from floating-point noise. MK/PR monthly September is identical.
- The PP lifetime values and the last days differ only because they are live.

Four column names were corrected during calibration:

- `Acquisition Report Consolidate New[Impressions]`
- `Acquisition Report Consolidate New[Clicks/Views]`
- master list `[SiteName]`
- master list `[Owner (Eg)]`

The full 16:25 build passed every check in 3.4. If a query errors after the model changes, run the matching `queries/_schema_*.dax` to list the real column names. Fix `queries.py` and commit it.

Notes:

- `base` (48 rows) needs a big pad (`REPT("x",2500)`) to be saved to a file. `queries.py` already does this.
- `pcD` chunks are 10 days, then 6-day pieces. A 12-day chunk timed out once.

## 5. Month rollover (first run of a new month)

Done for November on 2 Nov 2026 with two scripts. Do it **interactively**, not from the scheduled task (the scheduled prompt stops at a month change).

```bash
# 1. finish the old month: a normal run with D = last day of the month (e.g. r31 for 31 Oct)
python3 cloud/cloudpull.py /home/claude/pipe 2026-10-31 r31 23:59 23:59 && python3 newrun.py r30b r31 ids_r31.json && bash run.sh r31
#    validate (3.4) and publish it: this is the final month. Commit the pipeline state, then note both commits:
#    state/prev_snapshot.json = {"month": "<old YYYY-MM>", "folder": "r31", "pipeline": "<pipeline commit after r31>",
#                                "main": "<main commit with r31's index.html>", "until": "<new month>-15"}
#    (prevmonth.sh, section 3.8, restores this point on days 1-15)
# 2. roll the page and state over (FX for the new month from Fabric, cmonths/partial/reg, customer bits >>1,
#    product month lists, state/config + custs_base + pc_day_hist + pc_new_fixed + pc_month[old])
python3 rollover.py r31 2026-11
# 3. queries.py: set the default CUT to the 1st of the new month, then pull the new month
python3 cloud/cloudpull.py /home/claude/pipe 2026-11-02 r02a
# 4. first folder of the new month (asserts every edit), then build as usual
python3 mkmonth.py r31 r02a ids_r02a.json && bash run.sh r02a
```

- FX: Power BI revises a month's rate (RateType 2, dated the 1st) after the month starts. `run.sh` therefore runs `fxsync.py` first, which sets the month being built to Power BI's current rates, so that month's figures match Power BI. Older months are not touched. (October 2026 was synced on 4 Nov 2026; it had been showing THB 0.02986 instead of 0.02966 etc.)
- The Marketing model keeps a rolling window (on 1 Nov it dropped Sep 2025 monthly and Jul 2026 daily rows). `mg_keep.py` (run by run.sh) carries those older periods over from `state/mg_prev.json`.
- Checks specific to the rollover: `ref_exec` shows `<old month> cells N diffs 0`; `build_custs` shows `bits0-11 equal: True` and bit 12 = new-month actives; `ref_mkt` PA total = old month's actives; K2 line compares the old month with the one before.
- Later runs of the new month use `newrun.py` as normal.

---

## 6. Scheduled refresh

Scheduled task "Dashboard refresh 13:00 daily (cloud)" (once a day at 13:00 MYT; the 10:00 run was dropped on 22 Dec 2026). Run folders are r<DD>b (r<DD>b2 if that name is taken). Each run pulls via the **cloud route** (3.2), skips the build if Power BI has no new data, uses `prevmonth.sh` (3.8) on days 1-15 so last month is refreshed too, and republishes the artifact last. "Automatically approve" is on.

- Validated 29 Oct 2026 18:00: full cloud pull ~23 min (one query at a time), then the normal build (newrun + run.sh, segment-map top-up via cloud/pbiq.py on PP) passed every check with no page errors.
- The task is still tied to the linked laptop in the Claude app, so keep that laptop online with the Claude desktop app open; the Power BI sign-in on the laptop is no longer needed.
- If you move to another laptop, turn off the old scheduled task first so two runs don't both push, then recreate it from the new conversation with the same prompt.

---

## 7. Known facts and caveats

- **Retention Performance** is still on its 5 Oct snapshot. It is not part of the daily refresh.
- **Marketing pages** map site from the affiliate master list. The other pages use the customer's SiteName.
- **NG** (daily net GGR) = G1 − BO − RB − PRO − ADJ, where G1 = −WinLostAmount.
- **drows** uses a registration cutoff of `RegTime_utc8 >= 2025-01-01`. It was verified against the original report.
- Two monthly redepositor segment rows are missing, so Sep redepositors show 11,171 vs 11,179. Known and accepted.
- **GitHub Pages** on a private repo needs a paid plan. Until then, view the dashboard via the downloaded file or the artifact link.
- **Fabric capacity:** sending several queries at once (or a big refresh at the same time) can exceed the capacity; Power BI then delays every request ~20 s or rejects it for a while. `cloudpull.py` therefore runs one query at a time (`CLOUD_WORKERS=1`).
- **Reproducibility check:** this pack was smoke-tested by rebuilding the 27 Oct 12:16 dashboard from the 09:14 one. Every data block came out identical (only the tag order inside the VIP block differed; `run.sh` now sets `PYTHONHASHSEED=0`).
