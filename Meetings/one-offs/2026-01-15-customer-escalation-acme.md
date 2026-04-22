# Customer Escalation: Acme University

**Date:** January 15, 2026
**Attendees:** Jason Park (PM), Valeria Cruz (CS Lead), Steve Whitaker (Account Exec), Prof. Harper (Acme, customer)
**Context:** Acme University (enterprise customer, $85k ARR) escalated an issue with grading sync. Prof. Harper threatened to cancel if not resolved.

---

## Background

Acme has been a customer for 2 years. Prof. Harper runs the largest course on platform (800 students, Intro to Economics). Last week, grades failed to sync to their Canvas LMS for ~200 students.

This caused:
- Manual rework for TAs (4 hours)
- Student complaints to Prof. Harper
- Prof. Harper emailed CEO directly (not great)

Valeria looped me in Monday. Steve joined because of renewal risk.

---

## Meeting Notes

**Prof. Harper' concerns:**
- This is the second sync issue in 3 months
- His TAs don't trust the system anymore
- He's evaluating Gradescope as an alternative
- "I love the product but I can't keep dealing with this"

**Root cause (we explained):**
The sync failed due to a Canvas API timeout during peak usage. Our retry logic didn't handle this case well. Ethan identified the bug and we shipped a fix Tuesday.

**What we committed to:**
1. **Immediate:** Manual grade push for the 200 affected students (done before this meeting)
2. **Short-term:** Add monitoring alerts for sync failures (shipping this week)
3. **Medium-term:** Improve retry logic + add manual "re-sync" button for TAs (on roadmap for Feb)
4. **Communication:** Weekly status updates to Prof. Harper until he's confident

**Prof. Harper' response:**
Appreciated the quick fix and transparency. Said he'd give us until end of Q1 to prove reliability. Still concerned but not actively looking at competitors. "Just don't make me look bad to my students."

---

## Action Items

- [x] Manual grade push (Ethan - done)
- [ ] Sync failure alerts - shipping Jan 17 (Ryan)
- [ ] Manual re-sync button - add to Feb sprint (Alex)
- [ ] Weekly updates to Prof. Harper (Valeria, cc Jason)
- [ ] Post-mortem doc for internal review (Jason)
- [ ] Brief Brian on the situation (Jason - today)

---

## Follow-up Notes

**Jan 17:** Alerts shipped. Valeria sent first weekly update. Prof. Harper replied "thank you, appreciated."

**Jan 22:** No sync issues this week. Valeria's update was well-received. Steve says renewal risk is lower but we need a clean February.

---

## Learnings

1. Should have had sync failure alerts from the start - adding to tech debt list
2. Need better escalation path so issues don't go to CEO
3. Enterprise customers need faster response SLA - discuss with Brian
4. The manual re-sync button idea is good - should prioritize this for all enterprise customers
