# hilbert

Research code from the GrammarViz project: it maps multidimensional data
(e.g. trajectories) onto a compact Hilbert curve to get a 1-D series, then
looks for anomalies and periodic patterns in that series. The packages under
`src/net/seninp/hilbert/` (`anomaly`, `lam`, `pau`, `period`, `tinker`) are
individual experiments with their own `main` classes; `RCode/` holds the
plotting scripts. The experiments read personal GPS and heart-rate recordings
from a local `data/` folder, which is not published.

## Dependencies

- [Uzaygezen](https://github.com/GrammarViz2/Uzaygezen) — compact Hilbert curve (`uzaygezen-core` 0.2 from Maven Central)
- [JFreeChart](https://www.jfree.org/jfreechart/) 1.5 — plotting

## Build

Requires JDK 8 or newer (CI runs on JDK 21 and 25):

```sh
mvn -B verify
```

## License

GPL-2.0 — see [LICENSE](LICENSE).
