# hilbert — trajectories to 1-D series via compact Hilbert curves

[![Java CI with Maven](https://github.com/GrammarViz2/hilbert/actions/workflows/maven.yml/badge.svg)](https://github.com/GrammarViz2/hilbert/actions/workflows/maven.yml)
[![License](https://img.shields.io/github/license/GrammarViz2/hilbert)](LICENSE)

Research code from the GrammarViz project. It maps multidimensional data, such as
trajectories, onto a compact Hilbert curve to get a 1-D series, then looks for anomalies
and periodic patterns in that series. The packages under `src/net/seninp/hilbert/`
(`anomaly`, `lam`, `pau`, `period`, `tinker`) are separate experiments, each with its own
`main` classes; `RCode/` holds the R plotting scripts. The experiments read their input
from a local `data/` folder that is not part of the repository, so they do not run from a
fresh clone. Released under GPL-2.0.

**Part of:** [GrammarViz](https://github.com/GrammarViz2/grammarviz2_src) · uses [Uzaygezen](https://github.com/GrammarViz2/Uzaygezen)

## Dependencies

- [Uzaygezen](https://github.com/GrammarViz2/Uzaygezen) for the compact Hilbert curve
  (`com.google.uzaygezen:uzaygezen-core` 0.2 from Maven Central; the POM overrides its
  Guava and commons-lang3 versions and excludes log4j)
- [JFreeChart](https://www.jfree.org/jfreechart/) 1.5 for plotting

## Build

Requires JDK 8 or newer (CI runs on JDK 21 and 25):

```sh
mvn -B verify
```

The build compiles the experiments into `target/hilbert-0.0.1-SNAPSHOT.jar`; the project
has no tests.

## License

GPL-2.0 — see [LICENSE](LICENSE).
