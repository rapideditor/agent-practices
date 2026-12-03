# Measuring

**Measure a replacement against the old code in one build, behind a temporary switch.** Between two builds the page is reloaded and its data fetched again, so the data under the measurement can change along with the code. A switch on the code under test (not saved, set from the console or the measuring script) runs both on the same data, minutes apart. Measure each piece of the new code added to the ones before, and remove the switch once the new code matches the old. (verified: Rapid, 2026-12)
