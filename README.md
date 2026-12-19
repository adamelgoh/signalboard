# Signalboard

[Open the app](https://adamelgoh.github.io/signalboard/) · [Interactive case study](https://adamelgoh.github.io/projects/signalboard/) · [One-page PDF](https://adamelgoh.github.io/assets/signalboard-case.pdf) · [40-second demo](https://adamelgoh.github.io/assets/signalboard-demo.mp4)

**Which customer problems deserve the next 20 team-days?** Signalboard compares potential sales, renewals, gross margin and delivery effort. It checks every combination within a team's capacity, including doing nothing. Each customer counts once, even when more than one fix could help.

## Try the Fieldwork case

The fictional example has 54 account notes, eight possible fixes and 58 feasible plans. The model estimates $38,168 of first-year net value for accounting sync, quote approvals and invoice reminders. Building the most requested work that fits yields $12,800.

1. Select **Compare**, then **Runner-up**. The difference between invoice reminders and arrival texts is just $360.
2. Raise the assumed sales lift from 15 to 20 percentage points. Both plans now tie. At 21 points, texts lead by $72.
3. Reset the sliders and select **Compare customer evidence**. Test what happens if Elmridge Mechanical would renew anyway. Without the assumed benefit of reminders, texts lead by $3,000.
4. Export a validation list or open **Decision brief** for the saved plan.

## How it works

Each covered annual contract contributes its value times the assumed increase in purchase or renewal probability times gross margin. Subtract the effort multiplied by cost per day. All results are estimates from illustrative data. The model assumes a full year of benefits, no ongoing costs, and that any one linked fix can address the customer's problem.

The app is a self-contained HTML file with embedded JavaScript, CSS, DM Sans and Lucide icons. Open index.html locally or use GitHub Pages. No external data services or sign-in are required. Workspaces are saved locally when browser storage is available. Use JSON for backups. The CSV example and import guide are under Evidence.

An independent portfolio project by [Adam Elgohary](https://adamelgoh.github.io/) developed with OpenAI Codex. Font and icon license notices are embedded in the HTML.
