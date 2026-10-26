# GK Traits Mod Effects Reference

Quick reference for all gameplay effects in the GK Traits mod. Keep this up to date when traits change.

## Trait Access Gates

Almost every gk trait is gated two ways at once, and a species needs only one of them to pass. The exception is the cybernetic suite, which uses the vanilla ascension gate instead; see **Cybernetic Traits** below.

The **portrait leg** is the primary gate: a `portrait_override` list pulled in by inline script, so the trait is offered to anything wearing one of those portraits. The **override leg** is `species_class_override`, a second route for species that qualify by what they have become rather than by what they look like.

| Suite | Portrait leg | Override leg | Override file |
|---|---|---|---|
| Mechanist (CYBER) | `gk_portraits_cyber` — cybernetic, synthetic and machine portraits | has `trait_cybernetic`, so ascended cyborgs qualify whatever their portrait | `gk_class_override_cyber` |
| Biogenesis | `gk_portraits_biogen` | empire has the Engineered Evolution ascension perk | `gk_class_override_biogen` |
| Phenotype | per-phenotype lists | empire has the Unnatural Selection tradition (vanilla `can_add_or_remove_phenotype_traits`) | `gk_class_override` |
| Common | `gk_portraits_common` | none | none |

A trait's `species_class` is a **direct grant**, not a restriction the other two legs widen (vanilla `common/traits/000_documentation_species_traits.txt:52-64`). A reptilian can take Dragon Scales on phenotype alone, without Engineered Evolution. The portrait and override legs extend reach beyond the phenotype; they never gate it.

Three further points, all easy to get wrong:

The Mechanist override reads on the **species** (`has_trait`), so only species you actually cyberised qualify. The Biogenesis and Phenotype overrides read on the **country** (through `from`), so once the empire qualifies, every species in it does. That asymmetry is deliberate, not an oversight.

Engineered Evolution is the single perk behind all four genetics trees (base without Biogenesis, then cloning, purity and mutation with it), so gating on the perk covers every genetic ascension path. Gating on a tradition would reach only one of them, which is why the Biogenesis leg does not share the phenotype override.

DLC checks are not needed on these traits, because the portrait is the gate. A DLC portrait in an override list is simply unavailable to a player without that DLC, so the trait is unreachable through it.

Vanilla's random-trait mechanics, Evolutionary Predators above all, select on a trait's `tags` rather than on any list of trait ids, so nothing can omit us by oversight. The consequence is that `tags` must name every phenotype the trait is available to, or that phenotype's DNA pool will skip it. The `cybernetic` and `drawbacks` tags are exclusions in those pools, which is why no Mechanist trait can be rolled by Evolutionary Predators.

Portrait cross-listing re-keys which DNA an empire banks: a species picked through our `inf1`-as-arthropoid set registers arthropoid DNA, not infernal, because vanilla keys that on `is_species_class` and never on portrait. Consistent, and not a bug.

When the sheet changes a per-category portrait list, regenerate with `python3 tools/build_gate_lists.py`.

## Cybernetic Traits

`common/traits/gk_traits_cybernetic.txt` is a different animal from everything above, and the distinction is easy to lose.

The Mechanist suite in `gk_traits_cyberbio_positive.txt` is **portrait**-gated: it reaches cybernetic, synthetic and machine portraits, and a species that merely looks the part qualifies. It is named Mechanist precisely because those portraits are not mechanical yet.

The cybernetic suite is **ascension**-gated. Its traits carry `category = cyborg` and sit behind vanilla's own `can_add_cybernetic_traits` / `can_remove_cybernetic_traits` (`common/scripted_triggers/05_scripted_triggers_traits.txt:237`), which already require `trait_cybernetic` plus the Integrated Anatomy tradition. Nothing else is needed, and the gk overlay inline scripts must **not** be attached: `gk_portraits_cyber` or `gk_class_override_cyber` on one of these would hand it to species that never cyberised.

One file holds the whole suite; it is not split by polarity the way the portrait-gated files are.

These traits are not DLC content. Only 19 of the 42 traits in vanilla `10_species_traits_cyborg.txt` carry `host_has_dlc = "The Machine Age"`; the other 23 are base game, and so are ours. No `host_has_dlc` line belongs on them.

### Nerve stapling, and the `can_think` chain

`trait_gk_cyborg_nerve_stapled` ("Neural Staples") is a 1:1 port of vanilla `trait_nerve_stapled`, which is otherwise unreachable on the cybernetic path because vanilla gates it behind `can_do_advanced_gene_modding`.

The important part is not in the trait block at all. Nerve stapling's real effect comes from one vanilla scripted trigger, which we overwrite in `common/scripted_triggers/zz_gk_traits_00_scripted_triggers_OW.txt`:

```
can_think = {
    NOR = {
        has_trait = trait_nerve_stapled
        has_trait = trait_zombie
        has_trait = trait_robot_suppressed
        has_trait = trait_gk_cyborg_nerve_stapled
    }
}
```

Adding an id to that `NOR` is what buys all of the following, through roughly 93 vanilla call sites:

| Effect | Where it is enforced |
|---|---|
| Generates no leaders | `00_scripted_triggers.txt:722` (`can_be_leader`) |
| Barred from ruler jobs | `game_rules/00_rules.txt:2836` (`can_fill_ruler_job`) |
| Barred from specialist jobs | `game_rules/00_rules.txt:2829` (`can_fill_specialist_job`) |
| Ruler / military / specialist job eligibility | `01_scripted_triggers_jobs.txt:26`, `:63`, `:286` |
| **Has no happiness at all** | `game_rules/00_rules.txt:1077` (`species_has_happiness`) |

The happiness line is the one that surprises people. `species_has_happiness` lists `can_think = no` inside its `NOR`, next to hive-mind and machine-unit, so the species stops having happiness as a direct consequence of the `can_think` edit. There is no second overwrite and no modifier doing it, and none of it auto-localises either, which is why `TRAIT_GK_CYBORG_NERVE_STAPLED_EFFECT` is hand-written.

Three deviations from a literal copy of the vanilla trait, each forced rather than chosen:

- The `cost` block's `advanced_traits_have_reduced_cost` modifier is dropped. That trigger is `has_tradition = tr_purity_exemplary_genetics`, a genetics tradition that could never fire on a cyborg trait. Flat `cost = 4`.
- `advanced_trait = yes` is dropped. Every occurrence in the vanilla cyborg file is `= no`.
- `tags` swaps `genetic_ascension` for `cybernetic`.

`opposites` carries vanilla's list plus `trait_nerve_stapled` itself (no double-stapling) and four cyborg traits — `trait_cyborg_learning_algorithms` and the three `trait_cyborg_bionic_*` — which are the cybernetic-path equivalents of the `trait_intelligent` and `trait_natural_*` entries vanilla already excludes.

Note for future work: gk_raiding also partially overwrites `00_scripted_triggers.txt`, in `zz_gk_00_scripted_triggers_OW.txt`. The two files redefine disjoint triggers, so they coexist. If a second gk mod ever needs `can_think`, use the per-mod delegation pattern that file already demonstrates for `prefers_commander_governors` rather than redefining it twice.

## Trait Category Tooltips

The "belongs to the following categories" line on a trait comes from its `localized_tags`. The trait list *inside* each of those category popups is a separate hand-written enumeration in localisation, which the engine never derives from the tags. Both halves have to be maintained or a trait appears in one direction only.

Our half lives in `localisation/replace/english/gk_phenotype_concepts_l_english.yml`: the twelve vanilla phenotype lists rebuilt with gk traits appended, plus a psionic list, plus the two suite concepts `concept_gk_mechanist_traits` and `concept_gk_biogenesis_traits`. Each suite concept opens with its access rules and then lists its traits. The `replace` directory is used so the override wins regardless of load order.

Traits carrying a `portrait_override` also need a `<trait>_portrait_override_tt` key, or the game logs an error and drops the explanation line from the tooltip. This applies to the vanilla traits widened below, not just to gk traits.

## Vanilla Trait Widening

For each cross-classified portrait in the sheet, the mod widens vanilla phenotype-gated traits so the portrait can take them. Implemented via whole-file overwrites in `common/traits/`:

| File | Traits widened |
|---|---|
| `04_species_traits.txt` | 9 (LITHOID / PLANT / FUN base traits + cross-tagged additions) |
| `09_ascension_traits.txt` | 1 |
| `15_biogenesis_species_traits.txt` | 16 (biogenesis suite including `trait_shelled` etc.) |
| `16_infernals_traits.txt` | 4 (INF traits) |
| `17_shroud_species_traits.txt` | 4 (psionic traits; adds `nec5` to the psionic portrait pool) |

Each trait's `portrait_override` is the UNION of the vanilla list and the new sheet-derived additions. Vanilla single-portrait exceptions (e.g., `rep14` and `pro2` on `trait_shelled`) are preserved. All vanilla `host_has_dlc` / `has_X` triggers are preserved.

To regenerate after sheet edits:

```
# Re-copy the vanilla file, then patch:
cp ~/.local/share/Steam/steamapps/common/Stellaris/common/traits/<file>.txt common/traits/<file>.txt
python3 tools/build_gate_lists.py --patch-vanilla common/traits/<file>.txt
```

The script refuses to write if any DLC-trigger line would be removed.

## Portrait Cross-Listing

For every "Also moving into X" note in the sheet, the mod surfaces the portrait inside the target phenotype's empire-designer dropdown via new portrait_sets in `common/portrait_sets/01_gk_crosslist_sets.txt` and category extensions in `common/portrait_categories/zz_gk_categories.txt`.

| Set | Portraits | Target | DLC gate |
|---|---|---|---|
| `gk_inf_as_art` | inf1 | ART | has_infernals |
| `gk_fun_hum_rep_as_inf` | fun13, humanoid_hp_01, rep17 | INF | has_infernals |
| `gk_tox_as_inf` | tox9 | INF | has_toxoids + has_infernals |
| `gk_inf_as_lithoid` | inf6 | LITHOID | has_infernals + has_lithoids |
| `gk_lithoid_as_plant` | lith6, lith8 | PLANT | has_lithoids + Plantoids DLC |
| `gk_inf_as_rep` | inf2, inf3, inf7 | REP | has_infernals |
| `gk_inf_as_tox` | inf10 | TOX | has_infernals + has_toxoids |

Each set's `conditional_portraits` block gates `randomizable` and `playable` on the listed DLC triggers, so cross-listings stay invisible without the required DLC. Cross-listing an Infernal portrait into another phenotype never grants Infernal gameplay without the DLC.

The `zz_gk_categories.txt` file adds these sets to the existing `infernals`, `plantoids`, `reptilians`, `arthropoids`, `toxoids`, `lithoids` UI categories. The `zz_` prefix forces it to load after vanilla and any other mods. Each duplicate block lists ONLY the new gk sets - Stellaris merges the inner `sets` list across files, so vanilla entries are preserved automatically. Re-declaring them would cause duplicates in the empire designer dropdown.

To regenerate after sheet edits:

```
python3 tools/build_gate_lists.py --emit-crosslist-sets
```

This rewrites `01_gk_crosslist_sets.txt`. The category file is hand-maintained.
