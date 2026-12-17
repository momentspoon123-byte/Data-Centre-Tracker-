# ASEAN Data Centre Tracker

A GitHub Pages site powered by the `Projects` sheet / `tblProjects` Excel table.

## Files
- `index.html`: interactive map, filters and project register.
- `data.json`: initial snapshot of the uploaded workbook.
- `.github/workflows/update-data.yml`: accepts a GitHub `repository_dispatch` event with `event_type: update-data` and `client_payload: {"projects": [...]}`.

## Publish
Create a public GitHub repository, upload these files preserving folder paths, then enable Settings > Pages > Deploy from a branch > main > /(root). Open the published URL once Pages finishes deploying.

## Power Automate
Create a scheduled cloud flow: Recurrence (hourly) > Excel Online (Business) List rows present in a table (SharePoint workbook, `tblProjects`, enable pagination if needed) > Data Operations Select (map each of the 18 field names to corresponding Excel values) > GitHub Create a repository dispatch event. Set Event Name to `update-data`. Set Event Payload to an object with a `projects` key whose value is the Select output array (not a stringified array). If the GitHub connector expects payload text, use `json(concat('{"projects":', string(body('Select')), '}'))` as an expression, adjusting the action name if different. Confirm the received payload is a JSON object.

**Important:** If the GitHub connector's payload field accepts an expression/object directly, prefer `json(concat('{"projects":', string(body('Select')), '}'))`. Do not use `string(body('Select'))` alone. Avoid exposing any GitHub token in source files.

## Test
Run the flow manually, inspect the Actions tab for success, verify `data.json` has changed, and refresh the Pages site.

## Data interpretation
The summed IT MW figure mixes operational and proposed capacities. Area-precision map markers are approximate. Empty fields remain empty.
