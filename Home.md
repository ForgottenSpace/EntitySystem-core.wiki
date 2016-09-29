# Roadmap
Currently the roadmao contains 3 phases. The first one is the one that's currently being worked on, so this one has the most detail. As the first phase nears completion, the second phase will get more detailed.

## Phase 1
This phase covers the migration to maven combined with JUnit4.
* Migrate all libraries to Maven
* Migrate all exsisting unit tests to JUnit 4 with Mockito / Powermock
* Create the missing unit tests to get the coverage up to above 80%
* Go over all the libraries to see if there are places that need refactoring

## Phase 2
This phase covers the Continuous integration portion.
* Setup a build pipeline through Jenkins, This includes figuring out where to host this Jenkins instance.

## Phase 3
This phase will run in parallel to either the test game(s) or a real game. This is still to be determined.
