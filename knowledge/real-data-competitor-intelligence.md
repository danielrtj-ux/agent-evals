# Competitor intelligence with real data only

Rules that keep a price-intelligence dashboard honest:

- A price counts only when verified on the competitor's official site or social
  channel **for that city**. The city is the one printed in the post/creative,
  or the store/region the source actually serves.
- No confirmed city means unconfirmed: keep it out of the per-city index and
  declare the gap. Never assume from headquarters.
- Aggregators are leads, not confirmation.
- Capture shortly after competitors post, while same-day price adjustment is
  still possible. Learn posting windows from real history and recalibrate
  weekly; report a new pulse instead of silently routinizing it.
- Structured-price technique: query the public endpoint a site itself uses —
  no login, no session, no disguise, ordinary request volume. A block (e.g.
  HTTP 403) means stop on that target. Verify the structured price against the
  public page and confirm the source serves the city before it enters any
  index; a price from another region is presumed data.
- Dashboard honesty: zero ≠ no record ≠ unavailable. Every empty state says
  which emptiness it is. Never claim a public link updated without proof on
  the public link itself.
