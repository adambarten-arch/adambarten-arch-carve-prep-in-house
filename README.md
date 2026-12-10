# Carve Prep: In House

Single-file Claude artifact (`index.html`, no server). Reads the DBX account export in the browser, filters to one carve segment, marks hard locks, looks up account details through the DBX Data Explorer connector, and exports a 29-column CSV (CRLF) for the in-house book-optimization tool. No Fullcast, no soft-lock logic, no placement.

Published artifact: https://claude.ai/artifact/Ro9P8Z3W6aLUA7G6Qtov46 (slug `c8ccb4e2-377d-470d-99ee-0abf11b478a7`, shared with specific users).
`index.html` here matches published version `1796861893-7683`.
Sibling app (separate): Carve Prep: Fullcast, in `fy28-account-carve-tool-claude` (`browser_port/app`).

## Segments
COR US (Core, US); ENT CA / ENT MX (Enterprise 1|Enterprise 2); MM CA / MM MX / MM US (Mid-Market); SEL US (Select, US).
Scope = Carving Account Book Segment (Account Id) in the segment values AND billing_country match.

## Rules
- Hard lock = any non-blank `Account Book: Soft Lock (Account Ext)` (blank, whitespace, "null" = blank). `Book_Soft_Lock` = that value raw.
- currentNode always blank; Books_Name = Book: Name; Disruption? always 0; Parent Id always blank.
- namedType = "Named Account" when Book_Soft_Lock is non-blank.
- BEAR columns rounded to 2 decimals; ASA_Customer_Status = 1 if active_acv_usd > 0.
- proposedChange=added, proposed_add=1, proposed_delete=0, modified=export time, Derived Metrics >>> = "-".
- Last two columns: `# of Vehicles (Source of Truth)` and its Family Aggregate (sum over the whole family, on the ultimate parent's row; children 0). Batch filter is applied outside the family sum.

## Verified counts (DBX_7DEC.csv; accounts / hard locks)
COR US 6,633/1,678; ENT CA 1,024/160; ENT MX 1,400/386; MM CA 4,200/447; MM MX 5,978/953; MM US 27,575/2,237; SEL US 4,532/1,509.
MM MX also verified live in the browser with the DBX connector lookup (5,978 of 5,978 found).

## Publishing
Capabilities must be declared before publishing code that uses them: downloads; assets {upload: interact}; db rules runs read view / write interact; user {scopes:[profile]}; mcp [{server "DBX - Data Explorer", tools execute_sql_read_only, poll_sql_result}].
Publish with publish_files (slug, current base_version, shared_live "users").

## Notes
- Saved runs keep their CSV in the artifact backend; anyone the artifact is shared with can read them.
- Test input: DBX_7DEC.csv (header on row 2).
