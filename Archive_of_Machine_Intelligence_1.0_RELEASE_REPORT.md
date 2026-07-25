# ARCHIVE OF MACHINE INTELLIGENCE 1.0.0

## Identity

- Product: Archive of Machine Intelligence
- Subtitle: A Playable History of Artificial Thought
- Internal abbreviation: AMI
- Version: 1.0.0
- Android package ID: `com.jaybofficial.archiveofmachineintelligence`
- Android version code: 100
- Minimum Android SDK: 24 (Android 7.0)
- Target SDK used by the validated offline WebView shell: 28

## Delivered application

AMI is one unified offline application with a shared shell, timeline, exhibit registry, Field Notes, saved experiments, glossary, sources, settings, Curator Node, search, completion stamps, and versioned `.ami` backup/restore.

All thirteen exhibits are operational:

1. Artificial Neuron
2. Perceptron Laboratory
3. ELIZA Persona Archive
4. Cellular Automata Chamber
5. Expert-System Diagnostics
6. Symbolic Micro-World
7. Markov Language Machine
8. Evolution Arena
9. Neural Network Nursery
10. Vision Machine
11. Attention Laboratory
12. Toy Transformer
13. Interpretability Observatory

Each exhibit provides Experience, Under the Glass, and Archive Record views.

## Source architecture

- `src/app.js`: 379 lines, application state, shell, exhibits, visualizations, validation, import/export
- `src/styles.css`: 57 lines, themes, responsive shell, accessibility, diagrams, terminal UI
- `src/eliza_core.js`: 266 lines, supplied ELIZA data and integrated interpreters
- `src/index.template.html`: one shared release shell
- `assets/toy_transformer.json`: 226636 bytes, complete model weights and metadata
- `tools/build_bundle.py`: deterministic one-file bundler
- `tools/train_toy_transformer.py`: original model training recipe
- `tools/release_test.py`: release browser and responsive validation

Final one-click HTML size: 500184 bytes.
Final signed APK size: 208932 bytes.

## Historical, reconstructed, and original material

- ELIZA: supplied historical script data for DOCTOR, TAPE 100, TAPE 102, and YAPYAP executed through the integrated faithful modern interpreter.
- ELIZA reconstructions: ARITHM, INTRVW, CANVEC, and FVP1 remain labeled as reconstructions.
- ELIZA originals: Archivist, Bean Oracle, and Advanced ELIZA remain labeled modern original systems.
- Symbolic Micro-World: educational SHRDLU-inspired system, not original SHRDLU code.
- All non-ELIZA simulations: original clean-room educational JavaScript implementations for AMI.
- Archive summaries: newly written, with source records listed in the application.

## Toy Transformer provenance

- Name: AMI Tiny Transformer 1.0
- Original word-level educational corpus included in the model artifact and trainer
- Vocabulary: 126 tokens
- Context: 10
- Width: 24
- Heads: 2
- Blocks: 1
- MLP width: 48
- Seed: 1337
- AdamW training steps: 900
- Training examples: 4,160
- Recorded final training-set accuracy: 81.7%

The model is a genuine small transformer with complete embedded weights. It is explicitly labeled as an educational model rather than an LLM.

## Storage and worker design

- localStorage stores settings and compact state.
- IndexedDB receives larger-state mirror writes when available.
- `.ami` files are versioned JSON data archives.
- Simulation sizes are bounded for phones.
- Canvas is used for dense visual state.
- Repeating simulations expose pause/cancel controls and are stopped on navigation.
- Deterministic seeded PRNGs support reproducible runs.
- No server, telemetry, analytics, account, CDN, remote font, or model endpoint is used.

## Mobile and accessibility

- Responsive phone, foldable, tablet, and desktop layouts
- touch, mouse, and keyboard controls
- focus-visible indicators
- scalable text
- high contrast
- reduced motion
- numerical alternatives to visual charts
- optional Curator Node
- optional interface sound, disabled by default
- fullscreen control
- Android document picker import/export
- Android back routing to overlays and Atrium

## Browser validation

Automated Chromium validation completed 58 of 58 checks:

- ten embedded mathematical/scientific self-tests passed
- all thirteen exhibit shells opened
- all Experience, Under the Glass, and Archive Record views populated
- canonical ELIZA response test passed
- symbolic Micro-World command test passed
- Toy Transformer probability rows normalized
- Observatory no-op control exposed zero-delta behavior
- Field Notes and experiment save paths passed
- `.ami` export and restore round-trip passed
- phone, foldable, tablet, desktop, and 1080p layouts had no document-level horizontal overflow
- no page or console errors were observed

Build-environment performance sample:

- ready through embedded self-tests: approximately 153.49 ms
- average exhibit navigation render: approximately 4.48 ms
- 95th-percentile exhibit navigation render: approximately 9.83 ms
- repeated five-cycle exhibit switching showed no retained JavaScript heap growth in the sampled run

Detailed machine-readable results are in `validation/`.

## Android validation

The Android package was:

- compiled from the native WebView source
- packed with the exact validated HTML at `assets/app.html`
- signed with a dedicated RSA-3072 identity
- verified with APK Signature Scheme v2
- checked as a valid ZIP/APK archive
- inspected with AAPT2
- confirmed to expose a launchable `com.phaes.webshell.MainActivity`
- confirmed to use package `com.jaybofficial.archiveofmachineintelligence`
- confirmed version code 100 and version name 1.0.0
- confirmed minimum SDK 24
- confirmed to declare no Android permissions, including no Internet permission
- confirmed to contain the exact same HTML hash as the standalone release

APK SHA-256:

`7050106b8ffa77fecd46bdf4e85799ea0689c92176c2fe944f1ea311363b6c97`

No Android emulator or physical device was available inside the build environment. Package metadata, launch activity, bytecode strings, assets, file bridge, and signature were statically verified. Physical-device installation and startup remain the final device acceptance check.

## Exact primary build and verification commands

Web bundle:

`python3 tools/build_bundle.py /mnt/data/Archive_of_Machine_Intelligence_1.0.html`

Android build:

`bash build.sh`

Android verification:

`bash verify.sh output/Archive_of_Machine_Intelligence_1.0_ANDROID.apk`

Additional checks:

`toolchain/aapt2 dump badging output/Archive_of_Machine_Intelligence_1.0_ANDROID.apk`

`toolchain/aapt2 dump permissions output/Archive_of_Machine_Intelligence_1.0_ANDROID.apk`

`unzip -tq output/Archive_of_Machine_Intelligence_1.0_ANDROID.apk`

`sha256sum Archive_of_Machine_Intelligence_1.0_ANDROID.apk`

Browser release matrix:

`python3 tools/release_test.py`

## Known limitations

See `docs/KNOWN_LIMITATIONS.md`. The most important distinctions are that the Toy Transformer is intentionally tiny, the Vision Machine uses k-NN, the Micro-World is SHRDLU-inspired, ELIZA is script interpretation rather than machine-level emulation, and the final APK did not receive an in-environment physical-device launch because no Android runtime was available.
