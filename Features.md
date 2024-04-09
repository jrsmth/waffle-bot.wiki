# Features
<!-- @LatestFirst -->

## Scroll Command (`0.3.x`)
* Purpose:
  * Provide a Slack Command (`/scroll`) that retrieves the top-3 streaks across the group's history (be they active or inactive)
* Considerations:
  * An active streak (in the scroll) is one that has the player yet to fail a 'waffle' on
    * It is a flag on the 'Record' that remains `true` until a WaffleFail is registered; at which point it is set to `false`