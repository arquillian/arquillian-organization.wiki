See article on [Fuzz Testing](http://en.wikipedia.org/wiki/Fuzz_testing) and [Mutation Testing](http://en.wikipedia.org/wiki/Mutation_testing) to learn more about those concepts.

Ideas to be formulated here on enabling Arquillian to provide these functionalities / techniques.

* This might be a topic for a research in this area - [PIT Mutation testing](http://pitest.org/) (together with Byteman?)
* [QuickCheck](http://en.wikipedia.org/wiki/QuickCheck) is a test data generation library written Haskell. Based on contracts/assumptions about input/output it generates data randomly (including boundary cases). This might be possible direction for "fuzz testing" - there is a nice [scala version implementation](http://code.google.com/p/scalacheck/) which might be a good starting point. (also in Java [1](http://java.net/projects/quickcheck/pages/Home) [2](http://www.jcheck.org/))