Here is a list of path notes from previous and current releases of MunchMatch™

# v1.0.0
## What's Changed
* Inital Setup Closes #1 by @klow358 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/2
* Created buttons and background ui - closes #3 by @tnai255 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/5
* Feature/results card UI closes #4 by @tnai255 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/12
* Klow358 google api connection by @klow358 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/15
* Google api connection #6 by @klow358 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/14
* Connecting backend to frontend by @tanagrams in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/17
* random selection implemented # 7 by @jgai284 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/18
* QoL changes to index.html, title, logo, key access by @tanagrams in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/20
* Adding the skeleton loading to the app. by @xxu511 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/22
* Implemented functionality to retrieve user location on card click by @Mman755 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/24
* Updated workflow so sonar should work on main branch by @tanagrams in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/27
* Added images from restrauants closes #25 by @klow358 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/28
* Embedded map by @Mman755 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/30
* Bug/fix results card closes #31 by @tnai255 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/32
* Results are now showing in sorted order by rating by @Mman755 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/34
* Feature/style map by @tnai255 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/35
* Fixed the code smells from sonar by @tanagrams in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/38
* Fixed bug with wrong day showing by @tanagrams in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/39
* Created tests for functionality and rendering. by @tnai255 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/41
* Update README.md by @klow358 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/42
* Update and rename Contributor guidelines.md to CONTRIBUTOR_GUIDLINES.md by @xxu511 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/43
* Added documentation to API script & Result card component by @Mman755 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/45
* Documentation by @tnai255 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/46

## New Contributors
* @klow358 made their first contribution in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/2
* @tnai255 made their first contribution in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/5
* @tanagrams made their first contribution in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/17
* @jgai284 made their first contribution in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/18
* @xxu511 made their first contribution in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/22
* @Mman755 made their first contribution in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/24

**Full Changelog**: https://github.com/SOFTENG310-TEAM-3/MunchMatch/commits/v1.0.0

# v1.1.0
## New Features
* Quiz to help users narrow down food option choices
* Slots animation when choosing a surprise food option

## Refactors
* **Moved food options data array into separate file, which is used across components and tests**—this means we have less hard-coded strings, increasing extensibility of our code in case we add or modify the categories in the future. It also means we are able to map over food options to render components, reducing repeated code. This benefits readability making it easier for future developers to understand and maintain the code.
* **Split CSS classes into CSS modules for each component**—this makes our styling more maintainable as developers don't have to search through a large CSS file to find the required classes. In addition, using CSS modules prevents selector name collisions, increasing the modularity and thus maintainability of the code. 
* **Refactored quiz to use React logic**—this makes the quiz code more readable. Also, using React means we avoid directly manipulating the DOM, making the code easier to read, less prone to subtle bugs, and overall more maintainable. 

## All Changes
* feat: add issue template for refactor requests by @boxy8 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/48
* Implemented the quiz logic that narrows down food choices by @bmar268 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/50
* fix: import FoodOptionButtons so component can be tested by @boxy8 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/55
* Feat updating GUI by @mhardy88 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/56
* Refactor/move categories to data by @boxy8 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/57
* Updated the test suite to check against json data by @arielyxw in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/58
* Fixed cursor when on hover over a button by @arielyxw in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/63
* Update refactoring issue template by @bmar268 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/61
* "Surprise Me" visual implementation by @duptala in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/67
* Refactor moving css for result card and results layout by @mhardy88 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/68
* refactor: Altered quiz code to use react specific syntax by @bmar268 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/65
* fix: fixed small bugs in the app. by @bmar268 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/71
* Refactor/styling buttons and ratings into modules by @arielyxw in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/64

## In Progress
* confetti and slot machine features by @Jackson-Schofield in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/70

**Full Changelog**: https://github.com/SOFTENG310-TEAM-3/MunchMatch/compare/v1.0.0...v1.1.0

# v2.0.0
## New Features
* Share restaurants to social media
* This or that feature
* Filter/sort restaurants by rating and price

## What's Changed
* Implemented new feature task for A3 by @duptala in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/80
* Fixed #70 PR Issues by @Jackson-Schofield in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/81
* Feat/share to socials UI by @arielyxw in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/76
* Feat/populate share modal by @boxy8 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/84
* Add pie chart to either by @Jackson-Schofield in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/83
* Copy link for sharing by @arielyxw in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/85
* Added more quiz questions and removed a duplicate method by @arielyxw in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/87
* style: altered the styles to make surprise me page look cleaner. by @bmar268 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/90
* Feat/social share functionality by @boxy8 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/88
* docs: updated the readme. by @bmar268 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/91
* Feat/sorting options by @bmar268 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/78
* fix: fixed error in last quiz question. by @bmar268 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/92
* quick fix to change either to this or that by @mhardy88 in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/94

## New Contributors
* @Jackson-Schofield made their first contribution in https://github.com/SOFTENG310-TEAM-3/MunchMatch/pull/81

**Full Changelog**: https://github.com/SOFTENG310-TEAM-3/MunchMatch/compare/v1.1.0...v2.0.0