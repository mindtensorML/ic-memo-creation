# IC Memo Production Pipeline

Live map at https://mindtensorml.github.io/ic-memo-creation/

This map breaks the work behind an infrastructure investment committee memo into 231 tasks. Intake feeds four parallel workstreams (legal and regulatory, financial, technical and ESG, and commercial), and these meet at integration.

- Each task is tagged. 85 a model can do alone (extract, analyze, draft), 82 are checks a model drafts and a person reviews, 14 stay with people, 27 are decision points and 23 are skip paths.
- Almost every model action is matched by a check.
- 7 sync points pass results between workstreams, for example concession terms from legal to financial and the CAPEX plan from technical to financial.
- The decision points are answered from the deal profile set at intake, and the skip paths record why a track was dropped. A typical deal runs about 155 to 195 tasks.

The tags are design estimates of what a model can do, not measured automation rates.

Built by Caesar Rana, CFA, at SpaceXAI and shared with permission. The map describes a general method and contains no client data. See all the maps at https://mindtensorml.github.io/
