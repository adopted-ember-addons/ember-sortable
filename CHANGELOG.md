# Changelog






## Release (2026-11-17)

* ember-sortable 5.5.2 (patch)

#### :bug: Bug Fix
* `ember-sortable`
  * [#698](https://github.com/adopted-ember-addons/ember-sortable/pull/698) Read sortable-item size from layout pixels, not the transformed rect ([@gitKrystan](https://github.com/gitKrystan))

#### Committers: 1
- Krystan HuffMenne ([@gitKrystan](https://github.com/gitKrystan))

## Release (2026-11-16)

* ember-sortable 5.5.1 (patch)

#### :bug: Bug Fix
* `ember-sortable`
  * [#695](https://github.com/adopted-ember-addons/ember-sortable/pull/695) Fix drag test helper scale when the element has no transform ([@gitKrystan](https://github.com/gitKrystan))

#### Committers: 1
- Krystan HuffMenne ([@gitKrystan](https://github.com/gitKrystan))

## Release (2026-11-09)

* ember-sortable 5.5.0 (minor)

#### :rocket: Enhancement
* `ember-sortable`
  * [#691](https://github.com/adopted-ember-addons/ember-sortable/pull/691) Assign the item state directly instead of with set() ([@johanrd](https://github.com/johanrd))
  * [#690](https://github.com/adopted-ember-addons/ember-sortable/pull/690) Declare the modifiers' actions as arrow functions ([@johanrd](https://github.com/johanrd))

#### :bug: Bug Fix
* `ember-sortable`
  * [#693](https://github.com/adopted-ember-addons/ember-sortable/pull/693) Only drag on auto scroll when the container scrolled ([@johanrd](https://github.com/johanrd))
  * [#688](https://github.com/adopted-ember-addons/ember-sortable/pull/688) Recompute firstItemPosition, and drop the last @computed ([@johanrd](https://github.com/johanrd))

#### :memo: Documentation
* [#689](https://github.com/adopted-ember-addons/ember-sortable/pull/689) Use a plain array in the autoscroll demo ([@johanrd](https://github.com/johanrd))

#### Committers: 1
- Johan Røed ([@johanrd](https://github.com/johanrd))

## Release (2026-10-10)

* ember-sortable 5.4.1 (patch)

#### :bug: Bug Fix
* `ember-sortable`
  * [#684](https://github.com/adopted-ember-addons/ember-sortable/pull/684) fix: don't hold up settled() when resetting the a11y announcer ([@BoussonKarel](https://github.com/BoussonKarel))

#### :house: Internal
* [#685](https://github.com/adopted-ember-addons/ember-sortable/pull/685) Fix the Ember 7 try scenarios in CI ([@NullVoxPopuli-ai-agent](https://github.com/NullVoxPopuli-ai-agent))

#### Committers: 2
- @NullVoxPopuli's reduced-access machine account for AI usage ([@NullVoxPopuli-ai-agent](https://github.com/NullVoxPopuli-ai-agent))
- [@BoussonKarel](https://github.com/BoussonKarel)

## Release (2026-08-28)

* ember-sortable 5.4.0 (minor)

#### :rocket: Enhancement
* `ember-sortable`
  * [#679](https://github.com/adopted-ember-addons/ember-sortable/pull/679) feat: support flex/grid gap between sortable items ([@BoussonKarel](https://github.com/BoussonKarel))

#### :bug: Bug Fix
* `ember-sortable`
  * [#677](https://github.com/adopted-ember-addons/ember-sortable/pull/677) fix: don't abort drop when a drop animation is cancelled (#641) ([@samridhivig](https://github.com/samridhivig))
  * [#681](https://github.com/adopted-ember-addons/ember-sortable/pull/681) fix: round position only at assignment to avoid subpixel item jitter ([@BoussonKarel](https://github.com/BoussonKarel))
  * [#678](https://github.com/adopted-ember-addons/ember-sortable/pull/678) fix: use subpixel rect widths in grid-direction position math ([@BoussonKarel](https://github.com/BoussonKarel))

#### Committers: 2
- Samridhi Vig ([@samridhivig](https://github.com/samridhivig))
- [@BoussonKarel](https://github.com/BoussonKarel)

## Release (2026-06-09)

* ember-sortable 5.3.4 (patch)

#### :bug: Bug Fix
* `ember-sortable`
  * [#672](https://github.com/adopted-ember-addons/ember-sortable/pull/672) Remove @embroider/macros ([@NullVoxPopuli](https://github.com/NullVoxPopuli))
  * [#655](https://github.com/adopted-ember-addons/ember-sortable/pull/655) Drag start: be defensive around sortableGroup.prepare() ([@tniezurawski](https://github.com/tniezurawski))

#### :house: Internal
* [#673](https://github.com/adopted-ember-addons/ember-sortable/pull/673) update release-plan ([@NullVoxPopuli](https://github.com/NullVoxPopuli))

#### Committers: 2
- Tomek Nieżurawski ([@tniezurawski](https://github.com/tniezurawski))
- [@NullVoxPopuli](https://github.com/NullVoxPopuli)

## Release (2025-08-13)

* ember-sortable 5.3.3 (patch)

#### :bug: Bug Fix
* `ember-sortable`
  * [#638](https://github.com/adopted-ember-addons/ember-sortable/pull/638) Remove virtual dependencies from dependencies list ([@NullVoxPopuli](https://github.com/NullVoxPopuli))
  * [#636](https://github.com/adopted-ember-addons/ember-sortable/pull/636) Use native `Promise` instead from `rsvp` ([@mkszepp](https://github.com/mkszepp))

#### Committers: 2
- Markus Sanin ([@mkszepp](https://github.com/mkszepp))
- [@NullVoxPopuli](https://github.com/NullVoxPopuli)

## Release (2025-08-05)

* ember-sortable 5.3.2 (patch)

#### :bug: Bug Fix
* `ember-sortable`
  * [#634](https://github.com/adopted-ember-addons/ember-sortable/pull/634) Remove unnecessary condition check for `this.isAnimated` ([@mkszepp](https://github.com/mkszepp))
  * [#633](https://github.com/adopted-ember-addons/ember-sortable/pull/633) `transitionend` will not fired, when transition has a short duration ([@mkszepp](https://github.com/mkszepp))

#### :house: Internal
* [#635](https://github.com/adopted-ember-addons/ember-sortable/pull/635) Update release-plan ([@NullVoxPopuli](https://github.com/NullVoxPopuli))

#### Committers: 2
- Markus Sanin ([@mkszepp](https://github.com/mkszepp))
- [@NullVoxPopuli](https://github.com/NullVoxPopuli)

## Release (2025-05-10)

ember-sortable 5.3.1 (patch)

#### :bug: Bug Fix
* `ember-sortable`
  * [#620](https://github.com/adopted-ember-addons/ember-sortable/pull/620) Remove unneeded peer dependency on ember-source ([@mkszepp](https://github.com/mkszepp))

#### Committers: 1
- Markus Sanin ([@mkszepp](https://github.com/mkszepp))

## Release (2025-03-31)

ember-sortable 5.3.0 (minor)

#### :rocket: Enhancement
* `ember-sortable`
  * [#616](https://github.com/adopted-ember-addons/ember-sortable/pull/616) Cleanup `@ember/service` deprecation ([@mkszepp](https://github.com/mkszepp))

#### Committers: 1
- Markus Sanin ([@mkszepp](https://github.com/mkszepp))

## Release (2025-01-13)

ember-sortable 5.2.3 (patch)

#### :bug: Bug Fix
* `ember-sortable`
  * [#606](https://github.com/adopted-ember-addons/ember-sortable/pull/606) bug: Support when border-spacing returns a single value ([@cyril-sf](https://github.com/cyril-sf))

#### Committers: 1
- Cyril Fluck ([@cyril-sf](https://github.com/cyril-sf))

## Release (2024-10-03)

ember-sortable 5.2.2 (patch)

#### :bug: Bug Fix
* `ember-sortable`
  * [#591](https://github.com/adopted-ember-addons/ember-sortable/pull/591) Fix direction x (calculation incorrect) ([@mkszepp](https://github.com/mkszepp))
  * [#587](https://github.com/adopted-ember-addons/ember-sortable/pull/587) fix types for reorder and drag test helpers ([@BoussonKarel](https://github.com/BoussonKarel))

#### Committers: 2
- Markus Sanin ([@mkszepp](https://github.com/mkszepp))
- [@BoussonKarel](https://github.com/BoussonKarel)

## Release (2024-09-25)

ember-sortable 5.2.1 (patch)

#### :bug: Bug Fix
* `ember-sortable`
  * [#585](https://github.com/adopted-ember-addons/ember-sortable/pull/585) Add missing declaration export for modifier, services & test-support ([@mkszepp](https://github.com/mkszepp))

#### Committers: 1
- Markus Sanin ([@mkszepp](https://github.com/mkszepp))

## Release (2024-09-21)

ember-sortable 5.2.0 (minor)

#### :rocket: Enhancement
* `ember-sortable`, `test-app`
  * [#581](https://github.com/adopted-ember-addons/ember-sortable/pull/581) Convert addon to TypeScript & add glint ([@mkszepp](https://github.com/mkszepp))

#### :house: Internal
* `ember-sortable`, `docs`, `test-app`
  * [#582](https://github.com/adopted-ember-addons/ember-sortable/pull/582) Update dependencies & bring back green CI ([@mkszepp](https://github.com/mkszepp))

#### Committers: 1
- Markus Sanin ([@mkszepp](https://github.com/mkszepp))

## Release (2024-08-03)

ember-sortable 5.1.2 (patch)

#### :bug: Bug Fix
* `ember-sortable`, `test-app`
  * [#575](https://github.com/adopted-ember-addons/ember-sortable/pull/575) Fix error `TypeError: items[0] is undefined` in `sortable-item` modifier ([@mkszepp](https://github.com/mkszepp))

#### :memo: Documentation
* [#572](https://github.com/adopted-ember-addons/ember-sortable/pull/572) Add info about `grid` direction into readme and minimal fixes ([@mkszepp](https://github.com/mkszepp))

#### :house: Internal
* `ember-sortable`
  * [#571](https://github.com/adopted-ember-addons/ember-sortable/pull/571) fix demo links and turn of github pages deploy ([@mansona](https://github.com/mansona))

#### Committers: 2
- Chris Manson ([@mansona](https://github.com/mansona))
- Markus Sanin ([@mkszepp](https://github.com/mkszepp))

## Release (2024-07-12)

ember-sortable 5.1.1 (patch)

#### :bug: Bug Fix
* `ember-sortable`, `test-app`
  * [#566](https://github.com/adopted-ember-addons/ember-sortable/pull/566) Fix grid direction, when group element has negative margin ([@mkszepp](https://github.com/mkszepp))

#### Committers: 1
- Markus Sanin ([@mkszepp](https://github.com/mkszepp))

## Release (2024-07-06)

ember-sortable 5.1.0 (minor)

#### :rocket: Enhancement
* `ember-sortable`, `docs`, `test-app`
  * [#560](https://github.com/adopted-ember-addons/ember-sortable/pull/560) Add direction grid ([@mkszepp](https://github.com/mkszepp))

#### :bug: Bug Fix
* `ember-sortable`
  * [#562](https://github.com/adopted-ember-addons/ember-sortable/pull/562) Fix: Block drag start while any item is busy & add wait for transition end in test helper `drop` ([@mkszepp](https://github.com/mkszepp))

#### Committers: 1
- Markus Sanin ([@mkszepp](https://github.com/mkszepp))

## Release (2024-06-04)

ember-sortable 5.0.2 (patch)

#### :bug: Bug Fix
* `ember-sortable`
  * [#558](https://github.com/adopted-ember-addons/ember-sortable/pull/558) Add missing extensions to exports ([@deanylev](https://github.com/deanylev))

#### Committers: 1
- Dean Levinson ([@deanylev](https://github.com/deanylev))
## Release (2023-12-20)

ember-sortable 5.0.1 (patch)

#### :rocket: Enhancement
* `test-app`
  * [#524](https://github.com/adopted-ember-addons/ember-sortable/pull/524) Test against LTS 4.12 and 5.4 ([@NullVoxPopuli](https://github.com/NullVoxPopuli))

#### :bug: Bug Fix
* `ember-sortable`
  * [#521](https://github.com/adopted-ember-addons/ember-sortable/pull/521) importing from the _app_ directory was disallowed because of the exports config. ([@NullVoxPopuli](https://github.com/NullVoxPopuli))
  * [#523](https://github.com/adopted-ember-addons/ember-sortable/pull/523) widen peer ranges ([@NullVoxPopuli](https://github.com/NullVoxPopuli))
  * [#506](https://github.com/adopted-ember-addons/ember-sortable/pull/506) when sortable is disabled, scrolling is blocked on ios ([@st-h](https://github.com/st-h))
* `ember-sortable`, `test-app`
  * [#518](https://github.com/adopted-ember-addons/ember-sortable/pull/518) Allow @ember/test-helpers 3 ([@francois2metz](https://github.com/francois2metz))

#### :house: Internal
* Other
  * [#533](https://github.com/adopted-ember-addons/ember-sortable/pull/533) Simplify CI ([@NullVoxPopuli](https://github.com/NullVoxPopuli))
* `ember-sortable`
  * [#522](https://github.com/adopted-ember-addons/ember-sortable/pull/522) Setup release-plan ([@NullVoxPopuli](https://github.com/NullVoxPopuli))

#### Committers: 3
- François de Metz ([@francois2metz](https://github.com/francois2metz))
- Steve ([@st-h](https://github.com/st-h))
- [@NullVoxPopuli](https://github.com/NullVoxPopuli)
