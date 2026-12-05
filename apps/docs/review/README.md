# Warden review preview

This is the standalone entry for the same typed workspace and identity study
shown in Storybook under **Studies / Warden**. All work is synthetic; no API or
vault writes occur. Waymark was selected on October 25; the other identity
figures are retained as unselected historical studies. The Warden name was
retired on December 5, 2026, and brand 0.4.0 removes Waymark; the preview reads
all three figures from the historical identity study.

**Review status:** the revised build follows the
[Epic/Issue brief](../../../docs/warden-design-brief.md). The operator accepted
Epic as the project outcome, with Story, Task, Bug and Spike child issues.
Ordinary issue capture and refinement develop requirements through work,
without an idea-intake wizard. Epics, All issues and Needs
attention provide working destinations. The real UI/MCP MVP gate passed in
[Warden #80](https://github.com/pixeloven/warden/pull/80) (private). Brand 0.3.0 is published,
and [Warden #81](https://github.com/pixeloven/warden/pull/81) (private) adopts Waymark,
shared native controls and the eight themes. This local study remains a
synthetic design reference; it does not establish customer deployment or
migration.

From the repository root:

```sh
pnpm install --frozen-lockfile
pnpm --filter @pixeloven/tokens --filter @pixeloven/brand --filter @pixeloven/ui build
pnpm --filter @pixeloven/docs typecheck
pnpm --filter @pixeloven/docs build:review
node apps/docs/review/server.mjs
```

Open `http://localhost:4179/warden/`. The server binds to loopback by default;
set `PIXELOVEN_REVIEW_HOST` to a trusted interface when
sharing a preview. Network/firewall reachability must be verified separately.
Do not start a duplicate listener on an occupied port.

For the selected mark and its historical alternatives, open
`http://localhost:4179/warden/?review=identity`. Add `&concept=threshold` or
`&concept=branch` to start with that alternative; Waymark is the selected default.
Compare header, browser-tab and app-icon placements, then expand the minimum-size
family comparison. Selecting a preview is not identity approval.

The generated `dist/warden-review.html` contains its scripts, styles, artwork
and licensed fonts, and can also open directly as a local file. Generated
artifacts and screenshots stay outside Git. The editable `index.html` is a
Vite entry, not the portable file to distribute.

The versioned workspace, drafts and decision reasons belong to this browser
tab's session storage. Reloads retain them; Reset demo clears the sample work.
If storage is blocked, the prototype keeps it in memory and reports the
limitation. Appearance preferences are separate and do not submit a product
preference or identity approval. URL fragments describe navigation; they do not
carry locally created records to another browser.

Choose **New issue** to create an Epic, Story, Task, Bug or Spike. **New Epic**
opens the same composer with Epic selected. Switch between Epic and a work type
and back; title, context and the optional fields should survive closing and
reloading. Epic creation is always top-level, even when started inside another
Epic. A title alone is sufficient for every type.

Select **Spike** and capture a question such as
**Explore focused note reading**. A title is enough to save. Add context,
investigation Plan and completion conditions when useful, then record findings
in Result and comments. Refine existing work or create a linked follow-up;
retain the original investigation. Create an Epic directly when a shared outcome
is useful and refine its finish line later. Creation starts records in Todo;
it does not approve a plan or start execution. Close/reload before saving to
check draft recovery. Standalone work requires no Epic or investigation step.

Open **Improve note reading**: create a child issue, refine its intent, Plan,
Result and criteria, change its planning order, and transfer it to **Release
preparation**. Use the Epic's Decisions/Blocked filters and Next in your plan row. Drag by
the handle and inspect the source, destination and insertion marker before
releasing; click the handle or use the keyboard for explicit placement. Cancel
and verify nothing moved. Inspect a plan from Needs attention and compare
Approve, Request changes and direct Move. In Activity, compare
Comments (including decision reasons) with Decisions. Add a comment from either
filter and check that it appears in Comments. Close
and reopen with an unfinished comment or decision reason to check draft recovery.
Complete and retrieve an issue; try accepting an Epic with unfinished children.
After finishing or transferring the children, explicitly accept the outcome
against its finish line. Child completion alone never accepts the Epic.
Use **Library maintenance** for the 50-issue case and **Reading foundation** for
a completed Epic. Compare Board/List, expanded reading, phone return and
enlarged text. Demo scenarios exercise incomplete reads and refusal without
changing any real records. The on-page review guide describes the study's
behavior and limits; the [Warden handoff](https://github.com/pixeloven/warden/blob/fa4e3369081cc90490e31805547658f0b928925b/docs/mvp-handoff.md) (private)
records delivered product contracts and remaining cutover work. Identity
comparisons preserve the selection history.
