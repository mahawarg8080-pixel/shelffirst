# ShelfFirst

ShelfFirst helps kirana owners choose which batch to sell first. The register ranks in-date stock by expiry, tracks units sold, highlights units due within seven days and lets the owner remove past-date stock.

## Try the demo

Open the live project at https://shelffirst-rackitup26.memorabletangerine3.chatgpt.site or serve this directory locally with `python -m http.server 8000` and open http://localhost:8000.

1. In the sample register, Masala chai batch MC-04 has eight units due in two days.
2. Select **Record sale**, enter **5**, and save. Three units remain in MC-04.
3. Refresh to verify persistence. Add a batch expiring tomorrow to see the priority update.
4. Choose **Start an empty register** to begin tracking your own stock.

## Implementation

The app uses HTML, CSS, vanilla JavaScript and localStorage. Inventory is specific to this browser and device. Clearing browser data deletes it. No server, account or API key is needed. Sample expiry dates are relative to the first visit.

Built for the Local Business & Commerce theme at Rack It Up 2026 with AI coding assistance.
