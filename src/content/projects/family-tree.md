---
title: "Family Tree"
description: "Self-hosted collaborative genealogy app tracking family relationships."
date: 2026-10-02
category: "TypeScript, Genealogy"
group: "Web Apps"
link: "https://github.com/ChandanShakya/family-tree"
client: "Public"
commits: 19
live:
  - label: "Live site"
    url: "https://family.chandanshakya.com.np"
---

Self-hosted genealogy software for building a family tree together with relatives. You start a tree, add people, and the implied relationships are offered automatically — add a child to a father and his wife is suggested as the other parent. Relatives join with a family code, claim their own profile, and keep their branch up to date.

Dates work in both AD and Bikram Sambat, and there is a "How are we related?" view that names the relation and shows the path. It imports and exports GEDCOM, keeps a full change history with undo, and runs on a Raspberry Pi or small VPS with SQLite behind a Cloudflare Tunnel.
