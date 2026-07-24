# Backlog

Geordende werkvoorraad voor EnergyCompass. Bovenaan = eerst.

## 1 · Verwijder tegenstrijdig geheugenbestand `feedback_commit_per_feature.md`

- **Wat:** `.claude/memory/feedback_commit_per_feature.md` draagt de agent op
  direct naar master te committen ("commit direct naar master, geen PR's of
  feature branches"). Dat spreekt de harness-flow van dit project (werken via
  `claude/`-branches met PR's naar `dev`) recht tegen.
- **Waarom:** een opgeslagen "learning" die de standaardgrens ondergraaft is
  gevaarlijker dan geen learning — elke toekomstige sessie leest hem als
  instructie. Vondst uit de boundaries-inventarisatie van 24 juli 2026
  (workshop-voorbereiding Embedded Boundaries).
- **Hoe:** verwijder het bestand en de bijbehorende regel uit
  `.claude/memory/MEMORY.md`. Controleer meteen `feedback_testing.md` op
  dezelfde soort veroudering; hevel wat nog waar en projectbreed is over naar
  een skill of CLAUDE.md in plaats van persoonlijk geheugen.
